# Source Mapping

Este projeto não copia os repositórios citados. Ele absorve a ideia útil de cada
um e transforma em trilha executável.

## developer-roadmap

Ideia absorvida: cobertura ampla e navegação por áreas.

Como foi aplicado:

- `roadmap.md` divide competências por HTTP, backend runtime, banco, filas,
  frontend, observabilidade, plataforma, segurança e reconstrução de mecanismos.
- `labs/README.md` define uma ordem sugerida sem fingir que existe caminho único.

Limite compensado:

- Roadmaps visuais tendem a virar checklist. Aqui cada tópico exige evidência.

## system-design-primer

Ideia absorvida: pensar em trade-offs, arquitetura, escala e componentes de
sistemas distribuídos.

Como foi aplicado:

- labs de idempotência, banco, outbox/DLQ, observabilidade e Kubernetes;
- checklist de arquitetura;
- projetos integradores com falha parcial obrigatória;
- ADRs para decisões.

Limite compensado:

- Muito material de system design fica abstrato ou voltado a entrevista. Aqui a
  decisão precisa aparecer em laboratório, teste ou operação.

## build-your-own-x

Ideia absorvida: aprender mecanismo reconstruindo.

Como foi aplicado:

- `labs/11-build-your-own`;
- incentivo a construir web server, cache, load balancer, parser, scheduler,
  Git simplificado ou banco conceitual;
- exigência de documentar limitações e comparar com ferramenta real.

Limite compensado:

- Reconstruir por si só pode virar brinquedo isolado. Aqui o mecanismo volta
  para projetos de produção e decisões de arquitetura.

## engineering ladders

Ideia absorvida: senioridade é responsabilidade, julgamento, revisão, impacto e
capacidade de lidar com ambiguidade.

Como foi aplicado:

- checklists de code review, produção, segurança e arquitetura;
- critérios de aceitação que exigem explicação de trade-off;
- projetos integradores com runbook, postmortem e rollback.

Limite compensado:

- Ladders dizem o que se espera de um nível, mas não ensinam como praticar. Aqui
  cada expectativa vira exercício observável.

## Síntese

O projeto combina:

- mapa amplo;
- trade-off de arquitetura;
- reconstrução de mecanismos;
- critérios de senioridade;
- prática de produção.

Resultado esperado: um portfólio técnico auditável, não uma coleção de certificados
ou uma lista de tecnologias vistas.

