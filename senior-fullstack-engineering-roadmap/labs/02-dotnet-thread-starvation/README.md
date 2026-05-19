# Lab 02: .NET thread starvation e diagnostics

## Objetivo

Reproduzir degradação causada por bloqueio incorreto de código assíncrono e
diagnosticar com ferramentas do .NET.

## Fundamentos

Estude:

- `async`/`await`;
- `Task`, `CancellationToken`;
- ThreadPool;
- GC;
- `dotnet-counters`;
- ASP.NET Core performance best practices.

## Implementação sugerida

Crie API ASP.NET Core com endpoints:

- `/blocking`: usa `.Result`, `.Wait()` ou `Thread.Sleep`;
- `/async`: usa async end-to-end;
- `/cpu`: simula CPU-bound;
- `/stream`: retorna payload grande via streaming.

Gere carga com `k6`, `wrk`, `bombardier` ou ferramenta equivalente.

## Falhas obrigatórias

- Thread count cresce e latência p95/p99 degrada no endpoint bloqueante.
- Cancelamento de request não é propagado.
- Payload grande alocado de uma vez pressiona GC.

## Evidências

- saída de `dotnet-counters`;
- gráfico ou tabela p50/p95/p99;
- comparação antes/depois;
- explicação de CPU-bound vs I/O-bound.

## Critérios de aceitação

- Endpoint async tem melhor comportamento sob I/O.
- `CancellationToken` chega até operação remota/fake.
- O relatório separa problema de runtime de problema de banco/rede.

## Referências

- https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/
- https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters
- https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices

