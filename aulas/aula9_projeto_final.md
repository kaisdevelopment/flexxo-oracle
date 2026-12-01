# Aula 9 (Projeto Prático Final): Mini-ERP Moveleiro Consolidado

Projeto integrador de encerramento das **28 horas**, reunindo em uma única arquitetura funcional no FreeSQL todos os pilares construídos ao longo do curso: modelagem relacional, massa sintética (`CONNECT BY LEVEL`), Triggers de blindagem e Kardex multi-eventos, caixa-preta autônoma (`PRAGMA AUTONOMOUS_TRANSACTION` + `FORMAT_ERROR_BACKTRACE`), `PACKAGE` corporativo (`MERGE INTO`, `JSON_TABLE`, `SAVEPOINT`, `BULK COLLECT`/`FORALL SAVE EXCEPTIONS`, BOM Bottom-Up com `CONNECT BY` e `SYS_REFCURSOR`), painel analítico (`DENSE_RANK`/`LAG`), validação de Tuning (`EXPLAIN PLAN` + Índices) e disparo JSON para o n8n.

---

## Passo 1: Fundação do Mini-ERP (DDL, Catálogo, BOM e 5.000 Pedidos)

```sql
DROP TABLE IF EXISTS itens_pedido CASCADE CONSTRAINTS;
DROP TABLE IF EXISTS pedidos CASCADE CONSTRAINTS;
DROP TABLE IF EXISTS auditoria_precos CASCADE CONSTRAINTS;
DROP TABLE IF EXISTS estrutura_builder CASCADE CONSTRAINTS;
DROP TABLE IF EXISTS log_erp_erros CASCADE CONSTRAINTS;
DROP TABLE IF EXISTS produtos CASCADE CONSTRAINTS;
DROP TABLE IF EXISTS linhas_moveis CASCADE CONSTRAINTS;

CREATE TABLE linhas_moveis (
    id   NUMBER PRIMARY KEY,
    nome VARCHAR2(50) NOT NULL
);

CREATE TABLE produtos (
    id          NUMBER PRIMARY KEY,
    id_linha    NUMBER NOT NULL,
    descricao   VARCHAR2(100) NOT NULL,
    preco_custo NUMBER(10,2) NOT NULL,
    preco_venda NUMBER(10,2) NOT NULL,
    estoque     NUMBER DEFAULT 0 NOT NULL,
    CONSTRAINT fk_prod_linha FOREIGN KEY (id_linha) REFERENCES linhas_moveis(id)
);

CREATE TABLE pedidos (
    num_pedido      NUMBER PRIMARY KEY,
    codigo_rastreio VARCHAR2(30) NOT NULL,
    cliente         VARCHAR2(100) NOT NULL,
    status          VARCHAR2(30) DEFAULT 'PROCESSANDO' NOT NULL,
    data_pedido     DATE DEFAULT SYSDATE NOT NULL
);

CREATE TABLE itens_pedido (
    id_item    NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    num_pedido NUMBER NOT NULL,
    id_produto NUMBER NOT NULL,
    quantidade NUMBER NOT NULL,
    CONSTRAINT fk_item_pedido  FOREIGN KEY (num_pedido) REFERENCES pedidos(num_pedido),
    CONSTRAINT fk_item_produto FOREIGN KEY (id_produto) REFERENCES produtos(id),
    CONSTRAINT chk_qtd_pos     CHECK (quantidade > 0)
);

CREATE TABLE estrutura_builder (
    id_componente   NUMBER PRIMARY KEY,
    id_pai          NUMBER REFERENCES estrutura_builder(id_componente),
    nivel_real      NUMBER NOT NULL,
    descricao       VARCHAR2(100) NOT NULL,
    status_cadastro VARCHAR2(20) DEFAULT 'OK' NOT NULL
);

CREATE TABLE auditoria_precos (
    id_log        NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_produto    NUMBER NOT NULL REFERENCES produtos(id),
    preco_antigo  NUMBER(10,2),
    preco_novo    NUMBER(10,2) NOT NULL,
    data_reajuste DATE DEFAULT SYSDATE NOT NULL,
    usuario       VARCHAR2(50) DEFAULT USER
);

CREATE TABLE log_erp_erros (
    id_log        NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    data_hora     DATE DEFAULT SYSDATE NOT NULL,
    usuario       VARCHAR2(50) DEFAULT USER,
    modulo        VARCHAR2(50) NOT NULL,
    id_referencia NUMBER,
    mensagem      VARCHAR2(500) NOT NULL,
    backtrace     VARCHAR2(1000)
);

INSERT INTO linhas_moveis VALUES (1, 'Cozinha e Jantar');
INSERT INTO linhas_moveis VALUES (2, 'Dormitórios');
INSERT INTO linhas_moveis VALUES (3, 'Corporativo e Office');

INSERT INTO produtos VALUES (101, 1, 'Mesa de Jantar 6 Lugares Carvalho', 850.00, 1690.00, 12);
INSERT INTO produtos VALUES (102, 2, 'Roupeiro Casal 6 Portas MDF 18mm', 1400.00, 2890.00, 8);
INSERT INTO produtos VALUES (103, 1, 'Cristaleira Rústica Vidro Temperado', 620.00, 1250.00, 5);
INSERT INTO produtos VALUES (104, 3, 'Mesa Diretor em L com Gaveteiro', 580.00, 1150.00, 20);
INSERT INTO produtos VALUES (105, 2, 'Cômoda 5 Gavetas Corrediça Telescópica', 390.00, 790.00, 15);
INSERT INTO produtos VALUES (106, 3, 'Estação de Trabalho Dupla Freijó', 980.00, 1990.00, 6);

INSERT INTO auditoria_precos (id_produto, preco_antigo, preco_novo, data_reajuste) VALUES (101, 1390.00, 1490.00, DATE '2026-02-10');
INSERT INTO auditoria_precos (id_produto, preco_antigo, preco_novo, data_reajuste) VALUES (101, 1490.00, 1690.00, DATE '2026-07-15');
INSERT INTO auditoria_precos (id_produto, preco_antigo, preco_novo, data_reajuste) VALUES (102, 2490.00, 2690.00, DATE '2026-03-01');
INSERT INTO auditoria_precos (id_produto, preco_antigo, preco_novo, data_reajuste) VALUES (102, 2690.00, 2890.00, DATE '2026-08-20');

INSERT INTO estrutura_builder VALUES (102,  NULL, 1, 'ROUPEIRO CASAL 6 PORTAS MDF 18MM', 'OK');
INSERT INTO estrutura_builder VALUES (2000, 102,  2, 'MODULO GAVETEIRO INTERNO', 'OK');
INSERT INTO estrutura_builder VALUES (3000, 2000, 3, 'KIT GAVETA MDF BRANCO', 'OK');
INSERT INTO estrutura_builder VALUES (4000, 3000, 4, 'PAR CORREDICA TELESCOPICA 40CM', 'OK');
INSERT INTO estrutura_builder VALUES (5001, 4000, 5, 'PARAFUSO FIXACAO 3.5x14MM', 'ERRO_CUSTO');

INSERT INTO pedidos (num_pedido, codigo_rastreio, cliente, status, data_pedido)
SELECT LEVEL,
       'PED-' || LPAD(LEVEL, 6, '0'),
       CASE MOD(LEVEL, 4)
         WHEN 0 THEN 'Lojas Serra Gaúcha Ltda'
         WHEN 1 THEN 'Casa & Design Bento'
         WHEN 2 THEN 'Distribuidora Sul Móveis'
         ELSE 'Atacado Planalto'
       END,
       'FATURADO',
       DATE '2026-01-01' + MOD(LEVEL, 330)
  FROM DUAL
CONNECT BY LEVEL <= 5000;

COMMIT;
```

