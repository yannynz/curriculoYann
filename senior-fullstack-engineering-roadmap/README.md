# Senior Full Stack Engineering Roadmap

Roadmap executável para sair de "sei usar ferramentas" e chegar em engenharia
de produção: fundamentos, arquitetura, diagnóstico, operação, segurança,
frontend real, backend real, banco real e entrega com evidência.

Este projeto foi inspirado por quatro tipos de material aberto:

- `developer-roadmap`: mapa amplo de tópicos para orientar cobertura.
- `system-design-primer`: trade-offs, arquitetura e escala.
- `build-your-own-x`: aprender reconstruindo mecanismos.
- `engineering ladders`: senioridade como responsabilidade, julgamento e impacto.

O diferencial aqui é transformar isso em prática: cada tema precisa produzir
laboratório, falha reproduzida, medição, decisão técnica e evidência.

## Como navegar

- [roadmap.md](roadmap.md): trilha principal executável.
- [labs/](labs): laboratórios por competência.
- [projects/](projects): projetos integradores.
- [checklists/](checklists): revisão, produção, segurança, arquitetura e UI.
- [adr/](adr): decisões técnicas registradas.
- [progress/](progress): diário de evidências.
- [references/](references): fontes oficiais, repos e livros.
- [../roadmap_fullstack_senior.md](../roadmap_fullstack_senior.md): versão longa
  em formato guia.

## Regra do projeto

Um tópico só conta como estudado quando existe evidência:

- código ou experimento reproduzível;
- README com hipótese, falha, medição e conclusão;
- teste, benchmark, trace, query plan, screenshot ou log;
- decisão técnica registrada quando houver trade-off relevante.

## Fluxo de estudo

1. Escolha uma competência em [roadmap.md](roadmap.md).
2. Leia as referências primárias do tópico.
3. Execute ou implemente o lab correspondente.
4. Quebre o sistema de propósito.
5. Meça antes/depois.
6. Registre em [progress/study-log.md](progress/study-log.md).
7. Se houver decisão, crie ADR usando [templates/adr-template.md](templates/adr-template.md).
8. Revise usando os checklists.

## Estrutura esperada de cada lab

Cada diretório em `labs/` deve ter:

- `README.md`: objetivo, teoria mínima, passos e critérios.
- `src/` ou scripts quando houver implementação.
- `evidence/`: logs, screenshots, query plans, traces, resultados.
- `notes.md`: conclusão pessoal.

## Prioridade inicial

Comece por estes:

1. [HTTP e idempotência](labs/01-http-idempotency/README.md)
2. [PostgreSQL locks e índices](labs/04-postgres-locks-indexes/README.md)
3. [Outbox, DLQ e idempotent consumer](labs/05-outbox-dlq/README.md)
4. [Observabilidade com OpenTelemetry](labs/08-observability-otel/README.md)
5. [Frontend performance](labs/06-frontend-performance/README.md)

Esses cinco dão retorno rápido porque conectam backend, banco, frontend,
mensageria e produção.

