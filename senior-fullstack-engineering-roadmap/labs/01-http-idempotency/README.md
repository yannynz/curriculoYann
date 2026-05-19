# Lab 01: HTTP, timeout, retry e idempotência

## Objetivo

Construir uma API pequena que prove por que retry sem idempotência corrompe
estado.

## Fundamentos

Estude:

- RFC 9110;
- métodos seguros e idempotentes;
- status codes;
- `Idempotency-Key`;
- timeout;
- retry com backoff e jitter;
- OpenAPI.

## Implementação sugerida

Crie uma API com:

- `POST /payments`;
- `GET /payments/{id}`;
- `POST /payments` aceitando `Idempotency-Key`;
- armazenamento simples em PostgreSQL, SQLite ou arquivo;
- simulação de timeout após persistir e antes de responder.

## Falhas obrigatórias

- Cliente repete `POST` sem idempotency key e duplica pagamento.
- Cliente repete `POST` com idempotency key e recebe o mesmo resultado.
- Timeout do cliente menor que o tempo do servidor.
- Retry agressivo piora carga.

## Evidências

Salve em `evidence/`:

- teste automatizado de duplicidade;
- logs com correlation id;
- OpenAPI;
- tabela mostrando comportamento com/sem idempotência.

## Critérios de aceitação

- Retry não duplica efeito.
- Erro e conflito retornam status coerente.
- Timeout é explícito.
- README explica quais operações são idempotentes.

## Referências

- https://www.rfc-editor.org/rfc/rfc9110
- https://developer.mozilla.org/en-US/docs/Web/HTTP
- https://spec.openapis.org/oas/latest.html

