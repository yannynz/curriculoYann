# Lab 10: Threat model e abuso

## Objetivo

Projetar segurança olhando para abuso real, não só bug funcional.

## Fundamentos

Estude:

- OWASP Top 10;
- broken access control;
- injection;
- XSS/CSRF/SSRF;
- authn vs authz;
- JWT/OAuth/OIDC no nível conceitual;
- secrets;
- threat modeling.

## Implementação sugerida

Pegue uma API com usuários, tenants e pedidos. Modele:

- ativos;
- atores;
- fronteiras de confiança;
- entradas;
- abusos prováveis;
- controles.

## Falhas obrigatórias

- Usuário acessa recurso de outro tenant.
- Log vaza dado sensível.
- Input externo chega sem validação.
- Token é aceito sem validar issuer/audience.

## Evidências

- threat model;
- teste de autorização cross-tenant;
- checklist de logs;
- mitigação documentada.

## Critérios de aceitação

- Autorização é testada no backend.
- Dados sensíveis não aparecem em logs.
- Entrada externa é validada.
- Risco residual é explicitado.

## Referências

- https://owasp.org/Top10/
- https://cheatsheetseries.owasp.org/
- https://owasp.org/www-project-developer-guide/

