# Checklist de Segurança

## Autenticação e autorização

- Autenticação identifica usuário ou serviço corretamente.
- Autorização verifica recurso, ação e tenant.
- A autorização não depende só do frontend.
- Tokens validam issuer, audience, expiração e assinatura.
- Papéis/permissões têm testes negativos.

## Entrada e saída

- Entrada externa é validada por schema ou regra explícita.
- SQL/command injection é mitigado com APIs parametrizadas.
- HTML renderizado é escapado.
- Uploads têm tipo, tamanho e armazenamento controlados.
- Erros não vazam stack trace ou segredo.

## Segredos

- Segredos não entram em Git.
- Segredos não aparecem em logs.
- Segredos não ficam em layers de imagem Docker.
- Rotação está documentada.

## Dependências

- Dependências novas têm justificativa.
- Versões vulneráveis são escaneadas.
- Pacotes abandonados são evitados.
- Lockfile é versionado quando aplicável.

## IA e automação

- Saída de LLM é tratada como não confiável.
- Tool calling exige autorização.
- Ações destrutivas exigem confirmação humana.
- Dados sensíveis não entram em prompts sem política.
- Código gerado passa por teste e revisão.

