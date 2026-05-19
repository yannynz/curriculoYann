# Lab 09: Kubernetes production basics

## Objetivo

Entender Kubernetes como contrato operacional da aplicação.

## Fundamentos

Estude:

- pod;
- deployment;
- service;
- ingress;
- configmap/secret;
- requests/limits;
- probes;
- rolling update;
- rollback;
- jobs;
- eventos.

## Implementação sugerida

Suba uma API simples em kind/minikube:

- Dockerfile multi-stage;
- imagem non-root;
- deployment;
- service;
- readiness/liveness/startup probe;
- config por env;
- limite de CPU/memória.

## Falhas obrigatórias

- Readiness ausente envia tráfego cedo demais.
- Limite baixo causa OOMKilled.
- Deploy com bug precisa rollback.
- Config errada impede startup.

## Evidências

- manifests;
- saída de eventos do Kubernetes;
- rollout/rollback documentado;
- smoke test;
- runbook.

## Critérios de aceitação

- App só recebe tráfego quando pronta.
- Rollback é demonstrado.
- Requests/limits têm justificativa.
- Runbook explica diagnóstico inicial.

## Referências

- https://kubernetes.io/docs/
- https://kubernetes.io/docs/concepts/workloads/
- https://docs.docker.com/

