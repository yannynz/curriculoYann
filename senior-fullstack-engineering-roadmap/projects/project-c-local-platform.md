# Projeto C: Plataforma local de produção

## Objetivo

Rodar um sistema completo localmente com práticas de produção: container,
orquestração, observabilidade, CI e rollback.

## Escopo

- API.
- Worker.
- Banco.
- Fila.
- Dockerfiles multi-stage.
- Compose para dev.
- Kubernetes local com kind/minikube.
- OpenTelemetry.
- Dashboard.
- Smoke test.
- Runbook.

## Falhas obrigatórias

- Pod OOMKilled.
- Readiness errada.
- Deploy com bug.
- Banco lento.
- Worker acumulando fila.

## Entregáveis

- manifests;
- dockerfiles;
- pipeline ou script de verificação;
- dashboard;
- alertas;
- postmortem;
- runbook.

## Critério de senioridade

Você precisa demonstrar operação, rollback e diagnóstico. Subir container não é
suficiente.

