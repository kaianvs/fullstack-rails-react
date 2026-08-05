# Fullstack Rails + React — Backend API

API REST em Ruby on Rails 8 (modo API-only) para gerenciamento de **challenges** (desafios), com autenticação JWT via Devise. Pensada para ser consumida por um frontend React.

## Stack

| Camada        | Tecnologia                          |
|---------------|-------------------------------------|
| Framework     | Ruby on Rails 8.1 (API-only)        |
| Linguagem     | Ruby 4.0.1                          |
| Banco de dados| PostgreSQL                          |
| Autenticação  | Devise + devise-jwt                 |
| CORS          | rack-cors                           |
| Jobs / Cache  | Solid Queue, Solid Cache, Solid Cable |
| Deploy        | Docker + Kamal + Thruster           |

## Pré-requisitos

- Ruby **4.0.1** (veja `.ruby-version`)
- Bundler
- PostgreSQL 9.3+
- Node.js não é necessário para rodar apenas o backend

## Configuração

### 1. Instalar dependências

```bash
bundle install
```

### 2. Configurar o banco de dados

Certifique-se de que o PostgreSQL está rodando. As credenciais padrão usam o usuário do sistema operacional, sem senha.

Bancos utilizados:

| Ambiente    | Banco                  |
|-------------|------------------------|
| Development | `backend_development`  |
| Test        | `backend_test`         |
| Production  | `backend_production`   |

Crie e prepare o banco:

```bash
bin/rails db:prepare
```

Para popular dados iniciais (quando houver seeds):

```bash
bin/rails db:seed
```

### 3. Credenciais Rails

Em produção, é necessário o arquivo `config/master.key` ou a variável de ambiente `RAILS_MASTER_KEY` para descriptografar `config/credentials.yml.enc`.

### Setup automatizado

O script abaixo instala dependências, prepara o banco e inicia o servidor:

```bash
bin/setup
```

Use `bin/setup --reset` para recriar o banco do zero, ou `bin/setup --skip-server` para pular o servidor.

## Executando

### Desenvolvimento

```bash
bin/dev
# equivalente a: bin/rails server
```

A API ficará disponível em `http://localhost:3000` (porta padrão do Puma).

### Docker

Build da imagem de produção:

```bash
docker build -t backend .
```

Executar o container:

```bash
docker run -d -p 80:80 \
  -e RAILS_MASTER_KEY=<valor de config/master.key> \
  --name backend backend
```

O entrypoint executa `db:prepare` automaticamente ao iniciar o servidor.

### Deploy com Kamal

Configuração em `config/deploy.yml`. Consulte a [documentação do Kamal](https://kamal-deploy.org) para detalhes.

## API

Todas as respostas são JSON. O frontend React em `localhost:3000` está liberado via CORS.

### Autenticação

O login e o cadastro retornam um token JWT no header `Authorization`. O token expira em **30 minutos**.

| Método   | Rota               | Descrição              |
|----------|--------------------|------------------------|
| `POST`   | `/users`           | Cadastro de usuário    |
| `POST`   | `/users/sign_in`   | Login                  |
| `DELETE` | `/users/sign_out`  | Logout (revoga o JWT)  |

**Exemplo — cadastro:**

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"user": {"email": "user@example.com", "password": "password123", "password_confirmation": "password123"}}'
```

**Exemplo — login:**

```bash
curl -X POST http://localhost:3000/users/sign_in \
  -H "Content-Type: application/json" \
  -d '{"user": {"email": "user@example.com", "password": "password123"}}'
```

### Challenges

Recurso principal da API. Campos obrigatórios: `title`, `description`, `start_date`, `end_date`.

| Método            | Rota                      | Descrição           |
|-------------------|---------------------------|---------------------|
| `GET`             | `/api/v1/challenges`      | Listar todos        |
| `GET`             | `/api/v1/challenges/:id`  | Detalhar um         |
| `POST`            | `/api/v1/challenges`      | Criar               |
| `PATCH` / `PUT`   | `/api/v1/challenges/:id`  | Atualizar           |
| `DELETE`          | `/api/v1/challenges/:id`  | Remover             |

**Exemplo — criar challenge:**

```bash
curl -X POST http://localhost:3000/api/v1/challenges \
  -H "Content-Type: application/json" \
  -d '{
    "challenge": {
      "title": "Desafio 30 dias",
      "description": "Complete uma tarefa por dia durante 30 dias.",
      "start_date": "2026-02-01",
      "end_date": "2026-03-02"
    }
  }'
```

> **Nota:** os endpoints de challenges ainda não exigem autenticação JWT. Qualquer cliente pode acessá-los.

## Estrutura do projeto

```
app/
├── controllers/
│   ├── api/v1/challenges_controller.rb   # CRUD de challenges
│   └── users/                              # Login, cadastro e logout
├── models/
│   ├── challenge.rb
│   └── user.rb
config/
├── routes.rb
├── database.yml
└── initializers/
    ├── cors.rb
    └── devise.rb
db/
├── migrate/
└── schema.rb
```

## Variáveis de ambiente

| Variável                  | Descrição                                      |
|---------------------------|------------------------------------------------|
| `RAILS_MASTER_KEY`        | Chave para credentials (obrigatória em prod)   |
| `RAILS_ENV`               | Ambiente (`development`, `test`, `production`) |
| `DATABASE_URL`            | URL de conexão com o PostgreSQL                |
| `BACKEND_DATABASE_PASSWORD` | Senha do banco em produção                   |
| `RAILS_MAX_THREADS`       | Pool de conexões (padrão: 5)                   |

## Scripts úteis

```bash
bin/setup          # Setup completo do ambiente
bin/dev            # Inicia o servidor de desenvolvimento
bin/rails console  # Console interativo do Rails
bin/rubocop        # Lint de código
bin/brakeman       # Análise de segurança
bin/ci             # Pipeline de CI local
```

## Licença

Projeto privado — consulte os mantenedores para informações de licenciamento.