---

## Passo 2: Camada de Blindagem, Kardex e Caixa-Preta Autônoma

```sql
CREATE OR REPLACE PROCEDURE prc_registrar_log_erp (
  p_modulo        IN VARCHAR2,
  p_id_referencia IN NUMBER,
  p_mensagem      IN VARCHAR2,
  p_backtrace     IN VARCHAR2 DEFAULT NULL
) IS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO log_erp_erros (modulo, id_referencia, mensagem, backtrace)
  VALUES (
    SUBSTR(p_modulo, 1, 50),
    p_id_referencia,
    SUBSTR(p_mensagem, 1, 500),
    SUBSTR(p_backtrace, 1, 1000)
  );
  COMMIT;
END prc_registrar_log_erp;
/

CREATE OR REPLACE TRIGGER trg_blindagem_margem
BEFORE INSERT OR UPDATE OF preco_venda, preco_custo ON produtos
FOR EACH ROW
DECLARE
  v_msg VARCHAR2(400);
BEGIN
  IF :NEW.preco_venda < :NEW.preco_custo THEN
    v_msg := 'Margem negativa bloqueada no móvel [' || :NEW.descricao ||
             '] | Custo: R$ ' || :NEW.preco_custo || ' | Tentativa Venda: R$ ' || :NEW.preco_venda;
    prc_registrar_log_erp('TRG_MARGEM', :NEW.id, v_msg, DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    RAISE_APPLICATION_ERROR(-20001, v_msg);
  END IF;
END;
/

CREATE OR REPLACE TRIGGER trg_auditoria_precos
AFTER UPDATE OF preco_venda ON produtos
FOR EACH ROW
BEGIN
  IF :OLD.preco_venda != :NEW.preco_venda THEN
    INSERT INTO auditoria_precos (id_produto, preco_antigo, preco_novo, data_reajuste)
    VALUES (:OLD.id, :OLD.preco_venda, :NEW.preco_venda, SYSDATE);
  END IF;
END;
/

CREATE OR REPLACE TRIGGER trg_protege_exclusao_produto
BEFORE DELETE ON produtos
FOR EACH ROW
BEGIN
  IF :OLD.estoque > 0 THEN
    prc_registrar_log_erp('TRG_DELETE', :OLD.id, 'Tentativa de excluir móvel com saldo: ' || :OLD.estoque);
    RAISE_APPLICATION_ERROR(-20002,
      'EXCLUSÃO BLOQUEADA: [' || :OLD.descricao || '] ainda tem ' || :OLD.estoque || ' un. no galpão.');
  END IF;
END;
/

CREATE OR REPLACE TRIGGER trg_valida_saldo_item
BEFORE INSERT OR UPDATE ON itens_pedido
FOR EACH ROW
DECLARE
  v_estoque_atual produtos.estoque%TYPE;
  v_desc_movel    produtos.descricao%TYPE;
  v_qtd_adicional NUMBER;
BEGIN
  SELECT descricao, estoque
    INTO v_desc_movel, v_estoque_atual
    FROM produtos
   WHERE id = :NEW.id_produto;

  IF INSERTING THEN
    v_qtd_adicional := :NEW.quantidade;
  ELSIF :OLD.id_produto = :NEW.id_produto THEN
    v_qtd_adicional := :NEW.quantidade - :OLD.quantidade;
  ELSE
    v_qtd_adicional := :NEW.quantidade;
  END IF;

  IF v_qtd_adicional > 0 AND v_qtd_adicional > v_estoque_atual THEN
    RAISE_APPLICATION_ERROR(-20005,
      'SALDO INSUFICIENTE: Pedido #' || :NEW.num_pedido || ' exige +' || v_qtd_adicional ||
      ' un. de [' || v_desc_movel || '], mas há apenas ' || v_estoque_atual || ' no galpão.');
  END IF;
END;
/

CREATE OR REPLACE TRIGGER trg_kardex_itens_pedido
AFTER INSERT OR UPDATE OR DELETE ON itens_pedido
FOR EACH ROW
BEGIN
  IF INSERTING THEN
    UPDATE produtos SET estoque = estoque - :NEW.quantidade WHERE id = :NEW.id_produto;
  ELSIF DELETING THEN
    UPDATE produtos SET estoque = estoque + :OLD.quantidade WHERE id = :OLD.id_produto;
  ELSIF UPDATING THEN
    UPDATE produtos SET estoque = estoque + :OLD.quantidade WHERE id = :OLD.id_produto;
    UPDATE produtos SET estoque = estoque - :NEW.quantidade WHERE id = :NEW.id_produto;
  END IF;
END;
/
```

