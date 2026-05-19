# Lab 06: Frontend performance

## Objetivo

Medir e melhorar performance de uma tela enterprise com lista grande, filtro e
atualização frequente.

## Fundamentos

Estude:

- browser rendering;
- main thread;
- long tasks;
- Core Web Vitals;
- bundle size;
- virtualização;
- Angular change detection/signals/RxJS ou React rendering/hydration.

## Implementação sugerida

Crie tela com:

- 50.000 registros;
- busca typeahead;
- filtros;
- atualização periódica;
- gráfico ou resumo;
- navegação para detalhe.

## Falhas obrigatórias

- Renderizar todos os itens de uma vez.
- Busca retorna fora de ordem por operador errado.
- Long task bloqueia input.
- Bundle cresce por dependência pesada.
- Layout shift por imagem/componente sem dimensão.

## Evidências

- profile do DevTools antes/depois;
- métrica LCP/INP/CLS quando aplicável;
- bundle analyzer;
- teste E2E de fluxo crítico;
- explicação de state local/global.

## Critérios de aceitação

- Lista grande não trava UI.
- Busca cancela requisição antiga.
- Bundle tem limite definido.
- O README aponta gargalo medido, não chute.

## Referências

- https://web.dev/articles/vitals
- https://developer.chrome.com/docs/devtools/performance/overview
- https://angular.dev/best-practices/performance
- https://react.dev/learn/render-and-commit

