# Setup: Musicify API

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| JDK | 11 ou superior | `java -version` |
| PostgreSQL | rodando em `localhost:5432` | `psql --version` |

O Maven não precisa estar instalado: o projeto usa o Maven Wrapper (`./mvnw`).

## Banco de dados

A configuração fica em `src/main/resources/application.properties`:

| Propriedade | Valor padrão |
|---|---|
| `server.port` | `8081` |
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/dbMusicas` |
| `spring.datasource.username` | `postgres` |
| `spring.datasource.password` | senha do PostgreSQL local |

Crie o banco antes de rodar:

```bash
createdb -U postgres dbMusicas
```

As tabelas são criadas automaticamente pelo Hibernate (`spring.jpa.hibernate.ddl-auto=update`).

## Rodando localmente

```bash
git clone https://github.com/Sena32/musicify-api.git
cd musicify-api
./mvnw spring-boot:run
```

A API abre em http://localhost:8081/api.

## Problemas comuns

| Sintoma | Solução |
|---|---|
| `Connection refused` ao subir | O PostgreSQL não está rodando em `localhost:5432`. |
| `database "dbMusicas" does not exist` | Crie o banco com `createdb -U postgres dbMusicas`. |
| Erro de autenticação no banco | Ajuste `spring.datasource.username` e `spring.datasource.password` no `application.properties`. |
