# Módulos do EcclesiaConnect

Catálogo de alto nível. Detalhes de implementação e fluxos internos são confidenciais.

---

## Secretaria

Ferramentas para a gestão administrativa da igreja.

- **Membros** — cadastro completo com foto, contato, estado civil, dados familiares, status (ativo, inativo, transferido, falecido), jornada espiritual.
- **Famílias** — agrupamento de membros em famílias com papéis (chefe, cônjuge, filho).
- **Recadastro** — link público para atualização de dados pelos próprios membros.
- **Formulários dinâmicos** — criação de formulários customizados com submissões públicas.
- **Pedidos de oração** — registro, atribuição a intercessores, timeline de atualizações.
- **Agenda** — eventos da igreja com tipos (culto, reunião, visita).
- **Leitor de presença** — scanner de QR para check-in rápido.

---

## Louvor

Módulo principal do produto. Cobre toda a operação do ministério de música.

- **Catálogo de músicas** — letra, cifra, recursos de áudio e vídeo, BPM, categoria, autor.
- **Transposição harmônica** — motor que transpõe cifras automaticamente respeitando o alinhamento de colunas e a notação (sustenido/bemol) do tom de destino.
- **Repertórios e setlists** — montagem de listas de músicas para cada culto, com estimativa de duração.
- **Ensaios** — agendamento com confirmação de presença dos músicos.
- **Escalas inteligentes** — algoritmo que sugere voluntários com base em disponibilidade, ausências e frequência de atuação.
- **Equipamentos** — cadastro de instrumentos, microfones, mesa de som, com histórico de manutenção.
- **Músicos** — perfil ministerial com instrumento principal, secundários, tipo de voz, nível técnico, instrumento transpositor.
- **Projeção ao vivo** — exibição de letras, cifras, versículos e avisos em tempo real.
- **Portal do músico (PWA)** — aplicativo instalável que funciona offline, com biblioteca pessoal, anotações, marcação de estudadas e modo culto.

---

## EAD (Ensino Bíblico)

Plataforma de cursos integrada à igreja.

- **Categorias e cursos** — com pré-requisitos entre cursos.
- **Turmas** — com capacidade, datas, professor.
- **Aulas** — conteúdo em texto e vídeo, com controle de chamada.
- **Frequência** — registro por aula, com cálculo de percentual.
- **Avaliações** — questões objetivas (múltipla escolha, verdadeiro/falso) e dissertativas.
- **Notas** — cálculo de média com regras de recuperação configuráveis.
- **Certificados** — geração automática ao concluir, com URL pública de validação.
- **Portal do aluno** — acesso dos alunos aos cursos matriculados.
- **Monetização** — cursos gratuitos, exclusivos para membros, pagos, ou por assinatura.

---

## Cuidado Pastoral

Acompanhamento dos membros pela equipe pastoral.

- **Kanban de visitas** — registro e acompanhamento de visitas, aconselhamentos, contatos.
- **Alertas pastorais** — notificações para membros com ausência prolongada ou em situação de risco.
- **Dashboard pastoral** — KPIs de acompanhamento, conversão, retenção.
- **Notas confidenciais** — anotações privadas do pastor sobre cada membro.
- **Pipeline de visitantes** — funil de 5 estágios do primeiro contato até a integração.
- **Aniversariantes** — listagem semanal de membros aniversariando.
- **Inativos** — identificação de membros com mais de 90 dias sem presença.
- **Biblioteca** — cadastro de livros com controle de empréstimos.

---

## Financeiro

Tesouraria completa para a igreja.

- **Plano de contas** — categorias de receita e despesa, com personalização.
- **Centros de custo** — alocação de gastos por área (louvor, kids, pastoral, etc.).
- **Projetos** — campanhas com meta financeira (ex.: construção, missão).
- **Lançamentos** — registro de receitas e despesas com data, conta, categoria, valor, membro (quando aplicável), método de pagamento.
- **Contas a pagar e a receber** — com recorrência (semanal, mensal, bimestral, trimestral, semestral, anual) e controle de liquidação.
- **Orçamento mensal** — planejamento vs realizado por categoria e centro de custo.
- **Dashboards gerenciais** — visão executiva com gráficos, heatmap, fluxo de caixa.
- **Relatórios em PDF** — exportação de demonstrativos.

