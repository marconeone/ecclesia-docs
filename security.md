# Segurança e Compliance

Visão geral das práticas de segurança implementadas no EcclesiaConnect. Detalhes técnicos são confidenciais.

## Segurança da aplicação

### Autenticação
- Senhas com hash bcrypt (12 rounds) e requisitos mínimos de complexidade.
- **MFA TOTP** (autenticação de dois fatores baseada em tempo) para usuários com permissões sensíveis (administradores, pastores, líderes de igreja).
- Sessões com tokens JWT assinados e cookies com flags `HttpOnly`, `Secure` e `SameSite=Lax`.
- Invalidação automática de sessões em caso de troca de senha.
- Verificação periódica do status da conta durante o uso da sessão.

### Autorização
Três camadas de controle de acesso:
1. **Role** — papel do usuário na igreja (dono, administrador, pastor, tesoureiro, secretário, líder, membro).
2. **Grupos** — agrupamentos lógicos com permissões granulares (ex.: "ler módulo financeiro", "criar membro").
3. **Permissões** — validadas em runtime a cada operação.

### Proteção contra ataques
- **CSRF** — tokens automáticos em todas as mutações.
- **XSS** — sanitização de conteúdo HTML gerado por usuários e Content Security Policy restritiva.
- **SQL Injection** — uso exclusivo de queries parametrizadas.
- **Clickjacking** — header `X-Frame-Options: SAMEORIGIN`.
- **Path Traversal** — validação de caminhos em uploads.
- **SSRF** — validação de URLs externas em webhooks (anti-DNS-rebinding).
- **Rate Limit** — em endpoints sensíveis (login, recuperação de senha, exports).

### Validação
- Toda entrada de dados é validada por **schemas tipados** (Zod).
- Erros de validação são retornados de forma user-friendly, sem expor detalhes internos.
- Sanitização de HTML em campos ricos.

### Headers HTTP
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(self)`
- `Strict-Transport-Security` (em produção)
- `Content-Security-Policy` com whitelist de origens

### Uploads
- Validação por **magic bytes** (assinatura real do arquivo) para todos os formatos.
- Limites de tamanho por tipo (5MB para imagens, 10MB para áudio, 15MB para PDF).
- Caminhos validados para prevenir path traversal.
- Quarentena antes de disponibilizar (planejado).

## Criptografia

- **Em trânsito**: HTTPS obrigatório em produção (HSTS).
- **Em repouso**: AES-256-GCM para segredos sensíveis (chaves de API, credenciais SMTP, secrets TOTP).
- **Senhas**: bcrypt (one-way hash, 12 rounds).
- Tokens de reset de senha com TTL de 1 hora.

## Webhooks

Todos os webhooks de pagamento são validados por **assinatura HMAC**:
- Asaas, Inter, MercadoPago, PagSeguro, Stripe.
- Idempotência via ID único do job (baseado em `provider-paymentId-event`).
- Logs estruturados para auditoria.

## Auditoria

- **Acesso a dados pessoais** — todo acesso a informações de membros, registros pastorais e financeiros é logado com identificação do usuário, IP, e base legal (LGPD Art. 37).
- **Operações críticas** — exclusões, mudanças de role, suspensões, billing são registradas.
- **Logs imutáveis** — não podem ser editados após gravação.
- **Retenção de 5 anos** — para logs de PII, conforme LGPD.

## Compliance

### LGPD (Lei Geral de Proteção de Dados — Brasil)

Implementação completa desde a concepção do produto:

- **Base legal** para cada tratamento (consentimento, contrato, obrigação legal, interesse legítimo).
- **Consentimento versionado** — cada aceite registra a versão do termo.
- **Direito ao esquecimento** (Art. 16) — anonimização irreversível mediante solicitação.
- **Direito de acesso** (Art. 18) — exportação completa dos dados pessoais em JSON e CSV.
- **Direito de portabilidade** (Art. 18) — formato estruturado e legível por máquina.
- **Auditoria de operações** (Art. 37) — log imutável de todo acesso.
- **Segurança** (Art. 46) — criptografia, controle de acesso, mitigação de riscos.
- **Encarregado (DPO)** — designável por igreja.

### GDPR (General Data Protection Regulation — União Europeia)

Planejado para 2027 como parte da expansão internacional.

### SOC 2

Preparação iniciada, com auditoria prevista para 2027.

## Multi-tenancy

- Isolamento total de dados entre igrejas (row-level security no banco).
- Headers de spoofing bloqueados na camada de proxy.
- Validação dupla (injeção automática + checagem pós-leitura).
- Logs de tentativas cross-tenant bloqueadas.
- `prismaWithoutTenant` restrito a scripts de provisionamento e painel super-admin.

## Resposta a incidentes

- Logs centralizados com retenção configurável.
- Painel administrativo com métricas de saúde em tempo real.
- Alertas automáticos para erros recorrentes (planejado).
- Processo de rotação de credenciais documentado internamente.

## Boas práticas para contribuidores

- Nunca commitar credenciais ou chaves de API.
- Toda Server Action deve começar com verificação de role/permission.
- Toda nova tabela com dados de igreja deve incluir identificador de tenant.
- Toda nova integração deve validar assinatura de webhook.
- Mudanças em fluxos de auth devem passar por revisão de segurança.

---

> Detalhes de implementação e configurações específicas são confidenciais e mantidos na documentação interna do time.
