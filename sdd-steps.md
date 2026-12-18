Searched "github/spec-kit" commands speckit.constitution speckit.specify speckit.plan
Searched free tier python backend hosting 2025 2026 Render Koyeb Fly.io Railway Oracle Cloud
Searched free transactional email API Resend Brevo Mailgun limits 2025 2026
Searched site:github.com/github/spec-kit speckit.clarify speckit.tasks speckit.implement speckit.analyze
Searched Koyeb free tier limits 2026 Supabase Neon free postgres limits 2026
Searched GitHub Actions cron free tier minutes Vercel Cloudflare Pages free tier 2026

Como Gerente de Produto focado em **Spec-Driven Development (SDD)** com o **GitHub Spec Kit**, vou estruturar sua resposta em três frentes antes de irmos para os comandos prontos:

1. **Decisões de Produto** (frequência de checagem e algoritmo inteligente de oportunidade);
2. **Benchmarking de Servidores Gratuitos (~10 usuários)** + **Stack Moderna (Python + React)**;
3. **Comandos exatos do GitHub Spec Kit** para gerar e refinar o projeto do zero.

---

## 1. Decisões de Produto (Antes de Especificar)

### A. Frequência de checagem: Horário vs. Diário
Para até 10 usuários (estimando ~50 a 200 produtos monitorados no total), **checagem horária é um erro em servidores gratuitos**, por dois motivos:
1. **Bloqueio Anti-Bot:** Sites como a Amazon bloqueiam rapidamente requisições recorrentes vindas do mesmo IP de datacenter.
2. **Desperdício de cota gratuita:** 24 execuções/dia × 30 dias = 720 execuções/mês. Se você usar headless browser (Playwright), estoura facilmente limites gratuitos de CPU/minutos.

**Recomendação de PM — Frequência Adaptativa (Híbrida):**
* **Padrão: 2x por dia (a cada 12h)** ou **1x por dia** (madrugada + meio-dia). Varejistas raramente mudam preço relevante de hora em hora fora de *flash sales*, e 2x/dia captura quedas diárias sem acionar bloqueios agressivos.
* **Modo Inteligente de Frequência:** Produtos que mudaram de preço recentemente ou que o usuário marcou como "Prioridade" podem ser checados a cada **6h**; produtos estáveis há 30+ dias caem para **1x/dia**.

### B. Como calcular a "Oportunidade de Preço" com Seleção Automática de Janela
Não use LLM (IA generativa) para fazer conta matemática — sai caro, é lento e inconsistente. Use **estatística robusta com seleção adaptativa de janela** (baseada em **Mediana** e **Percentil**, nunca em Média simples, pois um erro de preço de 1 dia distorce a média):

| Histórico disponível | Janela selecionada automaticamente | Regra de decisão (Oportunidade) |
| :--- | :--- | :--- |
| **< 7 dias** (*Cold Start*) | Preço inicial cadastrado | Alerta apenas se cair ≥ **15%** do preço inicial ou atingir o `preço_alvo` definido pelo usuário. |
| **7 a 29 dias** | Últimos 7–14 dias | Alerta se o preço atual ficar ≥ **12% abaixo da mediana** da janela. |
| **30 a 89 dias** | Últimos 30 dias | Alerta se ficar no **percentil ≤ 15%** e ≥ **10% abaixo da mediana**. |
| **90+ dias** | **Seletor Inteligente (30d vs 90d)** | Calcula o *Coeficiente de Variação (CV)*:<br>• **Alta volatilidade** (promoções falsas/sobe-e-desce semanal): usa **90 dias** para só alertar em quedas reais.<br>• **Baixa volatilidade recente / mudança estrutural** (produto ficou permanentemente mais barato ou mais caro nos últimos 30d): usa **30 dias** para não comparar com um preço antigo obsoleto. |

> **Regra anti-spam (Cooldown):** Mesmo que o preço continue baixo por 3 dias seguidos, o sistema não deve mandar 3 e-mails. Só reenvia se houver uma nova queda adicional (ex.: mais 5% abaixo do último preço alertado) ou após *N* dias de cooldown.

---

## 2. Benchmarking de Servidores Gratuitos (~10 Usuários) + Stack Moderna

### A Armadilha dos Servidores Gratuitos para Scrapers
PaaS gratuitos como **Render** e **Koyeb** colocam o backend para dormir (*sleep*) após inatividade. Se você colocar um cron (`APScheduler`/`Celery`) *dentro* da API Python, **ele para de rodar quando o servidor dorme**.
Além disso, sites como Amazon exigem extração resiliente (metadados JSON-LD/OpenGraph e, às vezes, Playwright/Chromium), que consome bastante RAM.

