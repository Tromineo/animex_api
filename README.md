# Animex API

API backend em Laravel para catalogar e gerenciar obras, incluindo animes, mangás e OVAs, além de oferecer autenticação e recursos de interação.

O Animex nasceu com a ideia de ser um espaço para descobrir e catalogar animes, mangás e OVAs, registrar o que você acompanha, avaliar e comentar títulos, montar listas e compartilhar recomendações.

A API representa esses títulos como obras em um catálogo unificado. Cada obra tem um tipo (`anime`, `manga` ou `ova`), armazenado pela relação com `work_types` através de `id_type`. Os endpoints existentes ainda usam o prefixo `/api/animes` por compatibilidade, mas operam sobre obras do catálogo, não apenas sobre animes.

## Visão geral

- Backend: PHP + Laravel
- Autenticação: Laravel Sanctum
- Banco: MySQL/SQLite (configurável via Laravel)
- Cache: Redis
- Documentação: Swagger/OpenAPI via l5-swagger
- Testes: PHPUnit
- Containerização: Docker e Docker Compose

## Funcionalidades principais

- Cadastro, listagem, edição e remoção de obras do catálogo (animes, mangás e OVAs)
- Sistema de categorias e associação entre obras e categorias
- Comentários e avaliações
- Autenticação de usuários com registro e login
- Recomendações e consultas por popularidade/recência
- Upload e processamento de imagens para obras do catálogo

## Requisitos

Antes de começar, certifique-se de ter instalado:

- PHP 8.4.1+
- Composer
- Node.js e npm (opcional para frontend/assets)
- Docker e Docker Compose (opcional, para ambiente em containers)
- Redis (opcional, mas recomendado para cache/sessões)

## Configuração local

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/animex-api.git
cd animex-api
```

### 2. Instale as dependências do PHP

```bash
composer install
```

### 3. Configure o ambiente

```bash
cp .env.example .env
```

Se você estiver usando a configuração padrão do Laravel, o arquivo `.env.example` já aponta para SQLite e a aplicação pode ser executada sem grandes ajustes. Caso queira usar MySQL/Redis, ajuste as variáveis de ambiente antes de subir a aplicação.

### 4. Gere a chave da aplicação

```bash
php artisan key:generate
```

### 5. Execute as migrations

```bash
php artisan migrate
```

### Dados de exemplo (opcional)

```bash
php artisan db:seed
```

O seeder principal pode ser executado novamente sem duplicar as obras e associações de exemplo. Ele cria categorias, status, obras de anime e mangá, usuários e interações de demonstração. O catálogo também reconhece o tipo OVA. Os usuários de exemplo não têm uma senha padrão; para testar autenticação, registre um usuário pela API.

### 6. Gere o link de storage para imagens

```bash
php artisan storage:link
```

### 7. Inicie o servidor local

```bash
php artisan serve
```

A API ficará disponível em:

```text
http://localhost:8000
```

Os endpoints da API ficam sob o prefixo `/api`.

## Autenticação

A API usa Laravel Sanctum. A autenticação é feita via token Bearer.

### Registro

```bash
curl -X POST http://localhost:8000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Usuário Teste",
    "email": "teste@email.com",
    "password": "senha123",
    "password_confirmation": "senha123"
  }'
```

### Login

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "teste@email.com",
    "password": "senha123"
  }'
```

### Listar obras autenticado

```bash
curl -X GET http://localhost:8000/api/animes \
  -H "Authorization: Bearer SEU_TOKEN"
```

## Endpoints principais

Alguns dos principais fluxos da API incluem:

- `POST /api/register` — cadastro de usuário
- `POST /api/login` — login do usuário
- `GET /api/animes` — listar obras do catálogo
- `GET /api/animes/recentes` — listar obras adicionadas recentemente
- `GET /api/animes/populares` — listar obras populares
- `POST /api/animes` — cadastrar uma obra (informe `id_type`)
- `PATCH /api/animes/{anime}` — atualizar uma obra
- `DELETE /api/animes/{anime}` — remover uma obra
- `GET /api/categorias` — listar categorias

Embora o prefixo das rotas seja `/api/animes`, o recurso é o catálogo unificado de obras. O campo `id_type` deve apontar para um tipo existente em `work_types`; nas respostas, o campo `type` informa `anime`, `manga` ou `ova`. Para conferir a lista completa e os middlewares aplicados, consulte `routes/api.php`.

## Docker

Também é possível rodar o projeto em containers.

### 1. Configure o ambiente Docker

```bash
cp .env.docker .env
```

### 2. Suba os containers

```bash
docker compose up -d --build
```

Se o ambiente local tiver o comando antigo `docker-compose`, ele também funciona:

```bash
docker-compose up -d --build
```

### 3. Rode as migrations dentro do container

```bash
docker compose exec app php artisan migrate
```

### 4. Acesse a aplicação

```text
http://localhost:8000
```

Para mais detalhes sobre uso do Docker, consulte [README.Docker.md](README.Docker.md).

## Upload de imagens

A API também suporta upload e processamento automático de imagens para obras do catálogo, incluindo validação, redimensionamento e armazenamento seguro.

Mais detalhes em [README.Images.md](README.Images.md).

## Estrutura do projeto

```text
.
├── app/                 # Lógica da aplicação
├── bootstrap/           # Bootstrapping do Laravel
├── config/              # Configurações da aplicação
├── database/            # Migrations, seeders e factories
├── docs/                # Documentação e materiais auxiliares
├── public/              # Ponto de entrada público
├── resources/           # Views, CSS, JS e assets
├── routes/              # Definição das rotas da API
├── storage/             # Arquivos gerados e uploads
├── tests/               # Testes automatizados
├── .env.example         # Exemplo de variáveis de ambiente
├── composer.json        # Dependências do PHP
├── docker-compose.yml   # Configuração do Docker
├── README.md            # Documentação principal
├── README.Docker.md     # Documentação específica de Docker
├── README.Images.md     # Documentação de upload de imagens
└── artisan              # Console do Laravel
```

## Testes

Para executar os testes do projeto:

```bash
php artisan test
```

## Documentação complementar

- [README.Docker.md](README.Docker.md)
- [README.Images.md](README.Images.md)
- [docs/Ficha técnica - Animex.md](docs/Ficha%20t%C3%A9cnica%20-%20Animex.md)

## Licença

Este projeto está sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais informações.

## Observações finais

Este README foi pensado para servir como guia principal de onboarding do projeto: instalação, execução, autenticação e referências rápidas para uso em desenvolvimento e containers. Se você estiver contribuindo ou validando o backend, vale manter também o arquivo de Docker e o guia de imagens sempre alinhados com as mudanças do código.