---

## Células

Gestão de pequenos grupos.

- **Cadastro de células** — com líder, anfitrião, supervisor, dia da semana, horário, endereço.
- **Membros da célula** — com papéis (líder, trainee, anfitrião, participante).
- **Reuniões** — registro de data, visitantes, oferta, notas.
- **Presença** — controle por membro e por reunião.
- **Pipeline de visitantes** — 5 estágios de acompanhamento até integração.
- **Health scorecard** — pontuação heurística da saúde da célula.

---

## Kids (Ministério Infantil)

Cuidado das crianças durante os cultos.

- **Ficha da criança** — dados médicos (alergias, medicamentos, restrições alimentares, necessidades especiais), guardiões autorizados, contato de emergência.
- **Salas por faixa etária** — cadastro de turmas com capacidade, líder, auxiliares.
- **Check-in / Check-out** — registro de quem entregou e quem retirou cada criança.
- **Ocorrências** — registro de machucados, indisposições ou incidentes.

---

## Sorteios Solidários

Campanhas de arrecadação via sorteio.

- **Criação de campanha** — título, descrição, regulamento, número de bilhetes, preço unitário.
- **Reserva e pagamento** — reserva de números por tempo limitado, pagamento via PIX, cartão ou boleto.
- **5 gateways de pagamento** — Asaas, Inter, MercadoPago, PagSeguro, Stripe (em breve).
- **Sorteio ao vivo** — transmissão em tempo real com hash de integridade SHA-256.
- **Página de transparência** — auditoria pública de todas as operações.
- **Confirmação automática** — webhook por gateway com idempotência.

---

## Analytics e Inteligência

Métricas operacionais e insights com IA.

- **Tracking de sessões** — page views, tempo na página, atribuição de canal.
- **Geolocalização** — país, estado, cidade por IP.
- **Rollups diários** — consolidação de métricas por dia.
- **Ecclesia Insights** — motor de IA que gera alertas, tendências, recomendações, previsões e relatórios a partir de dados consolidados.
- **Multi-provider** — OpenAI, Gemini, Claude, OpenRouter, configurável por igreja.

---

## Site Público

Site institucional da igreja, acessível por slug ou domínio próprio.

- **Construtor por blocos** — hero, lista de features, mural, CTA, grid de cursos, versículo, entre outros.
- **Navbar customizada** — itens do menu com ícones e tipos de link (interno, página custom, externo, âncora, telefone, e-mail, WhatsApp).
- **Página "Sobre"** — conteúdo rico com história, pastor, missão, visão, valores, timeline, galeria.
- **Domínio próprio (CNAME)** — cada igreja pode usar seu próprio domínio.
- **Devocionais com IA** — geração automática de conteúdo devocional.
- **Newsletter** — captura de e-mails com segmentação por categorias.
- **Reações e comentários** — engajamento dos visitantes.

---

## Documentos e Validação

Emissão e validação de documentos oficiais.

- **Templates** — certificados, declarações, credenciais, cartas, autorizações, com brasão, selos, assinaturas.
- **Numeração oficial** — sequência única por tipo de documento.
- **Validação pública** — URL com token HMAC para verificação por terceiros.
- **Atos eclesiásticos** — batismo, casamento, apresentação, consagração, ordenação.

---

## LGPD (Compliance)

Implementação completa da Lei Geral de Proteção de Dados.

- **Consentimento versionado** — cada aceite registra a versão do termo.
- **Direito ao esquecimento** — anonimização irreversível de dados pessoais.
- **Direito à portabilidade** — exportação de dados em JSON e CSV.
- **Retenção** — política configurável de retenção de dados.
- **Auditoria** — log imutável de todo acesso a dados pessoais.
- **DPO** — designação de encarregado de dados por igreja.

---

## Integrações Externas

- **E-mail** — SMTP e IMAP customizados por igreja, com criptografia de credenciais.
- **Pagamentos** — 5 gateways brasileiros e internacionais.
- **IA** — múltiplos provedores com chaves criptografadas.
- **Geolocalização** — lookup de IP sem provedor externo.
- **Armazenamento** — adapter preparado para S3/R2 em produção.

---

> Para detalhes de cada módulo, consulte a documentação interna do time.
