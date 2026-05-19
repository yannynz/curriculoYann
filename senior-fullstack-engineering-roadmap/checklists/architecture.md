# Checklist de Arquitetura

## Problema

- Qual problema de negócio a arquitetura resolve?
- Qual volume, latência e disponibilidade são esperados?
- Quais dados são críticos?
- Quais falhas são aceitáveis?
- O que precisa ser reversível?

## Boundaries

- Quais módulos/contextos existem?
- Quem é dono de cada dado?
- Existe dependência circular?
- O contrato entre partes é explícito?
- O banco é compartilhado com disciplina?

## Consistência

- Quais invariantes precisam ser transacionais?
- Onde consistência eventual é aceitável?
- Como duplicidade é tratada?
- Como reprocessamento funciona?
- Existe outbox quando evento depende de commit?

## Operação

- Como observar o sistema?
- Como fazer rollback?
- Como escalar?
- Como degradar sem mentir para usuário?
- Qual é o custo de manter?

## Decisão

- Quais alternativas foram consideradas?
- Qual complexidade foi comprada?
- Qual complexidade foi evitada?
- O time consegue operar isso?
- Como saberemos que a decisão deu errado?

