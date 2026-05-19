# Roadmap Full Stack Senior: Fundamentos, Produção e Raciocínio de Engenharia

> Versão reescrita para estudo sem prazo fixo. O objetivo não é "zerar uma lista".
> O objetivo é subir a capacidade de pensar, diagnosticar, projetar, implementar,
> operar e explicar software real sob restrições reais.

## Como usar este guia

Este roadmap não é uma grade de tecnologias. Tecnologia é o carro; o que sustenta
sua carreira é aprender a pilotar: entender o motor, ler a pista, prever risco,
economizar combustível, escolher quando acelerar e quando frear. Em engenharia,
isso significa dominar fundamentos, observar sistemas reais, entender trade-offs e
produzir evidência técnica do que você sabe.

O estudo aqui funciona por ciclos:

1. **Ler a fonte primária.** Documentação oficial, RFC, especificação, livro
   técnico reconhecido, código-fonte ou post de engenheiro responsável pela
   tecnologia. Tutorial entra depois, como apoio.
2. **Construir um laboratório pequeno e quebrável.** Você não aprende fila lendo
   que existe DLQ; aprende quando duplica mensagem, derruba o consumer, perde o
   ack e precisa provar que o sistema não corrompeu estado.
3. **Aplicar num projeto real ou realista.** Pegar um domínio com regra,
   concorrência, falha, autorização, custo e manutenção.
4. **Medir e escrever.** Benchmark, log, trace, query plan, decisão de arquitetura,
   postmortem, checklist de segurança, explicação para outro dev.
5. **Revisar com comunidade e documentação.** Stack Overflow, GitHub Issues,
   Reddit técnico, Discord/Slack de comunidades e discussões de RFC ajudam a
   descobrir dor real, mas não substituem documentação nem teste.

Não use prazo como métrica principal. Use evidência. Um assunto está "aprendido"
quando você consegue:

- explicar o mecanismo sem decorar frase de curso;
- implementar uma versão mínima;
- diagnosticar falha em runtime;
- defender trade-offs;
- ler a documentação oficial sem se perder;
- reconhecer quando não deve usar aquilo.

## O que "sênior" precisa significar

Senioridade não é saber muitos frameworks. É carregar responsabilidade técnica
com menor taxa de ilusão. Um sênior:

- transforma requisito ambíguo em decisão verificável;
- identifica risco antes de virar incidente;
- sabe quando simplicidade é virtude e quando é negligência;
- entende o custo operacional do código que escreve;
- instrumenta antes de adivinhar;
- não confunde "funciona local" com "funciona em produção";
- evita abstrações que só protegem ego;
- consegue ensinar sem reduzir demais a complexidade;
- usa IA, ferramenta e automação como alavanca, não como muleta intelectual.

## Sinais de mercado usados para priorizar

Este guia prioriza fundamentos e tecnologias que aparecem em produção hoje ou em
adoção relevante:

- A pesquisa Stack Overflow Developer Survey 2025 mostra uso profissional forte
  de JavaScript, SQL, Python, TypeScript, C#, Java, PostgreSQL, Redis, Docker,
  Kubernetes, AWS, Azure, Terraform e Prometheus; Go e Rust aparecem como
  linguagens importantes para ampliar repertório de sistemas, concorrência e
  segurança de memória.
- A CNCF Annual Cloud Native Survey 2026 reporta Kubernetes como infraestrutura
  de produção amplamente adotada entre usuários de containers.
- O Thoughtworks Technology Radar continua sendo uma boa leitura para avaliar
  maturidade de técnicas, plataformas, linguagens e frameworks, sem tratar hype
  como verdade.
- OWASP Top 10 e OWASP Top 10 for LLM Applications são referências práticas para
  risco real de aplicação web e sistemas com IA.
- As documentações oficiais de .NET, Java, Spring, Angular, React, TypeScript,
  PostgreSQL, Docker, Kubernetes, OpenTelemetry, MDN, W3C e RFCs são tratadas
  como fonte primária.

Mercado muda. Fundamento muda devagar. Por isso este documento ensina a escolher
e validar tecnologia, não a virar refém de moda.

---

# Parte 1: Método de Estudo Profissional

## 1.1. Pare de estudar por consumo; comece a estudar por investigação

O erro mais comum é assistir conteúdo e confundir familiaridade com domínio.
Estudo profissional precisa gerar uma pergunta técnica, um experimento e uma
conclusão.

Modelo de investigação:

- **Pergunta:** "O que acontece se 20.000 requisições bloqueantes chegarem ao
  mesmo tempo?"
- **Hipótese:** "A app vai sofrer thread starvation ou saturar pool de conexão."
- **Experimento:** endpoint que chama banco ou espera I/O; carga com k6/wrk;
  métricas de CPU, threads, latência, GC e pool.
- **Falha induzida:** banco lento, fila parada, timeout curto, pacote perdido,
  query sem índice, token inválido, disco cheio.
- **Conclusão escrita:** o que gargalou, por que gargalou, qual mudança reduziu
  o risco e qual trade-off apareceu.

Todo módulo deste roadmap deve terminar com um artefato:

- repositório com laboratório;
- README técnico;
- ADR;
- benchmark antes/depois;
- postmortem simulado;
- checklist de revisão;
- diagrama simples de fluxo;
- teste automatizado provando a propriedade estudada.

## 1.2. Aprenda em camadas

Para cada tecnologia, suba estas camadas:

1. **API de uso:** como escrever código funcional.
2. **Modelo mental:** o que a API promete e o que não promete.
3. **Runtime:** memória, concorrência, I/O, scheduler, GC, event loop.
4. **Falha:** timeout, retry, duplicidade, deadlock, backpressure, cache inválido.
5. **Operação:** métricas, logs, traces, deploy, rollback, custo.
6. **Design:** quando usar, quando evitar, como trocar sem quebrar o sistema.

Exemplo: estudar RabbitMQ não é "publicar e consumir mensagem". É saber ack,
nack, requeue, dead-letter exchange, prefetch, idempotência, ordenação, retries,
poison message, observabilidade e o contrato entre produtor e consumidor.

## 1.3. Como ler documentação sem se perder

Leia documentação com objetivo:

- abra a página oficial;
- leia o sumário primeiro;
- identifique o vocabulário central;
- copie os trechos de API mínimos;
- procure limites, warnings e "best practices";
- procure issues reais no GitHub ou perguntas recorrentes;
- construa um exemplo mínimo;
- quebre o exemplo;
- escreva "o que esta tecnologia não resolve".

Perguntas que você deve fazer a qualquer doc:

- Qual problema ela realmente resolve?
- Qual custo ela adiciona?
- Qual garantia ela dá?
- Qual garantia parece dar, mas não dá?
- O que muda sob concorrência?
- O que muda sob falha parcial?
- Como observo isso em produção?
- Como faço rollback?
- Como testo sem mockar a realidade?

## 1.4. Como usar comunidade sem virar refém de opinião

Comunidade serve para detectar dor real, não para substituir critério.

Use:

- **GitHub Issues:** bug recorrente, breaking change, decisão de mantenedor.
- **Stack Overflow:** sintoma comum, erro de API, edge case.
- **Reddit/Hacker News/Discord:** experiência de adoção, frustração, custo real.
- **Blogs de engenharia:** arquitetura em escala, incidentes, decisões.
- **Documentação oficial:** regra final quando houver conflito.

Regra prática: opinião de comunidade vira hipótese. Documentação, código, teste e
medição viram evidência.

---

# Parte 2: Fundamentos de Computação para Full Stack

## 2.1. Sistemas operacionais, processos e memória

### Por que estudar

Backend, frontend build, banco, container e cloud rodam em cima de sistema
operacional. Quando CPU sobe, memória vaza, processo trava, porta não abre,
arquivo fica bloqueado ou container morre por OOM, o problema não é "do Docker".
É falta de modelo mental de processo, memória, I/O e scheduler.

### O que dominar

