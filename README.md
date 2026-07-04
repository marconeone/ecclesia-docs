# EcclesiaConnect

> Plataforma SaaS multi-tenant para gestão integral de igrejas.

[![Next.js](https://img.shields.io/badge/Next.js-16-black)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-149eca)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)](https://www.typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791)](https://www.postgresql.org)
[![License](https://img.shields.io/badge/license-Proprietary-red)](#license)

EcclesiaConnect é uma plataforma completa para igrejas que reúne em um único produto: gestão de membros e famílias, louvor com projeção em tempo real, EAD com certificados, pastoral, financeiro, células, kids, sorteios solidários, e site público com domínio próprio.

## Recursos em destaque

- **Multi-tenant real** — múltiplas igrejas em uma única plataforma, com isolamento total de dados.
- **Louvor com motor harmônico** — transposição de cifras com detecção automática de bemol/sustenido e preservação do alinhamento.
- **Projeção em tempo real** — sincronização via WebSocket entre o líder e TVs/celulares da banda e mídia.
- **PWA do músico** — funciona offline no culto, instalável em iOS e Android.
- **EAD com certificados validados publicamente** — cursos, turmas, frequência, avaliações e certificados com URL pública de validação.
- **Sorteios solidários** — 5 gateways de pagamento integrados (Asaas, Inter, MercadoPago, PagSeguro, Stripe em breve).
- **LGPD by design** — consentimento versionado, direito ao esquecimento, portabilidade e auditoria de acesso a dados pessoais.
- **IA por igreja** — provedores configuráveis (OpenAI, Gemini, Claude, OpenRouter) para o assistente de pregação e geração de conteúdo.
- **Domínio próprio** — cada igreja pode usar seu próprio domínio via CNAME.
- **Filas assíncronas** — envio de e-mail, webhooks de pagamento, rollup analytics e retenção LGPD processados fora do request.

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Framework | Next.js 16 (App Router + Server Components) |
| UI | React 19 + TypeScript 5 + Tailwind CSS 4 |
| Banco de dados | PostgreSQL 15+ com Prisma 7 |
| Cache e filas | Redis + BullMQ 5 |
| Autenticação | NextAuth 5 com MFA TOTP |
| Real-time | WebSocket (driver nativo) |
| Pagamentos | Asaas, Inter, MercadoPago, PagSeguro |
| E-mail | SMTP/IMAP por igreja |
| IA | OpenAI, Gemini, Claude, OpenRouter |
| PDF | pdfmake, jspdf, html2pdf |
| Storage | Local com adapter pronto para S3/R2 |

## Módulos

### Secretaria
Membros, famílias, recadastro via link público, formulários dinâmicos, central de integração, pedidos de oração, agenda, leitor de presença por QR.

### Louvor
Catálogo de músicas com cifras e recursos, repertórios, ensaios com confirmação, escalas inteligentes com algoritmo de sugestão, equipamentos com manutenção, projeção ao vivo, PWA do músico.

### EAD (Ensino Bíblico)
Categorias, cursos com pré-requisitos, turmas, matrículas públicas e internas, frequência por aula, avaliações objetivas e dissertativas, certificados com URL pública de validação, monetização com cupons e planos de assinatura.

### Cuidado Pastoral
Acompanhamento com kanban de visitas, alertas por ausência, dashboard pastoral, notas confidenciais, gestão de visitantes, controle de inativos, aniversariantes, biblioteca de livros.

### Financeiro
Plano de contas com categorias, centros de custo, projetos com metas, lançamentos com múltiplos métodos de pagamento (PIX, cartão, transferência, etc.), contas a pagar e a receber com recorrência (semanal, mensal, anual), orçamento mensal, dashboards gerenciais com heatmap.

### Células
Small groups com líder, anfitrião, supervisor, reuniões com presença e oferta, pipeline de visitantes em 5 estágios, health scorecard heurístico.

### Kids
Ministério infantil com ficha médica completa, salas por faixa etária, check-in/check-out com identificação, registro de ocorrências.

### Sorteios Solidários
Campanhas com reserva de números, múltiplos gateways de pagamento, sorteio ao vivo com hash de integridade SHA-256, página de transparência pública.

### Analytics e Inteligência
Tracking de sessões e page views, atribuição de canal, geolocalização por IP, rollups diários, motor de insights com IA (tendências, alertas, recomendações, previsões).

### Site Público
Construtor de site por blocos, navbar customizada, página "Sobre" rica, domínio próprio via CNAME, devocionais com IA, newsletter, reações e comentários moderados.

### Documentos
Templates de certificado com assinaturas e brasão, numeração oficial, validação pública via token, atos eclesiásticos (batismo, casamento, apresentação).

### LGPD
Consentimento versionado, exportação de dados pessoais em JSON/CSV, anonimização irreversível, retenção configurável, auditoria imutável de acessos, DPO designado.

## Idiomas

A interface está disponível em:
- 🇧🇷 Português (Brasil) — padrão
- 🇺🇸 English
- 🇪🇸 Español

## Planos

| Plano | Recursos |
|-------|---------|
| **TRIAL** | 14 dias, 50 membros, todos os módulos core |
| **BASIC** | Até 200 membros |
| **PREMIUM** | Até 2.000 membros, EAD, Sorteios |
| **ENTERPRISE** | Membros ilimitados, CNAME, white-label, SSO |

## Quick Start

```bash
# 1. Pré-requisitos
#    - Node.js 20+
#    - PostgreSQL 15+ (ou Docker)
#    - Redis 7+ (ou Docker)

# 2. Clone e instale
git clone <repo>
cd igreja_saas
npm install

# 3. Configure o ambiente
cp .env.example .env
# Edite .env com DATABASE_URL, AUTH_SECRET, etc.

# 4. Suba o banco
docker compose up -d postgres redis
npx prisma migrate dev

# 5. Crie o primeiro admin
npm run create-super-admin

# 6. Inicie a aplicação
npm run dev

# 7. Em outro terminal, inicie o worker
npm run ws
```

Acesse `http://localhost:3000` e siga o fluxo de provisionamento da primeira igreja.

## Arquitetura

Visão geral de alto nível:

- **Frontend**: React Server Components, com Client Components pontuais para interatividade.
- **Backend**: Server Actions para mutações, Route Handlers para webhooks e APIs externas.
- **Banco**: PostgreSQL com isolamento de tenant por linha, gerenciado por uma extensão do Prisma que injeta o identificador de igreja em todas as queries.
- **Filas**: BullMQ para processos assíncronos (e-mail, webhooks de pagamento, analytics, retenção LGPD).
- **Real-time**: WebSocket para a projeção do culto e para o portal do músico.
- **Storage**: Local com adapter preparado para S3/R2.
- **Autenticação**: NextAuth 5 com estratégia JWT, MFA TOTP para roles sensíveis.
- **Autorização**: Três camadas — role local na igreja, grupos com permissões granulares, e validação em runtime.

Para detalhes de implementação, consulte a documentação interna do time.

## Compliance

- **LGPD (Brasil)** — implementado desde a concepção, com consentimento versionado, direito ao esquecimento, portabilidade, auditoria de PII, criptografia at rest para segredos sensíveis.
- **GDPR (UE)** — em planejamento para 2027.
- **SOC 2** — preparação para 2027.

## Licença

Proprietário. Todos os direitos reservados.

Este repositório público contém apenas material de apresentação e configuração básica. O código-fonte e a documentação técnica detalhada são mantidos em repositório privado.

## Contato

- **Site**: [ecclesiaconnect.com.br](https://ecclesiaconnect.com.br)
- **E-mail**: contato@ecclesiaconnect.com.br
- **Documentação interna**: restrita a colaboradores autorizados
