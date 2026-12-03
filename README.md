# Conectando a um banco de dados com Java (1)
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Conectando um banco de dados SQL,  através do Java (intellij)

## O que pratiquei aqui
- Conexão JDBC com `ConnectionFactory`
- Teste da conexão em `MainTeste`

## Stack
- Java · JDBC · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: adicione o driver JDBC do banco ao projeto no IntelliJ, ajuste usuário e senha em `ConnectionFactory` e rode `MainTeste`.

## Por onde começar a ler
- [`src/conexao/ConnectionFactory.java`](src/conexao/ConnectionFactory.java) — fábrica de conexões
- [`src/conexao/MainTeste.java`](src/conexao/MainTeste.java) — teste de conexão

## O que eu faria diferente hoje
- Usar Maven, pool de conexões (HikariCP) e variáveis de ambiente para a senha.
- Passar para Spring Data JPA.