### Benchmarking Atualizado (Tier Gratuito Real)

#### 1. Backend Python (API Web)
| Plataforma | Recursos Free | Limitação / Pegadinha | Veredito |
| :--- | :--- | :--- | :--- |
| **Render** | 512 MB RAM, 750h/mês | **Dorme após 15 min** sem tráfego (cold start de 30–60s). Postgres gratuito expira em 30 dias. | Bom para a API se o banco for externo (Neon/Supabase). |
| **Koyeb** | 0.1 vCPU, 512 MB RAM | **Dorme após 1h** sem tráfego. Sem domínio customizado no free tier. | Alternativa sólida ao Render (demora mais para dormir). |
| **Oracle Cloud (Always Free)** | Até 4 vCPU ARM + 24 GB RAM | Roda 24/7 sem dormir, **mas** o cadastro recusa cartões com frequência e falta estoque de VM ARM. Exige gerenciar Linux/Docker. | Melhor poder bruto se conseguir criar a conta. |
| **Fly.io / Railway** | — | Fly.io encerrou o free tier universal para contas novas; Railway dá créditos mínimos de trial ($5/mês no plano Hobby). | Descartar se a regra for **R\$ 0 absoluto**. |

#### 2. Worker de Scraping (Onde a mágica do Custo Zero acontece)
* **GitHub Actions (Cron Scheduler):** **2.000 minutos/mês grátis** em repositórios privados (ilimitado em públicos).
  * *Por que é excelente:* Roda em uma VM Ubuntu limpa com 7 GB de RAM — dá para rodar Python + Playwright sem estourar os 512 MB do Render/Koyeb. *Obs.:* o cron do GitHub pode atrasar alguns minutos em horários de pico, e workflows pausam se o repo ficar 60 dias sem commit.
* **Cloudflare Workers (Cron Triggers):** 100.000 req/dia grátis. Pode servir como "despertador" para acordar sua API no Render/Koyeb no horário certo se o scraper for leve (HTTP puro).

#### 3. Banco de Dados PostgreSQL
* **Neon (Recomendado):** **1 GB** de armazenamento e **100 CU-hours/mês**. Dorme após 5 min de inatividade, mas **acorda automaticamente** na primeira query (sem pausa manual).
* **Supabase:** **500 MB** de banco + **Auth pronto (50 mil MAUs grátis)**. *Pegadinha:* pausa o projeto após 7 dias sem nenhuma atividade (como seu scraper roda diariamente, ele nunca pausa!).

#### 4. Frontend React + E-mail Transacional
* **Frontend:** **Cloudflare Pages** (banda e requisições ilimitadas, 500 builds/mês) ou **Vercel Hobby** (100 GB banda/mês).
* **E-mail:** **Resend** (**3.000 e-mails/mês**, máx. 100/dia, sem rodapé de propaganda) ou **Brevo** (300 e-mails/dia, mas coloca rodapé *"Sent with Brevo"*).

### Stack Moderna Recomendada (Python + React)
* **Backend:** **Python 3.12+**, **FastAPI**, **Pydantic v2**, **SQLAlchemy 2.0 (async) + Alembic**, gerenciado com **`uv`**.
* **Extração de Preços:** Camada 1: `httpx` + `extruct` (JSON-LD/Schema.org) + `selectolax` (CSS selectors); Camada 2 (fallback para sites dinâmicos): `Playwright`.
* **Auth:** **Supabase Auth** (login com e-mail/senha ou Google OAuth pronto em minutos; o FastAPI apenas valida o JWT) **ou** JWT nativo no FastAPI (`PyJWT` + `pwdlib` com Argon2).
* **Frontend:** **React 19 + TypeScript + Vite**, **Tailwind CSS v4 + shadcn/ui**, **TanStack Query** (cache/fetch), **Recharts** (gráficos de histórico de preço).

---

## 3. Comandos no GitHub Spec Kit (Prontos para Uso)

No GitHub Spec Kit, você nunca mistura **"O quê/Por quê"** com **"Como (código/infra)"** logo de início. A sequência oficial é:
`specify init` $\rightarrow$ `/speckit.constitution` $\rightarrow$ `/speckit.specify` $\rightarrow$ `/speckit.clarify` $\rightarrow$ `/speckit.plan` $\rightarrow$ `/speckit.tasks` $\rightarrow$ `/speckit.analyze` $\rightarrow$ `/speckit.implement`.

### Passo 0: Inicialização no Terminal
```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
specify init price-radar
```

---

### Passo 1: `/speckit.constitution` (As Leis Imutáveis do Projeto)
Define regras de arquitetura, segurança e custo que a IA nunca pode violar durante todo o projeto.

