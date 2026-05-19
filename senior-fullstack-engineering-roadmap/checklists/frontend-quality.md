# Checklist de Frontend Quality

## UX operacional

- Estados loading, empty, error e success existem.
- A tela funciona em fluxo repetido, não só demonstração.
- Mensagens de erro orientam ação.
- Formulários preservam dados quando possível.
- A navegação principal é previsível.

## Performance

- Lista grande é virtualizada ou paginada.
- Re-render desnecessário foi medido.
- Bundle tem budget.
- Imagens têm dimensão e formato adequado.
- Long tasks foram analisadas.

## Acessibilidade

- Fluxo principal funciona sem mouse.
- Foco é visível e previsível.
- Campos têm labels.
- Botões têm nome acessível.
- Erros são associados aos campos.
- Modal gerencia foco e ESC.

## Estado e dados

- Estado local não virou store global sem motivo.
- Requisições concorrentes são canceladas quando necessário.
- Resposta fora de ordem é tratada.
- Cache tem política clara.
- Dados externos são validados.

## Testes

- Fluxo crítico tem E2E.
- Componentes complexos têm teste.
- Acessibilidade básica é verificada.
- Erros de API são simulados.

