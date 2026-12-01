# 🎁 Bônus: Guia Sênior de Boas Práticas e Matriz de Estratégias Oracle PL/SQL

Este guia resume, em formato de consulta rápida para o dia a dia corporativo, **quando aplicar cada recurso aprendido no curso**, **quais armadilhas evitar** e **qual estratégia escolher** diante de problemas reais de ERP, integrações e performance.

---

## 1. A Escada de Ouro da Performance (Regra de Decisão)

Sempre que precisar processar dados no Oracle, suba a escada **de cima para baixo** — só desça para o próximo degrau se o anterior não resolver a regra de negócio:

| Prioridade | Estratégia | Quando Usar | Exemplo do Curso |
| :---: | :--- | :--- | :--- |
| **1º (Mais rápido)** | **SQL Puro (Set-Based)** | Sempre que uma única instrução `INSERT ... SELECT`, `UPDATE`, `DELETE` ou `MERGE INTO` resolver o problema. Zero troca de contexto. | Sincronização de catálogo via `MERGE INTO` + `JSON_TABLE` (Aula 7) e carga de 10.000 linhas com `CONNECT BY LEVEL` (Aula 8). |
| **2º** | **`BULK COLLECT` + `FORALL`** | Quando a lógica exige validações em PL/SQL sobre milhares de linhas ou tolerância a falhas parciais (`SAVE EXCEPTIONS`). | Reajuste em massa protegendo margem sem derrubar o lote inteiro (Aulas 5 e 6). |
| **3º** | **Cursor `FOR LOOP`** | Leitura sequencial de volumes pequenos/médios com lógica condicional complexa por linha. Código limpo e fechamento automático. | Relatórios simples e varreduras operacionais pequenas (Aula 2). |
| **4º (Mais lento)** | **Cursor Explícito (`OPEN`/`FETCH`/`CLOSE`)** | Apenas quando precisar de controle fino de bloqueio (`FOR UPDATE` + `WHERE CURRENT OF`), paginação manual ou `LIMIT` em lotes gigantes. | Atualização travando linhas concorrentes no estoque (Aula 2). |

> **Regra de Ouro:** Se dá para resolver em 1 `SQL` puro, não escreva um `LOOP` em PL/SQL. Cada comando SQL dentro de um `FOR LOOP` gera uma **troca de contexto** entre o motor PL/SQL e o motor SQL.

---

## 2. Matriz de Decisão: Onde Usar Cada Objeto do Banco

| Recurso | Use Quando... | Evite Quando... |
| :--- | :--- | :--- |
| **`%TYPE` e `%ROWTYPE`** | Em **100%** das variáveis ligadas a colunas ou linhas de tabela. Se a coluna mudar de `VARCHAR2(50)` para `VARCHAR2(120)`, o código não quebra. | Variáveis puramente de controle interno (contadores `v_i NUMBER`, flags booleanas). |
| **`PROCEDURE`** | Para executar **ações e processos de negócio** (gravar pedido, baixar estoque, chamar `COMMIT`, devolver múltiplos valores via `OUT` ou listas via `SYS_REFCURSOR`). | Quando precisar embutir o cálculo direto dentro de uma coluna de `SELECT` ou `WHERE`. |
| **`FUNCTION`** | Para **cálculos reutilizáveis e consultas** que devolvem um único valor (ex: margem líquida, formatação de JSON, regras de precificação) usáveis direto em `SELECT` e `UPDATE`. | **Nunca** faça `INSERT`/`UPDATE`/`DELETE` ou `COMMIT` dentro de uma Function chamada por um `SELECT` (viola integridade de leitura e gera erro no Oracle). |
| **`PACKAGE` (`SPEC` + `BODY`)** | Em **qualquer código de produção**. Agrupa rotinas do mesmo domínio (`pkg_erp_moveleiro`), permite funções privadas auxiliares, melhora uso de memória e evita invalidação em cascata ao editar só o `BODY`. | Testes descartáveis de 10 linhas (use bloco anônimo). |
| **`SYS_REFCURSOR`** | Quando uma API (Java, Node, PHP, .NET), tela de ERP ou relatório precisar chamar uma `PROCEDURE` e receber uma tabela dinâmica de resultados filtrados. | Esquecer de dar `CLOSE` no consumidor (gera vazamento de cursores abertos: `ORA-01000`). |
| **`EXECUTE IMMEDIATE` (SQL Dinâmico)** | Quando o nome da tabela/coluna só é conhecido em tempo de execução ou para rodar DDL (`TRUNCATE`, `EXPLAIN PLAN`). **Sempre use Bind Variables (`:1`, `USING`)** para evitar *SQL Injection* e estouro da *Shared Pool*. | Queries fixas conhecidas em tempo de compilação (perde validação de sintaxe e dependências na compilação). |

---

## 3. Triggers, Integridade e Transações (Como Não Quebrar o ERP)

