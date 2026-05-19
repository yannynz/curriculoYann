# Projeto A: Pedidos com consistência real

## Objetivo

Construir backend de pedidos que suporta falha parcial sem perder evento nem
duplicar efeito.

## Escopo

- API REST com OpenAPI.
- PostgreSQL.
- Transactional outbox.
- RabbitMQ ou Kafka.
- Worker de pagamento fake.
- Consumer idempotente.
- DLQ.
- Testcontainers ou ambiente Docker.
- Observabilidade básica.

## Fluxos

- Criar pedido.
- Reservar estoque.
- Processar pagamento fake.
- Confirmar pedido.
- Cancelar pedido.
- Reprocessar mensagem falha.

## Falhas obrigatórias

- API cai após commit.
- Worker cai antes do ack.
- Mensagem duplicada.
- Mensagem inválida.
- Banco lento.
- Retry agressivo.

## Entregáveis

- código;
- README;
- OpenAPI;
- ADRs;
- testes;
- trace de fluxo completo;
- postmortem simulado;
- runbook de reprocessamento.

## Critério de senioridade

O projeto deve provar consistência com falha, não apenas happy path.