```text
/speckit.constitution
Este projeto ("PriceRadar") é um monitor pessoal de preços multi-usuário projetado para operar estritamente dentro de limites gratuitos (zero-cost architecture) para até 10 usuários simultâneos.

Princípios Inegociáveis:
1. Isolamento Multi-Tenant: Todo produto monitorado, histórico de preço e alerta pertence a um único user_id autenticado. Nenhuma rota pode expor dados de outro usuário.
2. Arquitetura Serverless-Friendly e Desacoplada: A API web não pode depender de processos em memória contínua (in-memory schedulers), pois o servidor entra em modo sleep. Toda coleta periódica deve ser executada por um job agendado externo/stateless.
3. Extração Resiliente e Ética: O scraper deve respeitar timeouts curtos, usar User-Agents válidos, aplicar backoff em erros 429/503 e nunca armazenar HTML bruto no banco — apenas preço, moeda, disponibilidade e timestamp.
4. Anti-Spam de Notificações: O motor de alertas deve garantir idempotência e cooldown para evitar envios repetidos sobre a mesma queda de preço.
5. Qualidade e Tipagem: Código Python estritamente tipado (Pydantic v2 / type hints) e TypeScript strict no frontend. Testes unitários obrigatórios para toda a lógica de cálculo de oportunidade de preço.
```

---

### Passo 2: `/speckit.specify` (O Produto: O Quê e Por Quê — Sem Stack)
No Spec Kit, o `/speckit.specify` foca em **histórias de usuário, regras de negócio e critérios de aceite**.

```text
/speckit.specify
Construir uma aplicação web de monitoramento inteligente de preços de produtos em lojas online.

Fluxos e Funcionalidades Core (MVP):
1. Autenticação de Usuários:
   - Cadastro, login, logout e recuperação de senha por e-mail.
   - Cada usuário visualiza e gerencia apenas os seus próprios produtos cadastrados.

2. Cadastro e Gestão de Produtos:
   - O usuário cola a URL de qualquer produto (ex: Amazon, Mercado Livre, Kabum, etc.).
   - O sistema extrai automaticamente título, imagem (se disponível), moeda e preço atual, exibindo um preview para confirmação ou permitindo que o usuário informe um "preço alvo" opcional.
   - Se a loja bloquear ou não for possível ler o preço automaticamente na primeira tentativa, o sistema deve exibir uma mensagem clara de erro explicando que a URL não é suportada/acessível no momento, sem salvar dados corrompidos.
   - O usuário pode pausar, retomar ou excluir um produto monitorado, e visualizar o gráfico histórico de preços (7d, 30d, 90d, Tudo).

3. Monitoramento Periódico:
   - O sistema verifica automaticamente os preços dos produtos ativos de forma periódica (padrão: 2x ao dia; produtos sem alteração há mais de 30 dias reduzem para 1x ao dia).
   - Cada checagem registra um ponto no histórico (data/hora, preço, status: sucesso/indisponível/erro_extracao).

4. Motor Inteligente de Oportunidade de Preço:
   - Ao registrar um novo preço menor que o anterior, o sistema avalia se é uma "boa oportunidade" usando seleção automática de janela temporal:
     * < 7 dias de histórico: compara contra o preço inicial cadastrado (alerta se queda >= 15% ou atingir preço alvo).
     * 7 a 29 dias: compara contra a mediana do histórico disponível (alerta se queda >= 12%).
     * 30 a 89 dias: compara contra a mediana de 30 dias (alerta se estiver no percentil <= 15% e queda >= 10%).
     * >= 90 dias: escolhe automaticamente entre a janela de 30 dias ou 90 dias com base na volatilidade (se o produto oscila muito em promoções curtas, usa 90 dias; se houve mudança estrutural recente de preço base, usa 30 dias).
   - Se o usuário definiu um "preço alvo", esse critério também dispara o alerta quando atingido.

5. Notificação por E-mail:
   - Envia um e-mail contendo nome do produto, preço anterior/mediana de referência, preço atual, percentual de desconto, janela usada na análise e link direto para o produto.
   - Regra anti-spam: aplica cooldown de 72 horas para o mesmo produto, exceto se houver uma nova queda adicional de pelo menos 5% em relação ao último preço alertado.
```

---

### Passo 3: `/speckit.clarify` (Refinamento antes da Arquitetura)
Execute `/speckit.clarify` sem texto longo — a própria IA vai ler o `spec.md` e fazer perguntas de borda. Abaixo estão as **perguntas que você deve esperar** e **como respondê-las** para deixar a spec blindada:

