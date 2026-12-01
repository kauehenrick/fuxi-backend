# FuXi Backend

API Laravel 13 do FuXi. Fornece autenticação por token Bearer e o gerenciamento de livros, autores, gêneros e painel.

## Executar localmente com Docker

Pré-requisitos: Docker e Docker Compose.

```bash
cp .env.example .env
LOCAL_UID=$(id -u) LOCAL_GID=$(id -g) docker compose up --build -d
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
```

A API fica em `http://localhost:8000/api`; o health check é `http://localhost:8000/up`. O usuário inicial é `admin@fuxi.com` com senha `fuxi123@`.

## Documentação

- [Arquitetura e contrato HTTP](docs/API.md)
- [Execução local detalhada](docs/EXECUCAO-LOCAL.md)
- [Frontend (React)](https://github.com/kauehenrick/fuxi-manage): interface para gerenciamento do acervo.

## Comandos

```bash
docker compose exec app php artisan test
docker compose exec app php artisan pint --test
docker compose logs -f
```
