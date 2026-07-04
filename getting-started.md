# Quick Start

Este guia cobre o setup local para **desenvolvimento e avaliação** do EcclesiaConnect. A versão pública não inclui o setup de produção (que envolve DNS, certificados, SMTP, etc.).

## Pré-requisitos

- **Node.js 20+** — Recomendamos usar [nvm](https://github.com/nvm-sh/nvm) para gerenciar versões.
- **PostgreSQL 15+** — Pode ser local ou via Docker.
- **Redis 7+** — Pode ser local ou via Docker.
- **Git**

## Instalação

### 1. Clone o repositório

```bash
git clone <repo-url>
cd igreja_saas
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Suba Postgres e Redis (opcional, via Docker)

```bash
docker compose up -d postgres redis
```

Se preferir instalar localmente, ajuste as URLs em `.env`.

### 4. Configure o ambiente

```bash
cp .env.example .env
```

Edite `.env` com as variáveis essenciais:

```bash
# Banco de dados
DATABASE_URL=postgresql://user:password@localhost:5432/ecclesia

# Redis
REDIS_URL=redis://localhost:6379

# Autenticação
AUTH_SECRET=<openssl rand -base64 32>

# URLs
NEXTAUTH_URL=http://localhost:3000

# Super admin (opcional, em produção)
SUPER_ADMIN_EMAILS=seu@email.com
```

### 5. Migre o banco de dados

```bash
npx prisma migrate dev
```

### 6. Crie o primeiro administrador

```bash
npm run create-super-admin
```

Siga as instruções interativas para definir nome, e-mail e senha.

### 7. Inicie a aplicação

```bash
npm run dev
```

Em **outro terminal**, inicie o worker de filas e o servidor WebSocket:

```bash
npm run ws
```

Acesse `http://localhost:3000`.

## Próximos passos

1. **Provisione a primeira igreja** acessando `/criar-igreja` no navegador.
2. **Configure SMTP** em Configurações > Comunicação para envio de e-mails.
3. **Customize o site público** em Configurações > Website Builder.
4. **Importe membros** via CSV em Membros > Importar.
5. **Configure um domínio próprio** (produção) seguindo a documentação interna.

## Scripts úteis

| Script | Descrição |
|--------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm run start` | Inicia o servidor em modo produção |
| `npm run ws` | Inicia o worker BullMQ + WebSocket |
| `npm run lint` | Roda ESLint |
| `npx prisma studio` | Abre o Prisma Studio (http://localhost:5555) |
| `npm run create-super-admin` | Cria o primeiro administrador |
| `npm run test:tenant` | Roda testes de isolamento multi-tenant |
| `npm run test:services` | Roda testes de services |

## Solução de problemas

### Erro de conexão com Postgres

Verifique se o serviço está rodando:

```bash
docker ps
# ou
sudo systemctl status postgresql
```

### Erro de conexão com Redis

```bash
docker ps
# ou
sudo systemctl status redis
```

### Erro "PrismaSecurityError"

Este erro indica que uma query tentou acessar um modelo tenant-aware sem o contexto de igreja correto. Verifique se o `proxy.ts` está configurado corretamente e se a sessão tem `activeChurchId`.

### Build falha

Limpe o cache:

```bash
rm -rf .next
npm run build
```

## Estrutura mínima de pastas

```
.
├── src/
│   ├── app/         # Rotas Next.js
│   ├── components/  # Componentes globais
│   ├── lib/         # Bibliotecas compartilhadas
│   └── modules/     # Módulos de domínio
├── prisma/          # Schema e migrações
├── public/          # Assets estáticos
├── docs/            # Documentação
└── package.json
```

## Próximo passo

Para entender a **arquitetura de alto nível**, leia [architecture.md](./architecture.md).
