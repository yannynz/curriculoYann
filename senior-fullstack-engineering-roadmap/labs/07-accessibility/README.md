# Lab 07: Acessibilidade prática

## Objetivo

Construir componentes usáveis por teclado e compatíveis com semântica web.

## Fundamentos

Estude:

- HTML semântico;
- WCAG 2.2;
- ARIA Authoring Practices;
- foco;
- keyboard navigation;
- name, role, value;
- erros de formulário.

## Implementação sugerida

Implemente:

- modal;
- formulário com validação;
- autocomplete/combobox ou tabs;
- toast/status message.

## Falhas obrigatórias

- Modal sem trap de foco.
- Botão sem nome acessível.
- Erro de formulário não anunciado.
- Componente impossível de usar sem mouse.

## Evidências

- checklist manual de teclado;
- resultado de axe/lighthouse;
- teste Playwright navegando por teclado;
- notas sobre screen reader quando possível.

## Critérios de aceitação

- Fluxo principal funciona sem mouse.
- Foco é previsível.
- Erros são associados aos campos.
- ARIA não é usada para encobrir HTML ruim.

## Referências

- https://www.w3.org/TR/WCAG22/
- https://www.w3.org/WAI/ARIA/apg/
- https://developer.mozilla.org/docs/Web/Accessibility

