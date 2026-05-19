# Checklist de Production Readiness

## Runtime

- App trata `SIGTERM` com shutdown gracioso.
- Health/readiness refletem estado real.
- Timeouts existem em chamadas externas.
- Pool de conexão tem limites explícitos.
- Configuração vem de ambiente/secret manager.

## Deploy

- Build é reproduzível.
- Artefato é versionado e imutável.
- Existe rollback testado.
- Migrations são compatíveis com versão antiga e nova.
- Smoke test roda após deploy.

## Observabilidade

- Logs são estruturados.
- Trace id atravessa requests e workers.
- Métricas RED/USE existem para pontos críticos.
- Dashboard mostra saúde do fluxo principal.
- Alertas são baseados em impacto de usuário.

## Dados

- Backups existem e restauração foi testada.
- Retenção de dados está definida.
- Índices críticos foram avaliados.
- Queries de relatório não derrubam transacional.
- Dados sensíveis têm proteção adequada.

## Segurança

- Segredos não estão em imagem, repo ou log.
- Autorização é testada.
- Dependências foram escaneadas.
- Rate limiting existe quando necessário.
- Threat model foi feito para fluxos críticos.

## Operação

- Existe runbook.
- Existe postmortem template.
- Existe dono do serviço.
- Limites de capacidade são conhecidos.
- Custo operacional foi estimado.