---

## Passo 3: Motor Central `PACKAGE pkg_erp_moveleiro`

```sql
CREATE OR REPLACE PACKAGE pkg_erp_moveleiro AS
  PROCEDURE prc_sincronizar_catalogo_json (p_json_catalogo IN CLOB);
  PROCEDURE prc_faturar_pedido_json (p_json_pedido IN CLOB);
  PROCEDURE prc_reajuste_lote_seguro (p_id_linha IN NUMBER, p_delta_preco IN NUMBER);
  PROCEDURE prc_diagnosticar_builder (p_id_componente_erro IN NUMBER, p_json_alerta OUT VARCHAR2);
  PROCEDURE prc_listar_pcp_critico (p_limite_estoque IN NUMBER, p_cursor OUT SYS_REFCURSOR);
END pkg_erp_moveleiro;
/

CREATE OR REPLACE PACKAGE BODY pkg_erp_moveleiro AS

  PROCEDURE prc_sincronizar_catalogo_json (p_json_catalogo IN CLOB) IS
  BEGIN
    MERGE INTO produtos p
    USING (
      SELECT jt.id, jt.id_linha, jt.descricao, jt.preco_custo, jt.preco_venda, jt.estoque
        FROM JSON_TABLE(
               p_json_catalogo, '$[*]'
               COLUMNS (
                 id          NUMBER        PATH '$.id',
                 id_linha    NUMBER        PATH '$.id_linha',
                 descricao   VARCHAR2(100) PATH '$.descricao',
                 preco_custo NUMBER(10,2)  PATH '$.preco_custo',
                 preco_venda NUMBER(10,2)  PATH '$.preco_venda',
                 estoque     NUMBER        PATH '$.estoque'
               )
             ) jt
    ) origem
    ON (p.id = origem.id)
    WHEN MATCHED THEN
      UPDATE SET
        p.preco_custo = origem.preco_custo,
        p.preco_venda = origem.preco_venda,
        p.estoque     = p.estoque + origem.estoque
    WHEN NOT MATCHED THEN
      INSERT (id, id_linha, descricao, preco_custo, preco_venda, estoque)
      VALUES (origem.id, origem.id_linha, origem.descricao, origem.preco_custo, origem.preco_venda, origem.estoque);

    DBMS_OUTPUT.PUT_LINE('[CATÁLOGO] Sincronização concluída. Itens processados: ' || SQL%ROWCOUNT);
    COMMIT;
  END prc_sincronizar_catalogo_json;

  PROCEDURE prc_faturar_pedido_json (p_json_pedido IN CLOB) IS
    v_num_pedido NUMBER;
    v_cliente    VARCHAR2(100);
    v_erro       VARCHAR2(500);
    v_backtrace  VARCHAR2(1000);
  BEGIN
    SELECT JSON_VALUE(p_json_pedido, '$.num_pedido' RETURNING NUMBER),
           JSON_VALUE(p_json_pedido, '$.cliente')
      INTO v_num_pedido, v_cliente
      FROM DUAL;

    INSERT INTO pedidos (num_pedido, codigo_rastreio, cliente, status, data_pedido)
    VALUES (v_num_pedido, 'PED-' || LPAD(v_num_pedido, 6, '0'), v_cliente, 'PROCESSANDO', SYSDATE);

    SAVEPOINT sp_antes_itens;

    BEGIN
      INSERT INTO itens_pedido (num_pedido, id_produto, quantidade)
      SELECT v_num_pedido, jt.id_produto, jt.quantidade
        FROM JSON_TABLE(
               p_json_pedido, '$.itens[*]'
               COLUMNS (
                 id_produto NUMBER PATH '$.id_produto',
                 quantidade NUMBER PATH '$.quantidade'
               )
             ) jt;

      UPDATE pedidos SET status = 'FATURADO' WHERE num_pedido = v_num_pedido;
      DBMS_OUTPUT.PUT_LINE('[FATURAMENTO] Pedido #' || v_num_pedido || ' (' || v_cliente || ') FATURADO com sucesso!');

    EXCEPTION
      WHEN OTHERS THEN
        v_erro      := SQLERRM;
        v_backtrace := DBMS_UTILITY.FORMAT_ERROR_BACKTRACE;
        ROLLBACK TO sp_antes_itens;
        UPDATE pedidos SET status = 'BLOQUEADO_ESTOQUE' WHERE num_pedido = v_num_pedido;
        prc_registrar_log_erp('FATURAMENTO', v_num_pedido, v_erro, v_backtrace);
        DBMS_OUTPUT.PUT_LINE('[FATURAMENTO] Pedido #' || v_num_pedido || ' retido como BLOQUEADO_ESTOQUE.');
    END;

    COMMIT;
  END prc_faturar_pedido_json;

  PROCEDURE prc_reajuste_lote_seguro (p_id_linha IN NUMBER, p_delta_preco IN NUMBER) IS
    TYPE t_ids IS TABLE OF produtos.id%TYPE;
    v_ids t_ids;
    e_erro_lote EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_erro_lote, -24381);
    v_idx NUMBER;
    v_cod NUMBER;
  BEGIN
    SELECT id BULK COLLECT INTO v_ids
      FROM produtos
     WHERE id_linha = p_id_linha;

    FORALL i IN 1 .. v_ids.COUNT SAVE EXCEPTIONS
      UPDATE produtos
         SET preco_venda = preco_venda + p_delta_preco
       WHERE id = v_ids(i);

    DBMS_OUTPUT.PUT_LINE('[LOTE] Todos os ' || v_ids.COUNT || ' móveis da linha ' || p_id_linha || ' foram reajustados!');
    COMMIT;
  EXCEPTION
    WHEN e_erro_lote THEN
      DBMS_OUTPUT.PUT_LINE('[LOTE] Concluído com ressalvas! Falhas isoladas: ' || SQL%BULK_EXCEPTIONS.COUNT);
      FOR j IN 1 .. SQL%BULK_EXCEPTIONS.COUNT LOOP
        v_idx := SQL%BULK_EXCEPTIONS(j).ERROR_INDEX;
        v_cod := SQL%BULK_EXCEPTIONS(j).ERROR_CODE;
        DBMS_OUTPUT.PUT_LINE('  -> Móvel ID ' || v_ids(v_idx) || ' preservado (Erro ORA-' || v_cod || ')');
      END LOOP;
      COMMIT;
  END prc_reajuste_lote_seguro;

  PROCEDURE prc_diagnosticar_builder (p_id_componente_erro IN NUMBER, p_json_alerta OUT VARCHAR2) IS
    v_id_pai_raiz   NUMBER;
    v_nome_pai_raiz VARCHAR2(100);
    v_trilha        VARCHAR2(500);
    v_estoque_raiz  NUMBER := 0;
  BEGIN
    SELECT id_componente, descricao, SYS_CONNECT_BY_PATH(descricao, ' <- ')
      INTO v_id_pai_raiz, v_nome_pai_raiz, v_trilha
      FROM estrutura_builder
     WHERE id_pai IS NULL
     START WITH id_componente = p_id_componente_erro
    CONNECT BY PRIOR id_pai = id_componente;

    BEGIN
      SELECT estoque INTO v_estoque_raiz FROM produtos WHERE id = v_id_pai_raiz;
    EXCEPTION
      WHEN NO_DATA_FOUND THEN v_estoque_raiz := 0;
    END;

    prc_registrar_log_erp(
      'BUILDER_BOM',
      v_id_pai_raiz,
      'Falha no item nível inferior [' || p_id_componente_erro || '] | Trilha: ' || v_trilha
    );

    SELECT JSON_OBJECT(
             'sistema'      VALUE 'MINI_ERP_MOVELEIRO_BUILDER',
             'data_alerta'  VALUE TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS'),
             'id_item'      VALUE v_id_pai_raiz,
             'descricao'    VALUE v_nome_pai_raiz,
             'estoque'      VALUE v_estoque_raiz,
             'erro_detalhe' VALUE 'Falha no componente ' || p_id_componente_erro || ' | Trilha: ' || v_trilha
           )
      INTO p_json_alerta
      FROM DUAL;
  END prc_diagnosticar_builder;

  PROCEDURE prc_listar_pcp_critico (p_limite_estoque IN NUMBER, p_cursor OUT SYS_REFCURSOR) IS
  BEGIN
    OPEN p_cursor FOR
      SELECT p.id, l.nome AS linha, p.descricao, p.estoque
        FROM produtos p
        JOIN linhas_moveis l ON l.id = p.id_linha
       WHERE p.estoque <= p_limite_estoque
       ORDER BY p.estoque ASC;
  END prc_listar_pcp_critico;

END pkg_erp_moveleiro;
/
```