- Processo vs thread.
- Stack vs heap.
- Syscalls e custo de entrar no kernel.
- File descriptors.
- Sinais (`SIGTERM`, `SIGKILL`, `SIGINT`) e shutdown gracioso.
- Buffering, streaming e backpressure.
- I/O bloqueante vs não bloqueante.
- Page cache.
- Limites de processo (`ulimit`, portas, arquivos abertos).
- OOM killer.
- Diferença entre CPU-bound e I/O-bound.

### Como estudar

Construa um programa simples em C#, Java ou Node que:

- abre muitos arquivos até falhar;
- faz muitas conexões HTTP simultâneas;
- aloca memória em loop;
- trata `SIGTERM` e finaliza com flush de logs;
- lê arquivo grande de uma vez e depois por streaming;
- compara uso de memória e tempo.

Depois rode dentro e fora de container. Compare:

- RSS;
- CPU;
- número de threads;
- file descriptors;
- tempo de shutdown;
- comportamento quando recebe sinal.

### Laboratórios

- **Lab: OOM controlado.** Criar serviço que aloca memória até ser morto; observar
  log do container, exit code e métrica de memória.
- **Lab: shutdown gracioso.** API com request longo; enviar `SIGTERM`; impedir
  perda de trabalho em andamento; documentar limite.
- **Lab: streaming.** Endpoint que envia arquivo grande sem carregar tudo em
  memória; medir diferença contra `ReadAllBytes`/equivalente.

### Evidência de domínio

Você consegue explicar por que uma aplicação morre com exit code 137, por que
thread não é de graça, por que carregar CSV gigante em memória derruba serviço, e
como escrever shutdown compatível com orquestrador.

### Referências

