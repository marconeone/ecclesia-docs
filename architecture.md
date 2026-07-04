# Arquitetura — Visão de Alto Nível

> Documento de apresentação. Detalhes de implementação são internos.

EcclesiaConnect é construído sobre uma arquitetura **full-stack monolítica** baseada em Next.js 16, com workers assíncronos separados para processos de longa duração. Esta abordagem simplifica a operação mantendo alta escalabilidade.

## Diagrama conceitual

```
┌─────────────────────────────────────────────────────┐
│                  Navegador / PWA                     │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│            Camada de Borda (Proxy)                  │
│   • Resolução de tenant (subdomínio / CNAME)        │
│   • Autenticação                                     │
│   • Bloqueio de billing inadimplente                │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│           Camada de Aplicação (Next.js)             │
│                                                      │
│   ┌─────────────┐  ┌──────────────┐  ┌────────────┐ │
│   │  Server     │  │   Server     │  │   Route    │ │
│   │ Components  │  │  Actions     │  │  Handlers  │ │
│   │  (RSC)      │  │ (mutations)  │  │ (webhooks) │ │
│   └──────┬──────┘  └──────┬───────┘  └─────┬──────┘ │
│          │                │                │        │
└──────────┼────────────────┼────────────────┼────────┘
           │                │                │
           ▼                ▼                ▼
┌──────────────────┐ ┌─────────────┐ ┌─────────────────┐
│   PostgreSQL     │ │   BullMQ    │ │    WebSocket    │
│   (com tenant    │ │   + Redis   │ │   (projeção)   │
│    isolation)    │ │  (filas)    │ │                 │
└──────────────────┘ └─────────────┘ └─────────────────┘
```

## Componentes principais

### Frontend
- **React Server Components** por padrão — renderização no servidor, sem JS desnecessário no cliente.
- **Client Components** pontuais para interatividade real (formulários, players, animações).
- **PWA** dedicada para o portal do músico, com manifesto próprio e Service Worker customizado.

### Backend
- **Server Actions** para todas as mutações (criar, atualizar, excluir), com validação por schema e proteção por role.
- **Route Handlers** restritos a webhooks externos, APIs públicas, upload de arquivos e checagens de saúde.
- **Workers BullMQ** para processos assíncronos: envio de e-mail, webhooks de pagamento, rollup de analytics, retenção LGPD.

### Banco de dados
- **PostgreSQL 15+** com isolamento de tenant por linha.
- Toda tabela que contém dados de igreja tem um identificador de tenant. Uma extensão no cliente do ORM garante que esse identificador seja injetado automaticamente em todas as queries, baseado no contexto da sessão.

### Filas e cache
- **Redis** como message broker e cache.
- **BullMQ** para filas com retry automático, idempotência e painel de monitoramento.
- Cache de queries repetitivas com invalidação após mutações.

### Real-time
- **WebSocket** (driver nativo) para sincronização em tempo real do conteúdo projetado no culto com a banda e a mídia.

### Autenticação e autorização
- **NextAuth 5** (estratégia JWT) com cookies `__Secure-` em produção.
- **MFA TOTP** obrigatório para roles sensíveis (administradores, pastores).
- Três camadas de autorização: role local na igreja, grupos com permissões granulares, e validação em runtime.

### Armazenamento
- **Local** com adapter pronto para S3/R2 em produção.
- Validação por magic bytes para todos os uploads.
- Limites de tamanho por tipo de arquivo.

### Inteligência artificial
- Múltiplos provedores configuráveis por igreja (OpenAI, Gemini, Claude, OpenRouter).
- Chaves criptografadas at rest.
- Toda chamada é auditada com provedor, modelo, hash do prompt e tempo de execução.

## Multi-tenancy

A plataforma é **multi-tenant**: múltiplas igrejas coexistem no mesmo banco de dados com isolamento total. Cada igreja tem sua própria configuração, seus membros, seu financeiro, seu site.

- **Isolamento por linha** (row-level) — cada registro de dados pertence a uma igreja específica.
- **Slug único** — cada igreja tem um identificador URL-friendly usado em `/site/{slug}`.
- **Domínio próprio (CNAME)** — igrejas podem configurar `igreja.com.br` apontando para a plataforma.
- **Suspensão por billing** — igrejas inadimplentes têm mutações e uploads bloqueados até a regularização.

## Segurança

A segurança é implementada em múltiplas camadas:

- **Autenticação** robusta com bcrypt e MFA TOTP.
- **Autorização** em três camadas (role + group + permission).
- **CSRF** automático via NextAuth.
- **Headers HTTP** de segurança (CSP, X-Frame-Options, HSTS, Permissions-Policy).
- **Validação** de entrada com schemas tipados.
- **Rate limit** em endpoints sensíveis.
- **Sanitização** de conteúdo HTML gerado por usuários.
- **Auditoria** de acesso a dados pessoais (LGPD Art. 37).
- **Criptografia** AES-256 para segredos sensíveis.
- **Webhooks** com validação de assinatura por HMAC.

## Resiliência

- **Filas com retry** e backoff exponencial.
- **Dead-letter queue** para jobs que falham definitivamente.
- **Cache** em queries repetitivas com invalidação após mutações.
- **Migrations** versionadas e testáveis.
- **Health checks** em `/api/health` e `/api/ready`.

## Performance

- **Server-first** com React Server Components.
- **Bundle otimizado** com tree-shaking de imports.
- **Imagens** em formatos modernos (AVIF, WebP) com cache imutável.
- **Service Worker** para cache offline no PWA do músico.
- **Índices** compostos em queries frequentes.
- **Cache de header** em CDN para assets estáticos.

## Escalabilidade

A arquitetura atual escala verticalmente (aumentar recursos da máquina). Para escala horizontal, o roadmap inclui:

- Read replicas no PostgreSQL
- Connection pooling com PgBouncer
- Cache distribuído com Redis
- Filas com múltiplos workers

## Observabilidade

- **Logs estruturados** com correlação por request.
- **Métricas** de saúde do sistema.
- **Painel de jobs** (Bull Board) para monitorar filas.
- **Auditoria** de operações sensíveis.

## Roadmap

Funcionalidades planejadas para os próximos trimestres:

- **Curto prazo**: Marketplace de cursos EAD, anti-fraude em avaliações, MFA por SMS, app nativo.
- **Médio prazo**: Open Finance BR (conciliação bancária), Stripe Connect (USD/EUR/GBP), SSO.
- **Longo prazo**: Editor de cifras colaborativo, MIDI sync com mesa de som, reconhecimento de acordes por IA.

Para detalhes, consulte o time.
