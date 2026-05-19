# Checklist de Code Review Senior

Use para revisar PRs próprios ou de terceiros.

## Requisito e contrato

- O problema está claro?
- O comportamento público mudou?
- Existe compatibilidade retroativa?
- O erro retornado ajuda cliente e operador?
- O contrato está documentado em OpenAPI/schema quando necessário?

## Domínio

- A regra está no lugar certo?
- Existe estado inválido possível?
- Invariante importante está protegida por teste, domínio ou banco?
- Nomes expressam linguagem de negócio?
- A abstração reduz complexidade real?

## Banco

- A transação tem boundary correto?
- Existe risco de lock longo?
- Existe N+1?
- A query nova tem índice coerente?
- O plano de execução foi verificado se a consulta é crítica?
- Migration é reversível ou compatível com deploy gradual?

## Integração

- Toda chamada remota tem timeout?
- Retry é idempotente?
- Há backoff e limite?
- Falha parcial foi considerada?
- Mensagem duplicada é segura?
- Existe DLQ ou procedimento para poison message?

## Segurança

- Autorização é aplicada no backend?
- Existe risco cross-tenant?
- Entrada externa é validada?
- Logs vazam dado sensível?
- Segredos estão fora do código?
- Dependências novas são justificadas?

## Observabilidade

- Logs têm contexto suficiente?
- Existe correlation/trace id?
- Métrica necessária foi criada?
- Erro crítico gera alerta acionável?
- Operação tem runbook ou diagnóstico inicial?

## Testes

- Testes cobrem risco real?
- Há teste de integração quando infraestrutura importa?
- Teste depende de tempo, ordem ou rede externa?
- E2E cobre fluxo crítico, não detalhe interno?
- Falha de autorização/concorrência foi testada?

