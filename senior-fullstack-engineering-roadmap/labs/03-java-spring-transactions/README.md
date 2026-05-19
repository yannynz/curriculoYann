# Lab 03: Java, Spring proxies e transações

## Objetivo

Entender onde `@Transactional` funciona, onde não funciona, e como isso afeta
consistência.

## Fundamentos

Estude:

- Spring IoC;
- proxies/AOP;
- `@Transactional`;
- isolation levels;
- JPA persistence context;
- virtual threads.

## Implementação sugerida

Crie Spring Boot API com:

- serviço que chama método `@Transactional` internamente;
- serviço corrigido por boundary adequada;
- operação com JPA que gera N+1;
- endpoint com pool de conexão pequeno;
- actuator habilitado.

## Falhas obrigatórias

- chamada interna bypassa proxy e transação não abre como esperado;
- N+1 aparece nos logs;
- pool saturado gera timeout;
- operação longa segura transação desnecessariamente.

## Evidências

- logs SQL;
- teste de integração;
- actuator metrics;
- explicação do proxy;
- comparação de JPA query antes/depois.

## Critérios de aceitação

- Você demonstra o bug antes da correção.
- A correção muda boundary, não só espalha annotation.
- O README explica por que ORM não substitui SQL.

## Referências

- https://docs.spring.io/spring-framework/reference/core.html
- https://docs.spring.io/spring-framework/reference/data-access/transaction.html
- https://docs.spring.io/spring-boot/reference/actuator/index.html
- https://docs.spring.io/spring-data/jpa/reference/

