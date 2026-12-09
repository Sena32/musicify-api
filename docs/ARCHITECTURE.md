# Arquitetura: Musicify API

## Visão geral

API REST em **Spring Boot 2.2** organizada em camadas: resources (controllers REST), services (com uma interface genérica `IService`) e repositories (Spring Data JPA). Os dados ficam no PostgreSQL, e o Hibernate cria e atualiza as tabelas automaticamente (`ddl-auto=update`).

```mermaid
flowchart LR
    Client[Cliente HTTP] --> Web["web/*Resource<br/>/api/..."]
    Web --> Service["service/*Service<br/>(IService)"]
    Service --> Repo["repository/*Repository<br/>Spring Data JPA"]
    Repo --> DB[(PostgreSQL<br/>dbMusicas)]
```

## Camadas

| Camada | Responsabilidade | Pacote |
|---|---|---|
| web | Controllers REST de cada recurso | `dev.fujioka.ailton.ApiMusica.web` |
| service | Regras de CRUD, implementando `IService` | `dev.fujioka.ailton.ApiMusica.service` |
| repository | Acesso ao banco com Spring Data JPA | `dev.fujioka.ailton.ApiMusica.repository` |
| model | Entidades JPA: `User`, `Playlist`, `Musica`, `Autor`, `Comentario` | `dev.fujioka.ailton.ApiMusica.model` |
| exception | `EntityNotFoundException` | `dev.fujioka.ailton.ApiMusica.exception` |

As cinco entidades são independentes: não há relacionamentos entre elas.

## Rotas

Base URL: `http://localhost:8081/api`. Os cinco recursos seguem o mesmo padrão:

| Rota | Método | Descrição |
|---|---|---|
| `/api/{recurso}` | GET | Lista todos |
| `/api/{recurso}/{id}` | GET | Busca por id |
| `/api/{recurso}` | POST | Cadastra |
| `/api/{recurso}` | PUT | Atualiza |
| `/api/{recurso}` | DELETE | Remove (pelo corpo da requisição) |
| `/api/{recurso}/{id}` | DELETE | Remove por id |

Recursos: `user`, `playlist`, `musica`, `autor` e `comentario`.

## Pontos de atenção

- `GET /api/user` devolve as senhas dos usuários em texto puro, e elas são gravadas sem hash.
- A dependência `spring-boot-starter-data-rest` expõe os repositórios automaticamente, além dos controllers.
- Não há autenticação.
- Spring Boot 2.2.4 está fora de suporte.
- O único teste é o do scaffold, e há duas cópias dele em pacotes diferentes.
