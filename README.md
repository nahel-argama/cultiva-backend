# Cultiva Backend

API REST em Laravel do projeto Cultiva, executada em containers Docker com Nginx, PHP 8.5, PostgreSQL/PostGIS, Redis e Laravel Horizon.

## Índice

- [Requisitos](#requisitos)
- [Configuração](#configuração)
- [Como rodar](#como-rodar)
- [Dados de demonstração](#dados-de-demonstração)

## Requisitos

- Docker e Docker Compose

Todos os comandos de PHP, Composer e Artisan rodam dentro do container `php`, então não é necessário instalar PHP ou Composer na máquina local.

## Configuração

Crie o arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```

Os valores padrão de banco de dados (`DB_*`) e Redis (`REDIS_*`) já funcionam com o `compose.yml`. Principais variáveis para ajustar conforme a necessidade:

- `COMPOSE_PHP_UID` e `COMPOSE_PHP_GID`: ID de usuário e grupo do sistema no Linux para evitar conflito de permissão nos arquivos (padrão `1000`; confira com `id -u` e `id -g`).
- `PRODUCT_SOURCE_BASE_URL`: endereço da API do [product-source](https://github.com/nahel-argama/product-source#readme) (padrão `http://host.docker.internal:8001/api`). Opcional para subir o backend, mas necessário para buscar produtos e preços de referência da CONAB.
- `GEMINI_API_KEY` e `GEMINI_MODEL`: chave da API do Google Gemini. Opcional para subir localmente; usada apenas na validação de documentos no cadastro.
- `GOLOG_BASE_URL`, `GOLOG_EMAIL`, `GOLOG_PASSWORD`, `GOLOG_TENANT_ID` e `GOLOG_WEBHOOK_SECRET`: integração de entregas com a GoLog TMS. Opcional para rodar o básico da API; para configurar o fluxo de entregas, consulte [docs/GOLOG_SETUP.md](docs/GOLOG_SETUP.md).

A variável `APP_KEY` é preenchida automaticamente no passo de setup abaixo.

## Como rodar

### Primeira execução

Suba primeiro o banco, o Redis e o container PHP, instale as dependências, configure a aplicação e então suba todos os serviços:

```bash
docker compose up -d --build database redis php
docker compose exec php composer install
docker compose exec php php artisan key:generate
docker compose exec php php artisan storage:link --relative
docker compose exec php php artisan migrate
docker compose up -d
```

### Próximas execuções

```bash
docker compose up -d
```

O `compose.yml` sobe cinco serviços:

- `nginx`: expõe a API em `http://localhost` (rotas sob `/v1`).
- `php`: PHP-FPM 8.5 da aplicação.
- `database`: PostgreSQL 17 com PostGIS na porta `5432`.
- `redis`: cache e fila de jobs.
- `worker`: processa filas com Laravel Horizon.

Para parar os containers:

```bash
docker compose down
```

## Dados de demonstração

Com os containers `database` e `php` rodando e as migrations aplicadas, execute o seeder:

```bash
docker compose exec php php artisan db:seed
```

O seeder cria 25 produtores e 25 varejistas (com empresas, endereços, ofertas, compras e listas de desejos), além dos motoristas de demonstração da GoLog. Pode ser executado novamente: ele recria apenas os registros de demonstração e preserva os demais.

Para entrar com uma conta gerada, use `produtor1@gmail.com` ou `varejista1@gmail.com` (até `25`). A senha compartilhada é `teste@123`. Esses usuários são apenas para desenvolvimento; o seeder não roda em produção.
