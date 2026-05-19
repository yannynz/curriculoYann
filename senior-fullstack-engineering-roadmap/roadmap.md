# Roadmap Executável

Este arquivo transforma o guia completo em uma trilha prática. Não é para marcar
checkbox sem pensar. Cada etapa exige artefato.

## Competência 0: Método de estudo profissional

**Objetivo:** aprender por investigação, não por consumo passivo.

**Estude:**

- documentação oficial antes de tutorial;
- hipótese, experimento, falha e conclusão;
- leitura de issues, RFCs, docs e código-fonte;
- escrita técnica curta.

**Execute:**

- [Lab 00: Método](labs/00-method/README.md)

**Evidência mínima:**

- 3 registros em `progress/study-log.md`;
- 1 ADR simples;
- 1 experimento com medição antes/depois.

## Competência 1: HTTP, redes e APIs

**Objetivo:** desenhar APIs previsíveis, idempotentes e observáveis.

**Estude:**

- RFC 9110;
- semântica de métodos HTTP;
- status codes;
- cache, ETag, headers;
- timeout, retry, backoff e jitter;
- CORS;
- OpenAPI;
- versionamento e compatibilidade.

**Execute:**

- [Lab 01: HTTP e idempotência](labs/01-http-idempotency/README.md)

**Evidência mínima:**

- endpoint idempotente com `Idempotency-Key`;
- teste provando que retry não duplica operação;
- documento explicando quais endpoints são idempotentes e por quê;
- OpenAPI simples.

## Competência 2: Runtime backend

**Objetivo:** entender concorrência, memória, I/O e diagnóstico.

**Estude:**

- C# `async`/`await`, ThreadPool, GC e diagnostics;
- Java virtual threads, JVM, Spring proxies e transações;
- cancelamento, streaming e backpressure;
- diferença entre CPU-bound e I/O-bound.

**Execute:**

- [Lab 02: .NET thread starvation](labs/02-dotnet-thread-starvation/README.md)
- [Lab 03: Java/Spring transações](labs/03-java-spring-transactions/README.md)

**Evidência mínima:**

- carga comparando endpoint bloqueante vs assíncrono correto;
- métricas de threads, latência e GC;
- bug reproduzido de `@Transactional` ou proxy interno;
- explicação de quando virtual threads ajudam e quando não ajudam.

## Competência 3: Banco de dados

**Objetivo:** operar SQL com consciência de transação, lock, plano e schema.

**Estude:**

- ACID e MVCC;
- isolation levels;
- deadlocks;
- optimistic/pessimistic locking;
- `EXPLAIN ANALYZE`;
- B-tree, índice composto, partial index, expression index;
- migração sem downtime.

**Execute:**

- [Lab 04: PostgreSQL locks e índices](labs/04-postgres-locks-indexes/README.md)

**Evidência mínima:**

- reprodução de lost update;
- reprodução de deadlock;
- query lenta com plano antes/depois;
- justificativa de índice;
- migration expand/migrate/contract.

## Competência 4: Integração, filas e consistência

**Objetivo:** desenhar fluxo assíncrono sem perder dado nem duplicar efeito.

**Estude:**

- queue, topic e stream;
- ack, nack, requeue;
- DLQ/DLX;
- idempotent consumer;
- transactional outbox;
- saga;
- retry e poison message;
- consumer lag.

**Execute:**

- [Lab 05: Outbox, DLQ e idempotent consumer](labs/05-outbox-dlq/README.md)

**Evidência mínima:**

- evento salvo em outbox na mesma transação do aggregate;
- relay publicando para fila;
- consumer idempotente;
- DLQ configurada;
- procedimento de reprocessamento documentado.

## Competência 5: Frontend de produção

**Objetivo:** construir UI rápida, acessível e sustentável.

**Estude:**

- browser rendering;
- Core Web Vitals;
- Angular signals/RxJS/change detection ou React rendering/hydration;
- state local vs global;
- virtualização;
- acessibilidade por teclado;
- testes E2E.

**Execute:**

- [Lab 06: Frontend performance](labs/06-frontend-performance/README.md)
- [Lab 07: Acessibilidade](labs/07-accessibility/README.md)

**Evidência mínima:**

- profile do DevTools antes/depois;
- lista grande virtualizada;
- typeahead com cancelamento correto;
- modal ou formulário acessível;
- teste Playwright de fluxo crítico.

## Competência 6: Observabilidade e operação

**Objetivo:** diagnosticar produção com dados.

**Estude:**

- logs estruturados;
- métricas RED/USE;
- traces distribuídos;
- OpenTelemetry;
- SLI/SLO/error budget;
- alertas acionáveis;
- postmortem e runbook.

**Execute:**

- [Lab 08: Observabilidade com OpenTelemetry](labs/08-observability-otel/README.md)

**Evidência mínima:**

- trace único atravessando API, fila e worker;
- logs com `trace_id`;
- dashboard mínimo;
- alerta baseado em sintoma de usuário;
- postmortem simulado.

## Competência 7: Plataforma e entrega

**Objetivo:** publicar software com rollback, health checks e limites.

**Estude:**

- Docker multi-stage;
- Kubernetes pods, deployments, services, ingress;
- probes;
- requests/limits;
- rolling update e rollback;
- CI/CD;
- smoke tests;
- migrations seguras.

**Execute:**

- [Lab 09: Kubernetes production basics](labs/09-kubernetes-production/README.md)

**Evidência mínima:**

- imagem non-root e pequena;
- readiness/liveness/startup probes;
- rollout e rollback demonstrados;
- smoke test;
- runbook.

## Competência 8: Segurança

**Objetivo:** projetar contra abuso, não só contra bug.

**Estude:**

- OWASP Top 10;
- autenticação vs autorização;
- broken access control;
- XSS, CSRF, SSRF e injection;
- secrets;
- dependency/supply chain security;
- threat modeling;
- segurança para uso de IA.

**Execute:**

- [Lab 10: Threat model e abuso](labs/10-security-threat-model/README.md)

**Evidência mínima:**

- threat model de uma API;
- teste de acesso cross-tenant;
- checklist de segredo/log sensível;
- mitigação documentada.

## Competência 9: Construir mecanismos

**Objetivo:** aprender como ferramentas funcionam por dentro.

**Estude por reconstrução:**

- web server mínimo;
- cache/Redis mínimo;
- banco/SQLite conceitual;
- Git simplificado;
- load balancer;
- parser;
- scheduler de jobs.

**Execute:**

- [Lab 11: Build your own](labs/11-build-your-own/README.md)

**Evidência mínima:**

- 1 mecanismo reconstruído;
- README explicando limitações;
- teste de comportamento;
- comparação com ferramenta real.

## Projetos integradores

Depois de 3 a 5 labs, avance para:

- [Projeto A: Pedidos com consistência real](projects/project-a-orders-consistency.md)
- [Projeto B: Dashboard enterprise](projects/project-b-enterprise-dashboard.md)
- [Projeto C: Plataforma local](projects/project-c-local-platform.md)

