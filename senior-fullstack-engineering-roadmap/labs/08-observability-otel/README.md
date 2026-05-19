# Lab 08: Observabilidade com OpenTelemetry

## Objetivo

Instrumentar sistema pequeno para responder "o que quebrou, onde e para quem".

## Fundamentos

Estude:

- logs estruturados;
- metrics;
- traces;
- correlation id;
- RED e USE;
- SLI/SLO;
- alertas acionáveis;
- postmortem.

## Implementação sugerida

Use API + worker + banco/fila:

- API recebe pedido;
- publica evento;
- worker processa;
- tudo compartilha trace/correlation id;
- métricas expostas;
- dashboard mínimo.

## Falhas obrigatórias

- Worker lento.
- Banco lento.
- Erro em chamada remota fake.
- Log sem contexto antes da correção.
- Alerta por CPU irrelevante.

## Evidências

- screenshot/export de trace;
- logs com `trace_id`;
- dashboard;
- alerta baseado em erro/latência;
- postmortem em `evidence/postmortem.md`.

## Critérios de aceitação

- Uma operação completa aparece em trace único.
- Logs permitem localizar o erro pelo trace id.
- Alerta reflete impacto de usuário.
- Postmortem tem ação preventiva concreta.

## Referências

- https://opentelemetry.io/docs/
- https://opentelemetry.io/docs/concepts/observability-primer/
- https://sre.google/sre-book/service-level-objectives/