* *Dúvida típica 1: "Se 2 usuários monitorarem a mesma URL da Amazon, fazemos scraping 2 vezes?"*
  * **Sua resposta:** "Não. Desacoplar a coleta por URL normalizada (canônica): o worker faz scraping 1 única vez por URL única e distribui o registro/avaliação de alerta para todos os usuários que seguem aquela URL." *(Economia enorme de cota e evita rate limit!)*
* *Dúvida típica 2: "O que fazer quando o produto aparece como 'Fora de Estoque / Indisponível'?"*
  * **Sua resposta:** "Registrar status `out_of_stock` sem preço e não tratar como queda para 0. Se o produto voltar ao estoque em um preço de oportunidade, disparar alerta."
* *Dúvida típica 3: "Qual o limite de produtos por usuário no plano gratuito?"*
  * **Sua resposta:** "Limite inicial configurável de até 20 produtos ativos por usuário para proteger o tier gratuito."

---

### Passo 4: `/speckit.plan` (Arquitetura e Stack Técnica)
Aqui você finalmente define **Python + React + Infraestrutura Gratuita**.

```text
/speckit.plan
Implementar a especificação com foco em custo zero, alta manutenibilidade e implantação em tiers gratuitos:

Stack e Infraestrutura:
- Frontend: React 19 + TypeScript + Vite, estilizado com Tailwind CSS e shadcn/ui. Gerenciamento de estado remoto com TanStack Query e gráficos com Recharts. Deploy no Cloudflare Pages (ou Vercel Hobby).
- Backend API: Python 3.12+ com FastAPI, Pydantic v2, SQLAlchemy 2.0 (async) e Alembic, gerenciado com uv. Deploy no Render (Free Web Service) ou Koyeb (Free).
- Banco de Dados e Auth: Neon Postgres (Free Tier) para persistência + Supabase Auth (Free Tier) para autenticação JWT (ou JWT nativo no FastAPI caso prefira independência total do Supabase — prefiro Supabase Auth para reduzir código de reset de senha/sessão).
- Worker de Coleta (Scraper): Script Python isolado executado via GitHub Actions Cron (2x ao dia: 06:00 e 18:00 UTC), conectando diretamente ao banco Neon para evitar problemas de sleep do servidor web.
- Estratégia de Extração em Camadas:
  1. Tentativa rápida via `httpx` + `extruct` (JSON-LD / OpenGraph / Microdata) + `selectolax` (regras específicas para Amazon, Mercado Livre e seletores genéricos).
  2. Fallback automático para `Playwright` (Chromium headless) apenas quando a camada 1 falhar ou detectar JS-rendering/bloqueio leve.
- E-mail Transacional: Integração via API HTTP do Resend (Free Tier: 3.000/mês, 100/dia).

Organize em monorepo com `/backend`, `/worker` (compartilhando modelos/lógica de oportunidade via pacote interno) e `/frontend`.
```

---

### Passo 5: Execução e Refinamento Contínuo (`/speckit.tasks`, `/speckit.analyze`, `/speckit.implement`)

Depois do `/speckit.plan`, rode nesta ordem:

1. `/speckit.tasks` — Quebra o plano em tarefas pequenas por história de usuário (ex.: setup do banco, motor estatístico de oportunidade, endpoint de cadastro, scraper, workflow do GitHub Actions, telas React).
2. `/speckit.analyze` — Faz uma auditoria cruzada entre `constitution.md`, `spec.md`, `plan.md` e `tasks.md` (ex.: verifica se o `plan` não esqueceu a regra de cooldown ou isolamento multi-tenant).
3. `/speckit.implement` — Pede para o agente implementar fase por fase (ex.: *"Implemente apenas a Fase 1 e Fase 2 e rode os testes unitários do motor de oportunidade antes de seguir"*).

#### Como refinar o produto depois (Ciclo Iterativo do Spec Kit)
Quando quiser adicionar novas features depois do MVP (ex.: **notificação via Telegram/WhatsApp**, **extensão de Chrome para salvar o link com 1 clique**, ou **comparação de preço com histórico de cupons**), basta abrir um novo ciclo criando uma nova feature branch/spec com:
```text
/speckit.specify Adicionar canal de notificação via bot do Telegram...
```
E repetir `clarify` $\rightarrow$ `plan` $\rightarrow$ `tasks` $\rightarrow$ `implement` — a `constitution.md` continuará garantindo que as novas funcionalidades respeitem o custo zero e o isolamento entre usuários.

Se quiser, posso te ajudar a escrever os **critérios matemáticos exatos da seleção automática (30d vs 90d)** ou já refinar as respostas do `/speckit.clarify` para o seu caso de uso específico (quais lojas brasileiras/internacionais você mais pretende monitorar).