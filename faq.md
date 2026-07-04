# Perguntas Frequentes

## O que é o EcclesiaConnect?

Uma plataforma SaaS multi-tenant para gestão integral de igrejas. Reúne em um único produto: gestão de membros, louvor com projeção em tempo real, EAD com certificados, pastoral, financeiro, células, kids, sorteios solidários, e site público com domínio próprio.

## Para quem é?

- Igrejas de pequeno e médio porte que querem centralizar sua gestão em uma plataforma única.
- Pastores, secretários, tesoureiros, líderes de louvor, professores, músicos e voluntários.
- Igrejas com operação multi-tenant (sede + filiais, denominações, redes de igrejas).

## Como funciona o modelo de cobrança?

Plano **TRIAL** gratuito por 14 dias (até 50 membros). Planos pagos: **BASIC** (até 200 membros), **PREMIUM** (até 2.000 membros, com EAD e Sorteios), **ENTERPRISE** (membros ilimitados, CNAME, white-label, SSO). Valores sob consulta.

## Quais são os requisitos técnicos?

Para a igreja cliente, apenas um navegador moderno. Para a operação interna do produto, infraestrutura cloud (PostgreSQL, Redis, balanceador, CDN) com alta disponibilidade.

## Posso usar meu próprio domínio?

Sim. Cada igreja pode configurar um domínio próprio via CNAME (ex.: `igreja.com.br` apontando para a plataforma). Disponível no plano ENTERPRISE.

## Como funciona o isolamento de dados entre igrejas?

A plataforma é multi-tenant real, com isolamento por linha no banco de dados. Cada igreja acessa apenas seus próprios dados. Logs de auditoria registram todo acesso, com identificação do usuário, IP e base legal.

## O sistema respeita a LGPD?

Sim. Implementação completa desde a concepção: consentimento versionado, direito ao esquecimento (anonimização irreversível), portabilidade de dados, auditoria de acesso a dados pessoais, criptografia at rest para segredos sensíveis, e DPO designável por igreja.

## Quais idiomas são suportados?

Português (Brasil) como padrão, com tradução completa para Inglês e Espanhol. O conteúdo público do site de cada igreja pode ser editado em qualquer idioma.

## Posso cancelar a qualquer momento?

Sim. Não há fidelidade. O cancelamento pode ser feito a qualquer momento e os dados são exportáveis em formato estruturado.

## Os dados ficam em qual país?

Por padrão, no Brasil, em conformidade com a LGPD. Para clientes internacionais, deployment regional é avaliado caso a caso.

## Como é feito o backup?

Backups diários automatizados com retenção configurável. Testes de restore periódicos. Plano de disaster recovery documentado internamente.

## Posso integrar com meu sistema contábil?

Integrações nativas com gateways de pagamento brasileiros e internacionais. Para sistemas contábeis específicos, a integração pode ser feita via API (em roadmap).

## Tem app mobile?

O **portal do músico** é uma PWA (Progressive Web App) instalável em iOS e Android, com funcionamento offline otimizado para uso durante o culto. Um app nativo está no roadmap.

## Como funciona o módulo de Louvor?

Inclui catálogo de músicas com cifras, transposição harmônica automática, escalas inteligentes, projeção ao vivo sincronizada via WebSocket com a banda, e portal do músico em PWA. É o módulo mais maduro do produto.

## Posso experimentar antes de assinar?

Sim. Plano TRIAL de 14 dias com até 50 membros. Sem cartão de crédito. Após o trial, a igreja pode assinar um plano pago ou exportar seus dados.

## Suporte em qual idioma?

Suporte em Português (Brasil) por padrão. Suporte em Inglês e Espanhol para clientes internacionais.

## Tem garantia de disponibilidade (SLA)?

SLA de 99.9% no plano ENTERPRISE. Para outros planos, garantir disponibilidade depende do plano escolhido.

---

Para dúvidas comerciais, acesse [ecclesiaconnect.com.br](https://ecclesiaconnect.com.br) ou envie e-mail para contato@ecclesiaconnect.com.br.
