# Gerenciador de Produção Industrial

Sistema completo para gerenciamento de produção industrial, composto por uma API REST e um frontend web.

## Funcionalidades

- Gerenciamento de produtos
- Gerenciamento de matérias-primas
- Associação entre produtos e matérias-primas
- Recomendação de produção baseada no estoque disponível

## Stack

### Backend
- Java 21+ com Spring Boot
- PostgreSQL
- Arquitetura em camadas (Controller, Service, Repository)
- DTOs para transferência de dados

### Frontend
- React 19 com TypeScript
- Vite
- Tailwind CSS
- React Query + Axios

## Pré-requisitos

- Docker
- Docker Compose

## Como executar

### 1. Clone o projeto

Este repositório contém submodules. Para clonar corretamente:

```bash
# Clone com submodules simultaneamente (recomendado)
git clone --recurse-submodules <repositorio-url>
cd industry-full-stack

# OU se já clonou sem submodules, inicialize-os manualmente:
git submodule update --init --recursive
```

### 2. Inicie os containers

Na raiz do projeto, execute:

```bash
docker-compose up --build
```

Este comando ira criar e iniciar:
- **PostgreSQL** - Banco de dados
- **API** - Backend Spring Boot
- **Frontend** - Interface web em React

### 3. Acesse a aplicação

| Serviço | URL |
|---------|-----|
| Frontend | http://localhost:80 |
| API | http://localhost:8080 |

## Estrutura do projeto

```
industry-full-stack/
├── docker-compose.yml      # Orquestração dos containers
├── industry-api/          # Backend Spring Boot
│   ├── src/
│   ├── Dockerfile
│   └── ...
└── industry-client-web/   # Frontend React
    ├── src/
    ├── Dockerfile
    └── ...
```

## Executando sem Docker

### Backend (industry-api)

```bash
cd industry-api
./mvnw spring-boot:run
```
- Requer: Java 21+ e PostgreSQL configurado

### Frontend (industry-client-web)

```bash
cd industry-client-web
pnpm install
pnpm dev
```
- Requer: Node.js 22+

## Melhorias Futuras

- Autenticação e autorização via JWT
- Dashboard com métricas de produção
- Dark mode
- Relatórios e exportação de dados