---

## Passo 4: Suite de Testes Ponta a Ponta, Painel Analítico e Tuning

```sql
-- 1. Sincronização de Catálogo via JSON (UPDATE 101 + INSERT 107)
BEGIN
  pkg_erp_moveleiro.prc_sincronizar_catalogo_json('[
    {"id": 101, "id_linha": 1, "descricao": "Mesa de Jantar 6 Lugares Carvalho", "preco_custo": 880, "preco_venda": 1790, "estoque": 4},
    {"id": 107, "id_linha": 1, "descricao": "Balcão Buffet Ripado 180cm", "preco_custo": 720, "preco_venda": 1580, "estoque": 3}
  ]');
END;
/

-- 2. Faturamento Válido (9001) e Bloqueado por Estoque com SAVEPOINT (9002)
BEGIN
  pkg_erp_moveleiro.prc_faturar_pedido_json('{"num_pedido":9001,"cliente":"Móveis Gramado Conceito","itens":[{"id_produto":101,"quantidade":2},{"id_produto":107,"quantidade":1}]}');
  pkg_erp_moveleiro.prc_faturar_pedido_json('{"num_pedido":9002,"cliente":"Atacado Caxias Center","itens":[{"id_produto":104,"quantidade":2},{"id_produto":103,"quantidade":50}]}');
END;
/

-- 3. Reajuste em Lote com Isolamento de Falha (FORALL SAVE EXCEPTIONS)
BEGIN
  pkg_erp_moveleiro.prc_reajuste_lote_seguro(p_id_linha => 2, p_delta_preco => -500);
END;
/

-- 4. Diagnóstico BOM Bottom-Up (5001 -> 102) gerando JSON pronto para n8n
DECLARE
  v_json_n8n VARCHAR2(2000);
BEGIN
  pkg_erp_moveleiro.prc_diagnosticar_builder(5001, v_json_n8n);
  DBMS_OUTPUT.PUT_LINE(v_json_n8n);
END;
/

-- 5. Painel Analítico (DENSE_RANK + SUM OVER)
WITH painel_fabrica AS (
  SELECT l.nome AS linha,
         p.descricao,
         p.estoque,
         (p.preco_venda - p.preco_custo) AS lucro_unitario,
         DENSE_RANK() OVER (PARTITION BY p.id_linha ORDER BY (p.preco_venda - p.preco_custo) DESC) AS ranking_na_linha,
         SUM(p.preco_custo * p.estoque) OVER (PARTITION BY p.id_linha) AS capital_linha,
         ROUND((p.preco_custo * p.estoque) * 100 / SUM(p.preco_custo * p.estoque) OVER (), 2) AS pct_capital_total
    FROM produtos p
    JOIN linhas_moveis l ON l.id = p.id_linha
)
SELECT linha, ranking_na_linha, descricao, lucro_unitario, estoque, capital_linha, pct_capital_total
  FROM painel_fabrica
 ORDER BY linha, ranking_na_linha;

-- 6. Evolução de Preços com LAG()
SELECT p.descricao,
       TO_CHAR(a.data_reajuste, 'DD/MM/YYYY HH24:MI') AS data_evento,
       LAG(a.preco_novo, 1, a.preco_antigo) OVER (PARTITION BY a.id_produto ORDER BY a.data_reajuste, a.id_log) AS preco_anterior,
       a.preco_novo AS preco_vigente,
       a.preco_novo - LAG(a.preco_novo, 1, a.preco_antigo) OVER (PARTITION BY a.id_produto ORDER BY a.data_reajuste, a.id_log) AS variacao_reais
  FROM auditoria_precos a
  JOIN produtos p ON p.id = a.id_produto
 ORDER BY a.id_produto, a.data_reajuste, a.id_log;

-- 7. Tuning dos 5.000 Pedidos (B-Tree + Function-Based Index)
CREATE INDEX idx_ped_rastreio   ON pedidos (codigo_rastreio);
CREATE INDEX idx_ped_cliente_up ON pedidos (UPPER(cliente));
```
