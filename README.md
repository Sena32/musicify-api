<div align="center">

# Musicify API

**API REST de estudo em Spring Boot com CRUD de usuários, playlists, músicas, autores e comentários.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/musicify-api)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/musicify-api/issues)

</div>

## Sobre

Aplicação criada para estudar CRUD, boas práticas REST e persistência de dados com Spring Boot. Ela simula um sistema de gerenciamento de músicas, playlists, autores e comentários.

## Funcionalidades

- CRUD de usuários, playlists, músicas, autores e comentários
- Busca por id e exclusão por id em todos os recursos
- Tratamento de entidade não encontrada

## Stack

Java 11 · Spring Boot 2.2 · Spring Data JPA · PostgreSQL · Maven

## Como rodar

Pré-requisitos: JDK 11+ e PostgreSQL rodando em `localhost:5432` com o banco `dbMusicas`.

```bash
./mvnw spring-boot:run
```

A API abre em http://localhost:8081/api. Configuração do banco e lista de rotas em [docs/SETUP.md](docs/SETUP.md) e [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Testes

Ainda não há testes automatizados: o único teste é o do scaffold do Spring Boot. Próximo passo: testes de integração dos controllers com MockMvc.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): camadas, rotas, entidades e pontos de atenção
- [Setup](docs/SETUP.md): banco de dados, execução e problemas comuns

## O que estudei aqui

- API REST em camadas (resource, service, repository) com Spring Boot
- Persistência com Spring Data JPA e Hibernate
- Interface genérica de serviço para CRUD
- Tratamento de exceções para recursos não encontrados

## Roadmap

- [x] CRUD dos cinco recursos
- [ ] Esconder a senha nas respostas (DTO de saída) e guardar com BCrypt
- [ ] Autenticação
- [ ] `docker-compose` com PostgreSQL
- [ ] Atualizar para Spring Boot 3 e Java 17
- [ ] Testes com MockMvc e CI no GitHub Actions

---
<div align="center">

Feito por <a href="https://github.com/Sena32">Ailton Sena</a>

[![GitHub Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sena32/)
[![Linkedin Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailtonsenap/)

</div>