### 3.1. `BEFORE` vs `AFTER` vs `COMPOUND TRIGGER`
- **`BEFORE EACH ROW`:** Use para **validar regras e barrar dados ruins** (`RAISE_APPLICATION_ERROR`) ou ajustar valores de `:NEW` (ex: padronizar texto, preencher data) antes de gravar no disco.
- **`AFTER EACH ROW`:** Use para **efeitos colaterais em OUTRAS tabelas** (ex: gravar `auditoria_precos`, atualizar saldo de Kardex em `produtos` a partir de `itens_pedido`).
- **`COMPOUND TRIGGER`:** Use quando precisar consultar a **própria tabela que está sendo alterada** (evita o clássico `ORA-04091: table is mutating`). Colete dados no `BEFORE/AFTER EACH ROW` e faça o `SELECT` consolidado no `AFTER STATEMENT`.
- **Triggers Multi-Eventos (`INSERTING`, `UPDATING`, `DELETING`):** Concentre toda a lógica de um mesmo fenômeno (como Kardex de estoque) em **uma única trigger**, evitando conflitos de ordem de disparo entre 3 triggers separadas.

### 3.2. `PRAGMA AUTONOMOUS_TRANSACTION`
- **Onde usar:** Exclusivamente para **gravação de logs de auditoria, erros e alertas de segurança** que precisam sobreviver mesmo quando a transação principal sofre `ROLLBACK` ou `RAISE_APPLICATION_ERROR`.
- **Onde NUNCA usar:** Para contornar erro de *Mutating Table* (`ORA-04091`) ou para "commitar" regras de negócio no meio de uma transação principal (pode gerar dados órfãos e *deadlocks*).

### 3.3. `SAVEPOINT` + `FORMAT_ERROR_BACKTRACE`
- **`SAVEPOINT` + `ROLLBACK TO`:** Ideal para rotinas multi-etapas (ex: gravar cabeçalho do pedido e depois validar os itens). Permite desfazer apenas a etapa que falhou mantendo o registro principal com status `BLOQUEADO_ESTOQUE`.
- **`DBMS_UTILITY.FORMAT_ERROR_BACKTRACE`:** Sempre grave junto com `SQLERRM` na sua tabela de logs. O `SQLERRM` diz *o que* quebrou; o `BACKTRACE` diz a **linha exata** onde quebrou (fim da depuração às cegas em procedures de milhares de linhas).
- **Anti-padrão fatal (`WHEN OTHERS THEN NULL;`):** Nunca engula uma exceção silenciosamente. Se capturou `WHEN OTHERS`, **logue** (`prc_registrar_log_erp`) e decida conscientemente se vai relançar (`RAISE`) ou tratar via `SAVEPOINT`.

---

## 4. Integrações Modernas: `MERGE INTO`, JSON Nativo e n8n

| Cenário Real | Estratégia Recomendada | Por que Funciona Melhor |
| :--- | :--- | :--- |
| **Receber catálogo/estoque externo (alguns existem, outros são novos)** | `MERGE INTO` + `JSON_TABLE` | Faz `UPDATE` e `INSERT` em uma única passagem atômica no banco, eliminando `SELECT COUNT(*)` linha a linha. |
| **Receber pedido com cabeçalho + N itens de uma API/App** | `JSON_VALUE` (cabeçalho) + `JSON_TABLE` com `NESTED PATH '$.itens[*]'` (itens) | Transforma o array JSON em tabela relacional direto no motor SQL, sem fatiar strings manualmente. |
| **Enviar alerta estruturado do banco para Webhook / n8n / API** | `JSON_OBJECT` nativo | Escapa aspas, acentos e tipos numéricos automaticamente, evitando JSON corrompido (erro HTTP `422`). |
| **Orquestração externa (E-mail, WhatsApp, Formulários)** | **n8n** consumindo views/tabelas de log ou chamando Procedures via nó Oracle | Desacopla envio de e-mail, WhatsApp e IA do banco de dados — o Oracle foca em integridade e velocidade, o n8n cuida da comunicação. |

---

## 5. Árvores Hierárquicas (BOM / Engenharia) e Consultas Analíticas

### 5.1. Estruturas Pai-Filho (`CONNECT BY`)
- **Visão Completa da Árvore (Top-Down):** `START WITH id_pai IS NULL CONNECT BY PRIOR id_componente = id_pai`. Combine com `CONNECT_BY_ROOT` (traz o Pai Raiz em qualquer nível) e `SYS_CONNECT_BY_PATH` (desenha a trilha completa).
- **Rastreamento de Erro de Baixo para Cima (Bottom-Up):** Quando o erro explode no 5º nível e você já tem o `id_componente`, inverta a direção: `START WITH id_componente = :id_erro CONNECT BY PRIOR id_pai = id_componente` e filtre `WHERE id_pai IS NULL`. Sobe pelos índices de PK em milissegundos sem varrer a árvore inteira.
- **Evolução de Performance ($O(1)$):** Em tabelas de *instância de pedido* (onde cada item pertence a um único pedido/móvel raiz), persistir uma coluna `id_pai_raiz` elimina completamente a necessidade de recursão.

### 5.2. Window Functions vs. `GROUP BY`
- **Use `GROUP BY`** quando quiser uma tabela resumida (1 linha por categoria/mês, ex: total de vendas por linha de móveis).
- **Use Window Functions (`OVER`)** quando precisar manter **cada linha individual visível** junto com métricas do grupo:
  - `DENSE_RANK() OVER (PARTITION BY ... ORDER BY ...)`: Rankings por categoria sem pular posições em caso de empate. *(Para filtrar o "Top 1", envolva a query em uma CTE `WITH` e filtre `WHERE ranking = 1` fora).*
  - `SUM(...) OVER (PARTITION BY ...)`: Total por categoria ou participação percentual sem subquery.
  - `SUM(...) OVER (ORDER BY ...)`: Total acumulado progressivo (dia a dia / mês a mês).
  - `LAG(...) OVER (PARTITION BY ... ORDER BY ...)`: Comparar a linha atual com a linha anterior (evolução de preços, tempo entre etapas) sem precisar de auto-join.
- **Ordem Lógica do SQL (Lembrete):** `FROM/JOIN` ➔ `WHERE` ➔ `GROUP BY` ➔ `HAVING` ➔ `SELECT` (Window Functions entram aqui) ➔ `ORDER BY`. Por isso, `ORDER BY` aceita aliases do `SELECT`, mas `WHERE` e `GROUP BY` não.

---

## 6. SQL Tuning & Índices (Checklist Anti-Lentidão)

1. **Sempre confira o `EXPLAIN PLAN`** antes de colocar uma query pesada em produção:
   - `TABLE ACCESS FULL` em tabela grande com filtro seletivo = sinal vermelho.
   - `INDEX RANGE SCAN` + `TABLE ACCESS BY INDEX ROWID` = rota otimizada.
2. **Nunca aplique funções na coluna indexada dentro do `WHERE`:**
   - ❌ `WHERE UPPER(cliente) = 'JOAO'` (invalida índice comum e força `FULL` / `INDEX FAST FULL SCAN`).
   - ✅ Crie um **Function-Based Index**: `CREATE INDEX idx_ped_cliente_up ON pedidos (UPPER(cliente));`.
   - ❌ `WHERE TRUNC(data_pedido) = DATE '2026-11-30'` (mata o índice de data).
   - ✅ Use intervalo aberto: `WHERE data_pedido >= DATE '2026-11-30' AND data_pedido < DATE '2026-12-01'`.
3. **Evite `SELECT *` em produção:** Puxar apenas as colunas necessárias reduz I/O, tráfego de rede e permite *Index-Only Scan* (quando todas as colunas já estão dentro do próprio índice).
4. **Não indexe todas as colunas:** Índices aceleram `SELECT`, mas deixam `INSERT`, `UPDATE` e `DELETE` mais lentos (o banco precisa manter cada árvore B-Tree atualizada). Crie índices com critério em chaves estrangeiras (`FK`) e colunas frequentes de `WHERE`/`JOIN`.

---

## 7. Convenções Corporativas de Nomenclatura e Checklist de Code Review

### Padrão de Prefixos Recomendado
| Objeto | Prefixo | Exemplo |
| :--- | :---: | :--- |
| Chave Primária | `pk_` | `pk_produtos` |
| Chave Estrangeira | `fk_` | `fk_item_produto` |
| Chave Única / Check | `uk_` / `chk_` | `uk_codigo_rastreio` / `chk_qtd_pos` |
| Índice | `idx_` | `idx_ped_rastreio` |
| Package | `pkg_` | `pkg_erp_moveleiro` |
| Procedure / Function | `prc_` / `fnc_` | `prc_faturar_pedido_json` / `fnc_gerar_json_alerta` |
| Trigger | `trg_` | `trg_kardex_itens_pedido` |
| Parâmetro / Variável / Exceção | `p_` / `v_` / `e_` | `p_id_linha` / `v_estoque` / `e_erro_lote` |

### Checklist Rápido Antes de Subir para Produção
- [ ] A lógica pode ser feita em SQL puro ou `MERGE INTO` em vez de `LOOP`?
- [ ] Se houver carga em lote no PL/SQL, está usando `BULK COLLECT` + `FORALL` (`SAVE EXCEPTIONS`)?
- [ ] Todas as variáveis ligadas a tabelas usam `%TYPE` ou `%ROWTYPE`?
- [ ] Exceções estão registradas com `PRAGMA AUTONOMOUS_TRANSACTION` + `SQLERRM` + `FORMAT_ERROR_BACKTRACE`?
- [ ] Existe algum `SELECT *` ou função na coluna dentro do `WHERE` matando um índice?
- [ ] O `EXPLAIN PLAN` das queries principais foi conferido?
- [ ] Todo `SYS_REFCURSOR` aberto tem um `CLOSE` garantido no consumidor?
