# Lab 05: Transactional outbox, DLQ e consumer idempotente

## Objetivo

Construir fluxo assíncrono que não perde evento e não duplica efeito sob retry.

## Fundamentos

Estude:

- RabbitMQ ou Kafka;
- ack/nack/requeue;
- dead letter exchange/queue;
- transactional outbox;
- idempotent consumer;
- poison message;
- retry com backoff.

## Implementação sugerida

Fluxo:

1. API cria pedido.
2. Mesma transação grava `orders` e `outbox_messages`.
3. Relay publica mensagens pendentes.
4. Consumer processa pagamento fake.
5. Consumer grava `processed_messages`.
6. Mensagens inválidas vão para DLQ.

## Falhas obrigatórias

- Processo cai após commit e antes do publish.
- Consumer processa e cai antes do ack.
- Mesma mensagem chega duas vezes.
- Mensagem inválida vai para DLQ.
- Consumer lento acumula backlog.

## Evidências

- schema de outbox;
- teste de duplicidade;
- print/log da DLQ;
- procedimento de reprocessamento;
- métrica de lag ou fila acumulada.

## Critérios de aceitação

- Evento não se perde se API cair depois do commit.
- Consumer é idempotente.
- Poison message não trava fila principal.
- Reprocessamento é documentado.

## Referências

- https://microservices.io/patterns/data/transactional-outbox
- https://microservices.io/patterns/communication-style/idempotent-consumer.html
- https://www.rabbitmq.com/docs/dlx
- https://www.enterpriseintegrationpatterns.com/

