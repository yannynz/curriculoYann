# Lab 04: PostgreSQL locks, isolamento e índices

## Objetivo

Reproduzir problemas clássicos de banco e resolver com transação, lock, índice e
modelagem.

## Fundamentos

Estude:

- MVCC;
- transaction isolation;
- lost update;
- deadlock;
- `SELECT ... FOR UPDATE`;
- `EXPLAIN ANALYZE`;
- B-tree;
- índice composto, parcial e por expressão.

## Implementação sugerida

Crie tabelas:

- `accounts(id, balance, version)`;
- `orders(id, tenant_id, status, created_at)`;
- `order_items(id, order_id, sku, quantity)`.

Popule dados suficientes para plano de execução ser relevante.

## Falhas obrigatórias

- Lost update em duas sessões.
- Deadlock por ordem inversa de update.
- Query com seq scan ruim.
- Índice composto em ordem errada.
- Migration insegura simulada.

## Evidências

- scripts SQL;
- logs de duas sessões;
- `EXPLAIN ANALYZE` antes/depois;
- justificativa de índice;
- estratégia expand/migrate/contract.

## Critérios de aceitação

- Você consegue explicar o lock observado.
- A correção não depende só da aplicação quando o banco pode proteger invariantes.
- Índice tem justificativa por padrão de acesso.

## Referências

- https://www.postgresql.org/docs/current/mvcc.html
- https://www.postgresql.org/docs/current/transaction-iso.html
- https://www.postgresql.org/docs/current/using-explain.html
- https://use-the-index-luke.com/