- [The Linux Programming Interface](https://www.man7.org/tlpi/index.html)
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [Docker Docs](https://docs.docker.com/)

## 2.2. Redes, HTTP e APIs

### Por que estudar

Full stack vive em cima de rede. Latência, timeout, DNS, TLS, proxy, cache, CORS,
headers e semântica HTTP afetam UX, custo, segurança e confiabilidade.

### O que dominar

- TCP básico: conexão, handshake, retransmissão, porta, socket.
- DNS e cache.
- TLS e certificados.
- HTTP como protocolo stateless.
- Métodos HTTP: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- Segurança e idempotência de métodos.
- Status codes por classe e por intenção.
- Headers: `Cache-Control`, `ETag`, `Authorization`, `Content-Type`,
  `Accept`, `Location`, `Retry-After`.
- Timeout de cliente, servidor, proxy e banco.
- Retry com backoff e jitter.
- CORS.
- API versioning.
- REST pragmático vs RPC vs GraphQL vs gRPC.

### Como estudar

Não comece por framework. Comece com `curl`, `nc`, DevTools Network e logs do
servidor.

Construa:

- uma API HTTP mínima;
- um endpoint cacheável com `ETag`;
- um endpoint idempotente com chave de idempotência;
- um endpoint que simula timeout;
- um client com retry mal feito que duplica operação;
- um client corrigido com idempotência e backoff.

### Laboratórios

- **Lab: HTTP raw.** Fazer request manual com `nc` ou telnet, observar resposta.
- **Lab: cache.** Implementar `ETag`/`If-None-Match` e provar `304`.
- **Lab: idempotência.** Criar endpoint de pagamento fake com
  `Idempotency-Key`; repetir request e provar que não duplica.
- **Lab: timeout matrix.** Definir timeout de client menor que o do servidor;
  depois inverter; observar efeito.

### Evidência de domínio

Você consegue desenhar uma API com semântica correta, explicar por que `GET` não
deve alterar estado, por que retry sem idempotência corrompe dado, e por que
timeout ausente é dívida operacional.

### Referências

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [MDN: Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

---

# Parte 3: Linguagens e Runtimes

## 3.1. C#/.NET em nível de runtime

### Por que estudar

.NET é forte em backend corporativo, sistemas internos, APIs, processamento,
cloud e integrações. Senioridade em .NET exige entender async, GC, diagnostics,
ASP.NET Core, EF Core, concorrência, pooling e deployment.

### O que dominar

- `async`/`await` como state machine.
- Diferença entre concorrência, paralelismo e assincronismo.
- `Task`, `ValueTask`, `CancellationToken`.
- ThreadPool e thread starvation.
- `ConfigureAwait` no contexto correto.
- `IAsyncEnumerable` e streaming.
- GC generacional, LOH, alocações, boxing.
- `IDisposable`/`IAsyncDisposable`.
- ASP.NET Core middleware pipeline.
- Dependency injection sem transformar tudo em interface inútil.
- EF Core: tracking, projection, N+1, lazy loading, query translation.
- Diagnostics: `dotnet-counters`, `dotnet-trace`, dumps, logs estruturados.

### Como estudar

Crie uma API ASP.NET Core com endpoints:

- CPU-bound;
- I/O-bound;
- endpoint que bloqueia com `.Result`/`.Wait()`;
- endpoint assíncrono correto;
- endpoint com query EF Core ruim;
- endpoint com projection corrigida.

Rode carga e observe:

- thread count;
- request queue;
- GC heap size;
- allocation rate;
- exceptions/sec;
- latência p95/p99;
- SQL gerado pelo EF.

### Laboratórios

- **Lab: thread starvation.** Bloquear chamadas async com `.Result`, medir
  degradação, corrigir com async end-to-end.
- **Lab: GC pressure.** Gerar muitas strings/arrays grandes, observar LOH e GC,
  reduzir alocação com streaming/pooling quando fizer sentido.
- **Lab: EF Core real.** Criar N+1 proposital, capturar SQL, corrigir com
  projection/include adequado e medir.
- **Lab: cancellation.** Propagar `CancellationToken` até HTTP client e banco.

### Evidência de domínio

Você consegue diagnosticar alto uso de CPU/memória em .NET, diferenciar problema
de query de problema de runtime, e explicar por que async não é "criar thread".

### Referências

- [Microsoft Learn: Asynchronous programming with async and await](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
- [Microsoft .NET Blog: How async/await really works in C#](https://devblogs.microsoft.com/dotnet/how-async-await-really-works/)
- [Microsoft Learn: .NET garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/)
- [Microsoft Learn: dotnet-counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters)
- [Microsoft Learn: ASP.NET Core best practices](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices)
- [Microsoft Learn: EF Core efficient querying](https://learn.microsoft.com/en-us/ef/core/performance/efficient-querying)

## 3.2. Java/JVM e Spring em nível de produção

### Por que estudar

Java continua muito usado em enterprise, fintech, bancos, logística, indústria e
plataformas de alto volume. Spring domina grande parte desse mercado, mas usar
Spring sem entender JVM, threads, transações e proxy/AOP cria bugs difíceis.

### O que dominar

- JVM, bytecode no nível conceitual, heap e metaspace.
- G1/ZGC no nível operacional.
- Threads de plataforma vs virtual threads.
- Java Memory Model: happens-before, visibility, `volatile`, synchronized.
- `CompletableFuture`, structured concurrency quando aplicável.
- Spring IoC container.
- Spring AOP/proxies e implicações em `@Transactional`.
- Spring Boot Actuator.
- JPA/Hibernate: persistence context, dirty checking, fetch strategies, N+1.
- Pool de conexão.
- Transações e isolamento.

### Como estudar

Crie um serviço Spring Boot com:

- endpoint bloqueante tradicional;
- endpoint usando virtual threads;
- operação transacional com chamada interna que bypassa proxy;
- query JPA com N+1;
- actuator exposto com health, metrics e info;
- pool pequeno para simular saturação.

### Laboratórios

- **Lab: virtual threads.** Comparar throughput de I/O bloqueante com threads de
  plataforma e virtual threads; documentar quando não ajuda.
- **Lab: `@Transactional` trap.** Criar método transacional chamado internamente
  pela própria classe; provar que o proxy não intercepta; corrigir design.
- **Lab: JPA N+1.** Criar agregação com lazy loading ruim; medir queries;
  corrigir com fetch join/projection.
- **Lab: pool saturation.** Limitar HikariCP, subir concorrência, observar
  timeouts e métricas.

### Evidência de domínio

Você consegue explicar por que virtual threads ajudam I/O bloqueante mas não
resolvem CPU-bound, por que transação em Spring depende de proxy, e por que ORM
não elimina necessidade de entender SQL.

### Referências

- [Oracle Docs: Virtual Threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [OpenJDK: JDK 21 Project](https://openjdk.org/projects/jdk/21/)
- [Spring Framework Reference: Core Technologies](https://docs.spring.io/spring-framework/reference/core.html)
- [Spring Boot Reference: Production-ready features](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)

## 3.3. JavaScript/TypeScript além do framework

### Por que estudar

Frontend, Node, tooling, testes, automação e parte do ecossistema full stack
dependem de JavaScript/TypeScript. Senioridade exige entender event loop,
runtime, tipos, módulos, bundling, renderização e os limites do browser.

### O que dominar

- Event loop, tasks e microtasks.
- Promise, async/await e cancelamento com `AbortController`.
- Closure, prototype, module system.
- ESM vs CommonJS.
- TypeScript como typechecker, não como runtime.
- `strict`, narrowing, generics, mapped types, conditional types.
- Tipos para domínio vs tipos decorativos.
- Erros de tipagem que não protegem runtime.
- Node.js event loop e I/O.
- Bundlers, tree shaking, code splitting.

### Como estudar

Monte exemplos pequenos:

- ordem de execução entre call stack, promise, microtask e timeout;
- fetch cancelado com `AbortController`;
- tipo discriminated union para estado de UI;
- erro que TypeScript aceita mas quebra em runtime;
- build com bundle analyzer;
- Node script CPU-bound travando event loop.

### Laboratórios

- **Lab: event loop.** Prever ordem de logs antes de executar; depois comparar.
- **Lab: tipos de domínio.** Modelar `PaymentStatus`, `OrderState` ou
  `ProductionOrder` com union types e impedir estado inválido.
- **Lab: runtime validation.** Receber JSON externo e validar com schema; mostrar
  que TypeScript sozinho não valida entrada.
- **Lab: bundle.** Introduzir dependência pesada, medir bundle, substituir ou
  lazy-load.

### Evidência de domínio

Você consegue explicar por que TypeScript não valida dado vindo da rede, por que
uma promise resolvida entra antes de um timeout, e por que CPU-bound em Node pode
derrubar responsividade.

### Referências

- [MDN: JavaScript execution model](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)
- [Node.js: Event loop, timers, and nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [MDN: HTTP and Web APIs](https://developer.mozilla.org/en-US/docs/Web)

## 3.4. Linguagem de contraste: Go ou Rust

### Por que estudar

Você não precisa virar especialista em toda linguagem. Mas estudar uma linguagem
com modelo diferente força seu cérebro a separar fundamento de hábito. Go ajuda a
pensar simplicidade, concorrência explícita e serviços pequenos. Rust força
atenção em ownership, lifetime, erro explícito e segurança de memória. Mesmo que
você continue trabalhando com .NET, Java e TypeScript, esse contraste melhora seu
design.

### O que dominar

- Em Go: goroutines, channels, context cancellation, interfaces pequenas,
  tratamento explícito de erro, standard library.
- Em Rust: ownership, borrowing, lifetimes no nível prático, `Result`, `Option`,
  pattern matching, traits.
- Diferença entre ergonomia de runtime gerenciado e controle explícito.
- Onde cada linguagem brilha e onde adiciona custo para o time.

### Como estudar

Escolha uma, não as duas ao mesmo tempo. Reimplemente um laboratório pequeno já
feito em C#/Java/TypeScript:

- worker que consome fila;
- HTTP client com timeout e retry;
- parser de arquivo grande por streaming;
- CLI que valida dados;
- serviço pequeno com graceful shutdown.

Compare:

- quantidade de código;
- clareza de erro;
- uso de memória;
- concorrência;
- facilidade de onboarding;
- tooling.

### Laboratórios

- **Lab: worker em Go.** Consumir jobs com `context.Context`, limitar
  concorrência e encerrar com `SIGTERM`.
- **Lab: parser em Rust.** Ler arquivo grande sem carregar tudo em memória;
  tratar erro com `Result`.
- **Lab: comparação honesta.** Escrever ADR dizendo por que você manteria ou não
  essa linguagem em um produto real do seu time.

### Evidência de domínio

Você passa a reconhecer quais ideias pertencem à engenharia e quais pertencem só
ao costume da stack.

### Referências

- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
- [The Rust Programming Language](https://doc.rust-lang.org/book/)

---

# Parte 4: Backend Engineering

## 4.1. APIs de produção

### Por que estudar

CRUD simples não prepara para produção. API real tem contrato, autorização,
paginação, idempotência, versionamento, erro previsível, observabilidade, custo e
compatibilidade retroativa.

### O que dominar

- Contrato explícito: OpenAPI/Swagger, JSON Schema, protobuf quando fizer sentido.
- Semântica HTTP correta.
- DTOs e validação de entrada.
- Erros consistentes: problem details, correlation id, códigos úteis.
- Paginação cursor vs offset.
- Ordenação estável.
- Idempotency key.
- Rate limiting.
- Autenticação e autorização.
- Backward compatibility.
- API gateway e reverse proxy no nível conceitual.

### Como estudar

Crie uma API de pedidos de produção, pagamento ou estoque:

- criar pedido;
- consultar pedido;
- alterar status;
- cancelar;
- listar com paginação;
- endpoint idempotente;
- erro padronizado;
- OpenAPI versionado;
- logs com correlation id.

Depois escreva contrato de comportamento:

- o que é idempotente;
- quais status são finais;
- quais transições são proibidas;
- qual erro retorna para conflito;
- quais campos são estáveis.

### Laboratórios

- **Lab: contrato quebrado.** Alterar campo de resposta e ver teste de contrato
  falhar.
- **Lab: paginação real.** Popular 1 milhão de registros; comparar offset alto vs
  cursor.
- **Lab: erro operacional.** Retornar erro com trace id; localizar log pelo id.

### Evidência de domínio

Você consegue desenhar uma API que outro time consome sem reunião diária, e
consegue evoluir contrato sem quebrar cliente antigo.

### Referências

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [Microsoft: API design guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)

## 4.2. Persistência no backend

### Por que estudar

ORM acelera entrega, mas também esconde query ruim, transação longa e lock. Senior
precisa saber quando usar ORM, quando escrever SQL, quando projetar índice e
quando mudar modelo de acesso.

### O que dominar

- Unit of Work e persistence context.
- Tracking vs no-tracking.
- Lazy/eager loading.
- N+1.
- Projection.
- Batch write.
- Migrations.
- Transação curta.
- Pool de conexão.
- Conflito de concorrência.
- Optimistic vs pessimistic locking.
- Repository pattern sem esconder query importante.

### Como estudar

Pegue um domínio com relações reais: pedido, item, cliente, etapa de produção,
pagamento, estoque. Implemente:

- leitura detalhada;
- listagem;
- busca filtrada;
- atualização concorrente;
- relatório agregado;
- migration com rollback.

Meça SQL emitido, plano de execução, tempo e quantidade de round trips.

### Laboratórios

- **Lab: N+1 de ORM.** Gerar 100 pedidos com itens; listar pedidos e observar
  queries; corrigir sem carregar dado desnecessário.
- **Lab: concorrência.** Duas requisições alteram o mesmo estoque; implementar
  controle e teste.
- **Lab: migration perigosa.** Adicionar coluna `NOT NULL` em tabela grande de
  forma segura: expand/migrate/contract.

### Evidência de domínio

Você consegue revisar PR de persistência e apontar risco de lock, N+1, índice,
cardinalidade e transação longa.

### Referências

- [EF Core Performance](https://learn.microsoft.com/en-us/ef/core/performance/)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)

## 4.3. Mensageria, jobs e integração

### Por que estudar

Sistemas reais não são uma request síncrona bonita. Existem filas, jobs,
integrações lentas, parceiros instáveis, arquivos, eventos, reprocessamento,
duplicidade, ordem parcial e falha no meio.

### O que dominar

- Queue vs topic vs stream.
- At-most-once, at-least-once, effectively-once.
- Ack/nack/requeue.
- Dead-letter queue/exchange.
- Poison message.
- Retry com backoff.
- Idempotent consumer.
- Transactional outbox.
- Saga: orquestração vs coreografia.
- Event sourcing quando faz sentido e quando é excesso.
- CDC.
- Backpressure.
- Ordenação por partição/chave.
- Consumer lag.

### Como estudar

Implemente fluxo:

1. API recebe pedido.
2. Salva pedido e evento em outbox na mesma transação.
3. Relay publica evento.
4. Consumer processa pagamento fake.
5. Falha aleatória acontece.
6. Mensagem duplicada é entregue.
7. DLQ recebe poison message.
8. Reprocessamento manual ou automático é documentado.

### Laboratórios

- **Lab: outbox.** Derrubar processo entre commit no banco e publish na fila;
  provar que evento não se perde.
- **Lab: duplicidade.** Entregar a mesma mensagem duas vezes; provar
  idempotência.
- **Lab: DLQ.** Mensagem inválida vai para dead letter; criar ferramenta de
  inspeção/retry.
- **Lab: lag.** Consumer lento acumula backlog; expor métrica de lag e alerta.

### Evidência de domínio

Você consegue explicar por que "exactly once" geralmente não significa o que o
negócio imagina, e consegue desenhar consistência sem transação distribuída.

### Referências

- [RabbitMQ: Dead Letter Exchanges](https://www.rabbitmq.com/docs/3.13/dlx)
- [Apache Kafka: Design](https://kafka.apache.org/41/design/design/)
- [Microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox)
- [Microservices.io: Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)

---

# Parte 5: Banco de Dados e Dados

## 5.1. SQL, transações e isolamento

### Por que estudar

Banco é onde abstração bonita encontra verdade física: lock, índice, disco,
cardinalidade, estatística e concorrência. Bugs de transação viram dinheiro
duplicado, estoque negativo e relatório falso.

### O que dominar

- ACID sem frase decorada.
- MVCC.
- Isolation levels.
- Read committed, repeatable read, serializable.
- Lost update, dirty read, non-repeatable read, phantom read.
- Deadlock.
- Lock de linha, lock de tabela, predicate lock.
- Optimistic concurrency.
- Transação curta e boundary correto.
- `SELECT ... FOR UPDATE`.
- Consistência eventual.

### Como estudar

Use duas sessões SQL abertas. Faça uma transação segurar linha enquanto outra
tenta atualizar. Mude isolamento. Observe bloqueio, timeout e deadlock.

### Laboratórios

- **Lab: lost update.** Duas sessões debitam saldo; reproduzir bug; corrigir com
  versão, lock ou operação atômica.
- **Lab: deadlock.** Duas transações atualizam linhas em ordem inversa; observar
  deadlock; corrigir ordenação.
- **Lab: serializable.** Rodar conflito em isolamento serializable; tratar retry
  correto.

### Evidência de domínio

Você consegue dizer qual boundary transacional pertence a uma regra de negócio e
qual deve ficar fora para não segurar lock desnecessário.

### Referências

- [PostgreSQL: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL: Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html)
- Livro: *Designing Data-Intensive Applications*, Martin Kleppmann
- Livro: *Database Internals*, Alex Petrov

## 5.2. Índices e plano de execução

### Por que estudar

Dev que não lê plano de execução opera banco no escuro. Índice errado melhora uma
query e piora escrita, cache, storage e manutenção.

### O que dominar

- B-tree no nível mental.
- Seq scan, index scan, bitmap scan.
- Nested loop, hash join, merge join.
- Cardinalidade e estatísticas.
- Selectivity.
- Índice composto e ordem das colunas.
- Covering index/index-only scan.
- Partial index.
- Expression index.
- Sargability.
- Custo de índice em escrita.
- `EXPLAIN` vs `EXPLAIN ANALYZE`.
- `pg_stat_statements` ou equivalente.

### Como estudar

Crie tabela com milhões de linhas e distribuição de dados realista. Faça queries:

- filtro seletivo;
- filtro pouco seletivo;
- `LIKE '%texto'`;
- função em coluna;
- join com cardinalidade errada;
- ordenação paginada;
- índice composto em ordem errada.

Leia plano antes e depois de cada índice.

### Laboratórios

- **Lab: índice inútil.** Criar índice que o planner ignora; explicar por quê.
- **Lab: índice composto.** Testar `(tenant_id, created_at)` vs
  `(created_at, tenant_id)` em queries diferentes.
- **Lab: query não-sargable.** Usar função na coluna; corrigir com range ou
  expression index.
- **Lab: relatório pesado.** Transformar query de relatório em materialized view
  ou tabela agregada, quando justificável.

### Evidência de domínio

Você consegue anexar um `EXPLAIN ANALYZE` numa revisão e explicar o gargalo sem
chutar.

### Referências

- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL: Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL: Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- [Use The Index, Luke](https://use-the-index-luke.com/)
- [SQL Server: Query Processing Architecture Guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide)

## 5.3. Modelagem de dados e evolução de schema

### Por que estudar

Banco ruim força código ruim. Schema não é só armazenamento; é contrato de
consistência, performance e história do negócio.

### O que dominar

- Normalização e desnormalização consciente.
- Chaves naturais vs surrogate keys.
- Constraints como defesa: `NOT NULL`, `CHECK`, `UNIQUE`, FK.
- Auditoria.
- Soft delete e seus custos.
- Multi-tenancy.
- Migrações compatíveis com deploy contínuo.
- Expand/migrate/contract.
- Dados históricos vs estado atual.
- Retenção e privacidade.

### Como estudar

Modele o mesmo domínio de três formas:

- normalizado;
- leitura otimizada;
- event log/outbox.

Compare queries, constraints, risco de inconsistência e facilidade de evolução.

### Laboratórios

- **Lab: constraint salva sistema.** Deixe app tentar inserir estado inválido;
  constraint deve impedir.
- **Lab: deploy sem downtime.** Renomear campo sem quebrar versão antiga e nova
  da aplicação.
- **Lab: auditoria.** Registrar quem mudou status e quando, sem misturar com
  tabela principal de forma caótica.

### Evidência de domínio

Você consegue defender por que uma regra pertence ao banco, ao domínio ou ao
processo assíncrono.

---

# Parte 6: Arquitetura e Design de Software

## 6.1. Modular monolith antes de microservices

### Por que estudar

Microservice sem maturidade operacional vira monólito distribuído: mais rede,
mais deploy, mais observabilidade obrigatória, mais consistência difícil e mais
custo. A maioria dos sistemas deveria começar como monólito modular bem separado.

### O que dominar

- Módulo com boundary real.
- Acoplamento e coesão.
- Dependência unidirecional.
- API interna explícita.
- Banco compartilhado com ownership claro.
- Eventos internos.
- Testabilidade por módulo.
- Critérios para extrair serviço.

### Como estudar

Pegue um domínio com `Orders`, `Payments`, `Inventory`, `Users`, `Billing`.
Implemente em um único deploy, mas com módulos que não se atravessam.

Critérios:

- módulo não acessa tabela de outro módulo diretamente sem contrato;
- regra de negócio não depende de framework;
- eventos internos têm payload estável;
- testes por módulo rodam isolados;
- uma dependência circular reprova build.

### Laboratórios

- **Lab: boundary enforcement.** Criar teste/checagem que impede import indevido.
- **Lab: extração simulada.** Escolher um módulo e escrever o plano para virar
  serviço: dados, API, eventos, deploy, observabilidade, riscos.
- **Lab: monólito ruim para modular.** Refatorar feature pequena removendo
  dependência circular.

### Evidência de domínio

Você não escolhe microservices porque parece senior. Você escolhe quando o custo
de coordenação/deploy/escalabilidade justifica a complexidade distribuída.

### Referências

- [Martin Fowler: Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler: Microservices and the First Law of Distributed Objects](https://www.martinfowler.com/articles/distributed-objects-microservices.html)
- Livro: *Monolith to Microservices*, Sam Newman

## 6.2. Domain-Driven Design sem teatralizar arquitetura

### Por que estudar

DDD é útil quando a complexidade central está no domínio, não quando você quer
mais pastas. O objetivo é alinhar linguagem, regras, limites e modelo mental do
negócio.

### O que dominar

- Ubiquitous language.
- Bounded context.
- Entity vs value object.
- Aggregate e invariantes.
- Domain service quando a regra não pertence naturalmente a uma entidade.
- Domain event.
- Anti-corruption layer.
- Context map.
- Diferença entre DDD estratégico e tático.
- Quando CRUD simples é suficiente.

### Como estudar

Escolha domínio com regra real:

- produção industrial;
- logística;
- cobrança;
- controle de estoque;
- análise financeira;
- aprovação de orçamento.

Faça Event Storming simplificado:

- eventos de negócio;
- comandos;
- políticas;
- atores;
- sistemas externos;
- invariantes;
- contextos.

Depois implemente um aggregate pequeno com teste de invariantes.

### Laboratórios

- **Lab: aggregate enxuto.** Criar aggregate que protege transições de status sem
  carregar coleções gigantes.
- **Lab: linguagem ambígua.** Identificar termo que significa duas coisas em
  contextos diferentes; separar modelo.
- **Lab: regra pura.** Remover dependência de banco/framework de uma regra e
  testá-la em memória.

### Evidência de domínio

Você consegue explicar qual invariante seu aggregate protege e por que aquela
boundary existe. Se a explicação for "porque Clean Architecture manda", não vale.

### Referências

- [Martin Fowler: DDD Aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)
- [Martin Fowler: DDD tag](https://martinfowler.com/tags/domain%20driven%20design.html)
- Livro: *Domain-Driven Design*, Eric Evans
- Livro: *Implementing Domain-Driven Design*, Vaughn Vernon
- [DDD Crew resources](https://github.com/ddd-crew)

## 6.3. Design distribuído e resiliência

### Por que estudar

Em produção, tudo falha parcialmente: rede cai, fila atrasa, banco fica lento,
DNS falha, token expira, serviço responde 500, deploy muda contrato. Arquitetura
real assume falha como estado normal.

### O que dominar

- Timeout em toda chamada remota.
- Retry com backoff e jitter.
- Circuit breaker.
- Bulkhead.
- Rate limiting.
- Fallback honesto.
- Idempotência.
- Consistência eventual.
- Outbox.
- Saga.
- Cache aside.
- Backpressure.
- Graceful degradation.
- Feature flag.
- Blue/green, canary, rollback.
- SLO e error budget.

### Como estudar

Construa sistema com três serviços ou três módulos isolados:

- order;
- payment;
- notification.

Adicione falhas:

- payment lento;
- notification fora;
- duplicidade de evento;
- banco intermitente;
- deploy de contrato incompatível.

Instrumente e escreva postmortem.

### Laboratórios

- **Lab: timeout obrigatório.** Remover timeout e provar thread/pool preso;
  restaurar timeout e medir.
- **Lab: retry storm.** Fazer retry agressivo derrubar serviço; corrigir com
  backoff, jitter e limite.
- **Lab: fallback com verdade.** Diferenciar fallback que degrada UX de fallback
  que mente para o usuário.
- **Lab: postmortem.** Incidente simulado com linha do tempo, causa contribuidora,
  impacto, ação corretiva e prevenção.

### Evidência de domínio

Você consegue desenhar fluxo de falha antes do happy path.

### Referências

- [Azure Architecture Center: Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Google SRE Book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- Livro: *Release It!*, Michael Nygard
- Livro: *Designing Data-Intensive Applications*, Martin Kleppmann

---

# Parte 7: Frontend Engineering

## 7.1. Browser, renderização e performance

### Por que estudar

Frontend senior não é só componente bonito. É saber como browser baixa, parseia,
executa, renderiza, pinta, hidrata, mede e trava. Performance ruim vira perda de
conversão, painel inutilizável e custo indireto no backend.

### O que dominar

- Critical rendering path.
- DOM, CSSOM, layout, paint, composite.
- Main thread.
- Long tasks.
- Event loop no browser.
- Core Web Vitals: LCP, INP, CLS.
- Bundle size e code splitting.
- Hydration.
- Lazy loading.
- Imagens responsivas.
- Cache HTTP.
- DevTools Performance.
- Memory leaks em UI.

### Como estudar

Crie uma tela com tabela grande, filtros, gráficos e atualização em tempo real.
Depois:

- grave performance profile;
- marque long tasks;
- reduza bundle;
- virtualize lista;
- evite re-render desnecessário;
- corrija layout shift;
- meça antes/depois.

### Laboratórios

- **Lab: tabela pesada.** 50.000 linhas; comparar render direto vs virtualizado.
- **Lab: long task.** Função CPU-bound bloqueia input; mover para Web Worker.
- **Lab: CLS.** Imagem sem dimensão gera layout shift; corrigir com dimensões e
  skeleton real.
- **Lab: bundle budget.** Definir limite de bundle e reprovar build quando passar.

### Evidência de domínio

Você consegue abrir Chrome DevTools, gravar profile e apontar o gargalo de UI sem
ficar trocando biblioteca no chute.

### Referências

- [web.dev: Web Vitals](https://web.dev/articles/vitals)
- [Chrome DevTools: Performance panel](https://developer.chrome.com/docs/devtools/performance/overview)
- [MDN: JavaScript execution model](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)

## 7.2. Angular moderno e enterprise

### Por que estudar

Angular continua relevante em aplicações corporativas por opinião forte,
tooling, TypeScript, formulários, DI, roteamento e padrões enterprise. Mas
Angular mal usado vira árvore de componentes cara, RxJS confuso e change
detection excessivo.

### O que dominar

- Standalone components.
- Signals e computed state.
- RxJS quando o problema é stream/evento assíncrono.
- Diferença entre signal e observable.
- `switchMap`, `mergeMap`, `concatMap`, `exhaustMap`.
- `OnPush` e change detection.
- Zoneless e implicações.
- Forms reativos.
- Routing com guards/resolvers quando fizer sentido.
- HTTP interceptors.
- State local vs global.
- Componentes acessíveis.
- Testes de componente e E2E.

### Como estudar

Construa dashboard enterprise:

- lista paginada;
- busca typeahead;
- formulário complexo;
- websocket/event stream fake;
- permissões por papel;
- rota protegida;
- tabela pesada;
- teste E2E.

### Laboratórios

- **Lab: RxJS typeahead.** `debounceTime`, `distinctUntilChanged`, `switchMap` e
  cancelamento correto.
- **Lab: operador errado.** Trocar `switchMap` por `mergeMap` numa busca e
  demonstrar resposta fora de ordem.
- **Lab: signals.** Migrar estado local simples de observable manual para signal;
  manter stream assíncrono em RxJS quando fizer sentido.
- **Lab: change detection.** Medir renderizações antes/depois de OnPush/signals.

### Evidência de domínio

Você sabe explicar quando usar signal, observable, service, store ou simples
estado local. Não escolhe padrão por moda.

### Referências

- [Angular: Signals](https://angular.dev/guide/signals/)
- [Angular: Performance](https://angular.dev/best-practices/performance)
- [Angular: Zoneless](https://angular.dev/guide/zoneless)
- [RxJS Operators](https://rxjs.dev/guide/operators)
- [Learn RxJS](https://www.learnrxjs.io/)

## 7.3. React/Next.js para entender o outro eixo do mercado

### Por que estudar

Mesmo que você use Angular, conhecer React/Next melhora leitura de mercado e
arquitetura frontend moderna: server rendering, hydration, server/client
boundary, cache, streaming e component composition.

### O que dominar

- Render e commit.
- State e reducer.
- Effects e seus riscos.
- Component composition.
- Server Components vs Client Components.
- SSR, SSG, streaming e hydration.
- Cache e revalidação.
- Data fetching no servidor vs cliente.
- Bundle enviado ao browser.
- Quando Next.js complica mais do que ajuda.

### Como estudar

Implemente a mesma feature em Angular e Next:

- listagem;
- detalhe;
- formulário;
- autenticação mock;
- pagina cacheável;
- componente interativo.

Compare:

- bundle;
- rendering path;
- caching;
- UX;
- complexidade mental;
- testabilidade.

### Laboratórios

- **Lab: server/client boundary.** Criar componente que usa `window` e quebrar no
  servidor; corrigir com boundary correta.
- **Lab: hydration.** Simular mismatch e explicar causa.
- **Lab: cache.** Criar página com dado stale e entender política.

### Evidência de domínio

Você consegue entrar num projeto React/Next e entender onde o código roda:
servidor, cliente, build ou edge.

### Referências

- [React: Managing State](https://react.dev/learn/managing-state)
- [React: Render and Commit](https://react.dev/learn/render-and-commit)
- [Next.js App Router](https://nextjs.org/docs/app)
- [Next.js: Server and Client Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)

## 7.4. Acessibilidade como competência técnica

### Por que estudar

Acessibilidade não é detalhe visual. É contrato de uso, risco legal, qualidade de
produto e engenharia de interface. Componente inacessível é componente quebrado
para parte dos usuários.

### O que dominar

- HTML semântico antes de ARIA.
- Keyboard navigation.
- Focus management.
- Label, name, role, value.
- Contraste.
- Form errors acessíveis.
- Dialog, combobox, tabs, menu.
- Screen reader basics.
- WCAG 2.2.
- Teste manual com teclado.
- Axe/Lighthouse como apoio, não como garantia completa.

### Como estudar

Pegue componentes comuns e implemente certo:

- modal;
- combobox/autocomplete;
- tabs;
- toast/status message;
- formulário com erro;
- tabela com ordenação.

Teste sem mouse.

### Laboratórios

- **Lab: modal acessível.** Trap de foco, ESC, retorno de foco, label.
- **Lab: formulário.** Erros anunciados, campos associados, foco no erro.
- **Lab: autocomplete.** Implementar conforme APG e comparar com leitor de tela.

### Evidência de domínio

Você consegue revisar componente visual e apontar falhas de teclado, foco e
semântica sem depender só de ferramenta automática.

### Referências

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C WAI-ARIA Overview](https://www.w3.org/WAI/standards-guidelines/aria/)
- [W3C ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [MDN: Accessibility](https://developer.mozilla.org/docs/Web/Accessibility)

---

# Parte 8: Segurança

## 8.1. Segurança web aplicada

### Por que estudar

Segurança não é fase final. É requisito estrutural. Falha de autorização, segredo
vazado, dependência vulnerável ou log com dado sensível pode destruir produto,
empresa e carreira.

### O que dominar

- OWASP Top 10.
- Broken access control.
- Injection.
- Security misconfiguration.
- Cryptographic failures.
- Authentication vs authorization.
- Session, cookie, JWT, OAuth2/OIDC.
- CSRF, XSS, SSRF.
- Rate limiting e abuse prevention.
- Secrets management.
- Dependency scanning.
- Supply chain.
- Logs sem dados sensíveis.
- Threat modeling.

### Como estudar

Pegue sua API e faça um threat model simples:

- ativos;
- atores;
- entradas;
- fronteiras de confiança;
- abuso provável;
- controles;
- logs necessários;
- testes de segurança.

Depois implemente falhas propositalmente e corrija.

### Laboratórios

- **Lab: Broken access control.** Usuário acessa pedido de outro tenant; criar
  teste que falha; corrigir no domínio/query.
- **Lab: XSS.** Renderizar input sem escape em app de teste; corrigir.
- **Lab: segredo vazado.** Simular secret em repositório; adicionar scan e
  rotação documentada.
- **Lab: JWT mal validado.** Aceitar token sem validar issuer/audience; corrigir.

### Evidência de domínio

Você consegue fazer revisão de PR procurando abuso, não só bug feliz.

### Referências

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/)
- [OWASP Developer Guide](https://owasp.org/www-project-developer-guide/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

## 8.2. Segurança em sistemas com IA

### Por que estudar

IA entrou no desenvolvimento e em produto. Isso cria ganho real, mas também
prompt injection, vazamento de dados, dependência de saída não confiável,
automação destrutiva e falsa sensação de correção.

### O que dominar

- LLM output como dado não confiável.
- Prompt injection.
- Tool/function calling com autorização.
- Dados sensíveis no prompt.
- Logging de prompts e respostas.
- Human-in-the-loop para ação destrutiva.
- Avaliação automatizada.
- Guardrails como camada, não como garantia total.
- Revisão humana de código gerado.
- Testes e diffs como contrato.

### Como estudar

Use IA em tarefas reais, mas com protocolo:

- pedir plano;
- pedir hipóteses;
- pedir testes;
- revisar diff;
- rodar suite;
- checar documentação oficial;
- registrar onde a IA errou;
- transformar erro em checklist.

### Laboratórios

- **Lab: agente com permissão limitada.** Criar script que só pode operar em
  diretório seguro; testar tentativa de ação fora do escopo.
- **Lab: saída não confiável.** LLM retorna JSON inválido ou perigoso; validar
  schema e rejeitar.
- **Lab: código gerado.** Aceitar sugestão errada propositalmente; teste deve
  capturar.

### Evidência de domínio

Você usa IA para acelerar investigação e implementação, mas mantém autoria
técnica: requisito, teste, validação, revisão e responsabilidade continuam seus.

### Referências

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Stack Overflow Developer Survey 2025: AI](https://survey.stackoverflow.co/2025/ai)

---

# Parte 9: DevOps, Plataforma e Produção

## 9.1. Containers e Docker

### Por que estudar

Container não é "mini VM". É processo isolado com filesystem, rede, limites,
imagem e contrato de execução. Usar Docker bem reduz diferença entre dev e prod;
usar mal cria imagem gigante, build lento, secret vazado e processo que não para.

### O que dominar

- Imagem vs container.
- Layer cache.
- Multi-stage build.
- `.dockerignore`.
- Usuário não-root.
- Healthcheck.
- Volumes.
- Network.
- Compose para ambiente local.
- Build reproducível.
- SBOM/provenance quando necessário.
- Sinais e PID 1.

### Como estudar

Containerize uma API com banco e fila local. Depois:

- reduza imagem;
- rode como non-root;
- adicione healthcheck;
- injete config por env;
- simule restart;
- garanta shutdown.

### Laboratórios

- **Lab: imagem magra.** Comparar imagem SDK vs runtime; medir tamanho.
- **Lab: secret.** Mostrar secret em layer de imagem e corrigir.
- **Lab: PID 1.** Processo que ignora sinal; corrigir entrypoint.

### Evidência de domínio

Você consegue olhar Dockerfile e apontar risco de segurança, cache ruim, imagem
grande e comportamento incorreto em shutdown.

### Referências

- [Docker Docs](https://docs.docker.com/)
- [Docker Compose Docs](https://docs.docker.com/compose/)

## 9.2. Kubernetes e orquestração

### Por que estudar

Kubernetes é padrão de fato em muita infraestrutura cloud native, mas não deve
ser fetiche. Você estuda porque precisa entender como workloads rodam, escalam,
falham, reiniciam, recebem tráfego e leem configuração.

### O que dominar

- Pod.
- Deployment.
- ReplicaSet.
- Service.
- Ingress.
- ConfigMap e Secret.
- Requests e limits.
- Liveness, readiness e startup probes.
- Rolling update.
- Rollback.
- Horizontal Pod Autoscaler.
- Jobs/CronJobs.
- StatefulSet quando fizer sentido.
- Logs e eventos.
- Namespaces e RBAC.

### Como estudar

Suba ambiente local com kind/minikube ou cluster barato. Faça deploy de:

- API;
- worker;
- banco apenas para laboratório;
- fila;
- ingress.

Simule:

- pod crashando;
- readiness falhando;
- rolling update;
- limite de CPU/memória;
- config errada;
- rollback.

### Laboratórios

- **Lab: readiness.** App sobe mas não está pronta; corrigir probe.
- **Lab: OOMKilled.** Limite baixo mata pod; observar evento e métrica.
- **Lab: rolling update.** Deploy com bug; rollback documentado.
- **Lab: autoscaling.** Carga aumenta; HPA reage; discutir limites.

### Evidência de domínio

Você entende Kubernetes como contrato operacional da aplicação, não como YAML
místico.

### Referências

- [Kubernetes Docs: Workloads](https://kubernetes.io/docs/concepts/workloads/)
- [Kubernetes Docs](https://kubernetes.io/docs/)
- [CNCF Annual Cloud Native Survey 2026](https://www.cncf.io/reports/the-cncf-annual-cloud-native-survey/)

## 9.3. CI/CD e entrega segura

### Por que estudar

Código que só você consegue publicar é risco. Entrega profissional precisa de
pipeline reproduzível, teste, segurança, artefato versionado, rollback e
visibilidade.

### O que dominar

- Build determinístico.
- Lint, format e typecheck.
- Testes em camadas.
- Scan de dependência.
- Scan de secret.
- Artefato imutável.
- Versionamento semântico quando aplicável.
- Migration segura.
- Feature flag.
- Canary/blue-green.
- Rollback.
- Release notes.

### Como estudar

Monte pipeline para projeto full stack:

- backend;
- frontend;
- testes unitários;
- testes integração;
- build de imagem;
- scan;
- deploy local/staging;
- smoke test;
- rollback documentado.

### Laboratórios

- **Lab: pipeline quebra cedo.** Typecheck/lint falha antes de build pesado.
- **Lab: migration em pipeline.** Migration incompatível reprova teste.
- **Lab: smoke test.** Deploy sobe mas endpoint crítico falha; pipeline bloqueia.

### Evidência de domínio

Você consegue entregar mudança pequena várias vezes com risco controlado.

## 9.4. Observabilidade e SRE

### Por que estudar

Log solto não é observabilidade. Produção exige responder: o que quebrou, onde,
quando, para quem, com qual impacto e se está piorando.

### O que dominar

- Logs estruturados.
- Métricas.
- Traces distribuídos.
- Correlation/trace id.
- RED: rate, errors, duration.
- USE: utilization, saturation, errors.
- SLI, SLO, SLA.
- Error budget.
- Alertas acionáveis.
- Dashboard útil.
- Runbook.
- Postmortem sem caça às bruxas.

### Como estudar

Instrumente API + worker + banco/fila com OpenTelemetry. Gere trace de uma
requisição que passa por backend, fila e consumer.

### Laboratórios

- **Lab: trace distribuído.** Uma operação de pedido aparece como trace único.
- **Lab: alerta ruim.** Criar alerta por CPU que dispara sem impacto; substituir
  por alerta baseado em SLO.
- **Lab: log útil.** Transformar log textual em log estruturado com `trace_id`,
  `user_id`/tenant seguro, operação e resultado.
- **Lab: postmortem.** Escrever incidente simulado com ação preventiva real.

### Evidência de domínio

Você consegue diagnosticar incidente com dados, não com palpite.

### Referências

- [OpenTelemetry Docs](https://opentelemetry.io/docs/)
- [OpenTelemetry Observability Primer](https://opentelemetry.io/docs/concepts/observability-primer/)
- [Google SRE Book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

---

# Parte 10: Testes e Qualidade

## 10.1. Estratégia de testes

### Por que estudar

Teste não é ritual. É ferramenta de feedback, design e confiança. Teste ruim
deixa o time lento e cego. Teste bom permite mudar sistema sem medo irracional.

### O que dominar

- Unit test.
- Integration test.
- Contract test.
- Component test.
- E2E test.
- Smoke test.
- Test pyramid/test trophy como modelos econômicos, não dogma.
- Test data management.
- Flaky tests.
- Teste de concorrência.
- Teste de migração.
- Teste de segurança básico.
- Teste de performance quando há risco.

### Como estudar

Para cada feature, pergunte:

- qual regra pura merece teste unitário?
- qual integração real precisa subir banco/fila?
- qual contrato protege outro time?
- qual fluxo crítico merece E2E?
- o que não vale automatizar?

### Laboratórios

- **Lab: Testcontainers.** Testar repository contra PostgreSQL real em container.
- **Lab: contrato.** Consumer e provider validam mudança de API.
- **Lab: flaky.** Criar teste dependente de tempo; corrigir com controle de
  relógio/fake clock.
- **Lab: concorrência.** Duas threads/requisições disputam recurso; teste prova
  proteção.

### Evidência de domínio

Você sabe escolher o teste mais barato que captura o risco real.

### Referências

- [Martin Fowler: Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html)
- [Martin Fowler: The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Google Testing Blog: Fixing a Test Hourglass](https://testing.googleblog.com/2020/11/fixing-test-hourglass.html)
- [Testcontainers for Java](https://java.testcontainers.org/)
- [Docker Docs: Testcontainers](https://docs.docker.com/testcontainers/)
- [Playwright Docs](https://playwright.dev/docs/intro)

## 10.2. Code review e manutenção

### Por que estudar

Senioridade aparece muito em revisão. O sênior protege o sistema contra
complexidade acidental, risco operacional e inconsistência de domínio.

### Checklist de revisão

- O requisito está claro?
- A mudança preserva contrato público?
- Há validação de entrada?
- Autorização está no lugar certo?
- A transação é curta e correta?
- Existe risco de N+1?
- Existe índice para novo padrão de consulta?
- Há timeout em chamada remota?
- Retry é idempotente?
- Logs têm contexto sem vazar dado sensível?
- Testes cobrem o risco, não só linha feliz?
- Nome expressa domínio?
- Abstração reduziu complexidade real?
- O deploy é reversível?

### Laboratório

Pegue PR antigo seu ou de projeto open source. Faça revisão como se fosse dono do
sistema por dois anos. Escreva comentários objetivos com risco, evidência e
sugestão.

### Evidência de domínio

Seus reviews melhoram clareza e reduzem risco sem virar debate estético infinito.

---

# Parte 11: Projetos Integradores

Projetos integradores são onde o roadmap deixa de ser leitura e vira carreira.
Faça poucos, mas faça com profundidade.

## Projeto A: API de pedidos com consistência real

### Objetivo

Construir backend que processa pedidos, pagamento fake, estoque e notificação
com consistência, idempotência e observabilidade.

### Requisitos

- API REST com OpenAPI.
- PostgreSQL.
- Transações corretas.
- Outbox.
- RabbitMQ ou Kafka.
- Consumer idempotente.
- DLQ.
- Testcontainers.
- Logs estruturados.
- Trace distribuído.
- Dashboard básico.
- README com arquitetura e falhas simuladas.

### Falhas obrigatórias

- pagamento duplicado;
- consumer cai após processar e antes de ack;
- banco lento;
- mensagem inválida;
- deploy com contrato alterado;
- retry agressivo.

### Entregáveis

- ADRs;
- diagramas simples;
- testes;
- benchmark de carga;
- postmortem simulado;
- instruções de reprocessamento.

## Projeto B: Dashboard enterprise de produção

### Objetivo

Construir frontend Angular ou React/Next para operação diária, com performance,
acessibilidade e estado complexo.

### Requisitos

- Tabela grande virtualizada.
- Filtros e paginação.
- Typeahead com cancelamento.
- Formulário complexo.
- Permissões por papel.
- Estados de loading/empty/error.
- Acessibilidade de teclado.
- Teste E2E com Playwright.
- Medição de Core Web Vitals.
- Bundle budget.

### Falhas obrigatórias

- resposta fora de ordem em busca;
- layout shift;
- componente inacessível;
- memória crescendo ao navegar;
- bundle pesado.

### Entregáveis

- profile do DevTools antes/depois;
- relatório de acessibilidade;
- testes E2E;
- README com decisões de estado.

## Projeto C: Laboratório de banco com milhões de linhas

### Objetivo

Dominar query plans, índices, isolamento e migrações.

### Requisitos

- PostgreSQL com dataset grande.
- Queries lentas propositalmente.
- `EXPLAIN ANALYZE` salvo.
- Índices alternativos.
- Simulação de lock/deadlock.
- Migração sem downtime.
- Relatório técnico.

### Entregáveis

- planos antes/depois;
- justificativa de índices;
- scripts reprodutíveis;
- análise de trade-offs.

## Projeto D: Plataforma local de produção

### Objetivo

Rodar sistema completo em Docker/Kubernetes local com CI/CD e observabilidade.

### Requisitos

- Dockerfiles multi-stage.
- Compose local.
- Manifests Kubernetes.
- Probes.
- Requests/limits.
- OpenTelemetry.
- Prometheus/Grafana ou stack equivalente.
- Pipeline de build/test.
- Smoke test.
- Rollback documentado.

### Entregáveis

- runbook;
- dashboard;
- alertas;
- incident report;
- checklist operacional.

## Projeto E: Refatoração de legado

### Objetivo

Pegar código bagunçado e melhorar sem reescrever tudo.

### Requisitos

- Caracterizar comportamento com testes.
- Identificar boundaries.
- Remover dependência circular.
- Isolar regra de negócio.
- Melhorar nomes.
- Adicionar observabilidade.
- Medir antes/depois.

### Entregáveis

- plano incremental;
- testes de caracterização;
- PRs pequenos;
- ADR;
- relatório de risco removido.

---

# Parte 12: Como medir evolução

## Nível 1: Operador consciente

Você consegue usar ferramenta e ler documentação básica.

Evidências:

- cria API funcional;
- escreve SQL simples;
- usa Docker local;
- faz teste unitário;
- entende erro comum.

## Nível 2: Implementador confiável

Você entrega feature com validação, teste, contrato e manutenção razoável.

Evidências:

- evita N+1 comum;
- usa transação correta;
- cria endpoint idempotente;
- escreve testes de integração;
- instrumenta logs úteis;
- corrige bug sem espalhar gambiarra.

## Nível 3: Engenheiro de produção

Você projeta considerando falha, operação, custo e evolução.

Evidências:

- desenha outbox/idempotência;
- lê query plan;
- diagnostica runtime;
- faz postmortem;
- define SLO;
- revisa segurança;
- cria rollback.

## Nível 4: Senior consistente

Você melhora sistema e time.

Evidências:

- reduz complexidade sem heroísmo;
- guia decisões com trade-offs;
- ensina fundamentos;
- cria padrões locais úteis;
- evita overengineering;
- negocia escopo com clareza técnica;
- assume responsabilidade por produção.

## Nível 5: Referência técnica

Você influencia arquitetura, produto e operação com visão sistêmica.

Evidências:

- define estratégia técnica;
- alinha negócio, risco e engenharia;
- cria plataforma interna;
- lidera incidentes;
- desenvolve pessoas;
- decide quando não construir.

---

# Parte 13: Rotina de estudo sem prazo fixo

Use ciclos, não calendário rígido.

## Ciclo de um tema

1. Escolha um problema, não uma tecnologia.
2. Leia documentação oficial suficiente para montar o primeiro experimento.
3. Faça laboratório mínimo.
4. Quebre o laboratório.
5. Meça.
6. Corrija.
7. Escreva o que aprendeu.
8. Aplique em projeto integrador.
9. Peça revisão ou compare com comunidade.
10. Volte para a documentação com perguntas melhores.

## Template de anotação

Use este formato para cada assunto:

```md
# Tema

## Problema real

## O que eu achava antes

## O que a documentação garante

## O que ela não garante

## Laboratório

## Falha reproduzida

## Métrica antes/depois

## Decisão técnica

## Quando usar

## Quando evitar

## Links
```

## Anti-metas

Evite metas ruins:

- "terminar curso";
- "aprender Kubernetes";
- "ver playlist";
- "usar microservices";
- "colocar IA no projeto";
- "migrar para framework novo".

Prefira metas técnicas:

- "provar que retry não duplica pagamento";
- "reduzir p95 de 900 ms para 250 ms explicando o gargalo";
- "remover N+1 e anexar plano";
- "fazer deploy com rollback testado";
- "bloquear acesso cross-tenant com teste";
- "explicar por que este módulo não deve virar microservice".

---

# Parte 14: Referências principais

## Mercado e radar

- [Stack Overflow Developer Survey 2025: Technology](https://survey.stackoverflow.co/2025/technology/)
- [Stack Overflow Developer Survey 2025: AI](https://survey.stackoverflow.co/2025/ai)
- [JetBrains Developer Ecosystem 2025](https://devecosystem-2025.jetbrains.com/)
- [CNCF Annual Cloud Native Survey 2026](https://www.cncf.io/reports/the-cncf-annual-cloud-native-survey/)
- [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar)

## Fundamentos

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web)
- [The Linux Programming Interface](https://www.man7.org/tlpi/index.html)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- Livro: *Computer Systems: A Programmer's Perspective*, Bryant e O'Hallaron
- Livro: *Designing Data-Intensive Applications*, Martin Kleppmann
- Livro: *Database Internals*, Alex Petrov

## Backend e runtimes

- [.NET async/await](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
- [.NET diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/)
- [.NET garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/)
- [ASP.NET Core best practices](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices)
- [EF Core performance](https://learn.microsoft.com/en-us/ef/core/performance/)
- [Oracle Java Virtual Threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/)
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Effective Go](https://go.dev/doc/effective_go)
- [The Rust Programming Language](https://doc.rust-lang.org/book/)

## Dados

- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Use The Index, Luke](https://use-the-index-luke.com/)
- [SQL Server Query Processing Architecture](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide)

## Arquitetura e sistemas distribuídos

- [Martin Fowler: Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler: DDD Aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)
- [Microservices.io patterns](https://microservices.io/patterns/index.html)
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)
- [RabbitMQ Documentation](https://www.rabbitmq.com/docs)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)

## Frontend

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Angular Docs](https://angular.dev/)
- [Angular Performance](https://angular.dev/best-practices/performance)
- [React Docs](https://react.dev/)
- [Next.js Docs](https://nextjs.org/docs)
- [web.dev Performance](https://web.dev/performance)
- [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/overview)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/)

## Segurança

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/)
- [OWASP Developer Guide](https://owasp.org/www-project-developer-guide/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Operação, cloud e testes

- [Docker Docs](https://docs.docker.com/)
- [Kubernetes Docs](https://kubernetes.io/docs/)
- [OpenTelemetry Docs](https://opentelemetry.io/docs/)
- [Martin Fowler: Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html)
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Google Testing Blog](https://testing.googleblog.com/)
- [Testcontainers](https://testcontainers.com/)
- [Playwright](https://playwright.dev/)

---

# Parte 15: Critério final

Este roadmap está funcionando se, depois de alguns ciclos, você perceber que está
fazendo perguntas melhores:

- "Qual garantia esse broker me dá sob falha?"
- "Essa regra precisa ser transacional?"
- "Esse índice ajuda esta query ou só pesa escrita?"
- "Esse componente é usável sem mouse?"
- "Meu retry pode piorar o incidente?"
- "Como vou saber em produção que isso quebrou?"
- "Qual é o rollback?"
- "Qual complexidade estou comprando?"
- "O que eu consigo provar com teste e métrica?"

Esse é o ponto: sair de executor de ticket para engenheiro que entende sistemas.
