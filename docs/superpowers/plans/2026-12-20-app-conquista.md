# App de mensagens para conquista — Plano de implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Web app para celular, vendido por assinatura na Hotmart, que lê prints (conversa ou perfil do Instagram) e gera mensagens personalizadas com IA a partir do perfil do cliente.

**Architecture:** Um único Cloudflare Worker em TypeScript serve a página estática (`public/`) e a API (`/api/*`). O estado (assinaturas, sessões, perfis, eventos de webhook) fica no Cloudflare D1. A IA é chamada pelo SDK oficial da Anthropic dentro do Worker, com saída estruturada (Zod). A Hotmart avisa o Worker por webhook.

**Tech Stack:** TypeScript, Cloudflare Workers + Static Assets + D1, Wrangler, `@anthropic-ai/sdk`, `zod`, Vitest com `@cloudflare/vitest-pool-workers`; frontend em HTML/CSS/JS puro (sem framework, sem build).

**Spec:** `docs/superpowers/specs/2026-12-20-app-conquista-design.md`

**Onde o código fica:** num repositório novo e próprio (spec §7). Todos os caminhos abaixo são relativos à raiz desse repositório. Enquanto ele não existir, o executor cria a pasta `app-conquista/` neste repositório, no branch de trabalho, e a move depois.

## Global Constraints

- Planos: `mensal` = R$ 27, 100 gerações, 30 dias; `trimestral` = R$ 47, 300 gerações, 90 dias.
- "Gerar" (3 mensagens) = 1 geração; "Outra" (1 tom) = 1 geração; recusas e erros = 0.
- Prints nunca são gravados em banco nem em log; nenhum `console.log` de corpo de requisição.
- A chave da Anthropic só existe como secret do Worker (`ANTHROPIC_API_KEY`), nunca no navegador.
- Modelo da IA lido de `env.MODEL`; custo-alvo ≈ US$ 0,009 (R$ 0,05) por geração — o dono escolhe o modelo (ver "Decisão pendente" no fim).
- Tons fixos, nesta ordem: `charmosa` 😏, `engracada` 😂, `romantica` ❤️.
- Recusa obrigatória: pessoa aparentando menos de 18 anos; pedido de não contato / bloqueio / várias mensagens sem resposta (este último só em modos de investida).
- Sem manipulação: nada de ciúme provocado, chantagem emocional, insistência após "não".
- Português do Brasil em todo texto visível; celular primeiro (largura de referência 375 px).
- O app não aparece no site da Merli Cosméticos.

## Review Focus

1. **Webhook repetido ou fora de ordem** (Hotmart reenvia a mesma renovação; cancelamento chega antes da aprovação) → nunca dobra o saldo; o ciclo pago continua valendo. Teste na Task 3.
2. **Dois toques rápidos em "Gerar" com saldo 1** → só uma geração é descontada; a segunda recebe "saldo esgotado". Teste na Task 2.
3. **Print do iPhone (HEIC) ou foto enorme (10 MB)** → o celular converte para JPEG ≤ 1568 px; o servidor recusa acima de 5 MB com mensagem amigável e sem descontar. Testes nas Tasks 6 e 7.
4. **IA falha, demora ou recusa (`stop_reason: "refusal"`, erro 5xx, JSON inválido)** → nada é descontado; o cliente vê "Não consegui gerar agora, tente de novo". Teste na Task 6.
5. **Tentativas de login com código errado** → mensagem genérica ("e-mail ou código não conferem"); após 5 falhas por e-mail em 1 hora, bloqueia por 1 hora. Teste na Task 4.

---

### Task 1: Esqueleto do projeto e banco

**Files:**
- Create: `package.json`, `tsconfig.json`, `wrangler.jsonc`, `vitest.config.ts`, `.gitignore`, `.dev.vars.example`
- Create: `migrations/0001_init.sql`
- Create: `src/index.ts`, `src/env.ts`, `src/plans.ts`
- Create: `public/index.html` (placeholder "Em breve")
- Test: `test/health.test.ts`

**Interfaces:**
- Produces:
  - `interface Env { DB: D1Database; ASSETS: Fetcher; ANTHROPIC_API_KEY: string; MODEL: string; HOTMART_HOTTOK: string; HOTMART_PLAN_MENSAL: string; HOTMART_PLAN_TRIMESTRAL: string }` em `src/env.ts`
  - `type PlanId = "mensal" | "trimestral"`; `const PLANS: Record<PlanId, { quota: number; days: number; priceBRL: number }>` em `src/plans.ts`
  - `GET /api/health` → `200 {"ok":true}`
  - Tabelas (`migrations/0001_init.sql`):
    - `subscriptions(id TEXT PK /* código do assinante Hotmart */, email TEXT NOT NULL, plan TEXT NOT NULL, transaction_code TEXT NOT NULL, cycle_end INTEGER NOT NULL /* epoch ms */, quota INTEGER NOT NULL, used INTEGER NOT NULL DEFAULT 0, status TEXT NOT NULL /* active|canceled|ended */, last_event_at INTEGER NOT NULL /* creation_date do último evento aplicado */, updated_at INTEGER NOT NULL)` + índice em `email`
    - `transactions(code TEXT PK, subscription_id TEXT NOT NULL)` — todos os códigos HP de um assinante, para o login
    - `webhook_events(id TEXT PK, received_at INTEGER NOT NULL)`
    - `sessions(token TEXT PK, email TEXT NOT NULL, expires_at INTEGER NOT NULL)`
    - `login_failures(email TEXT NOT NULL, at INTEGER NOT NULL)`
    - `profiles(email TEXT PK, data TEXT NOT NULL /* JSON */, updated_at INTEGER NOT NULL)`

- [ ] **Step 1:** `npm init`, instalar `wrangler`, `typescript`, `vitest`, `@cloudflare/vitest-pool-workers`, `@cloudflare/workers-types`, `@anthropic-ai/sdk`, `zod`. `wrangler.jsonc` com `assets.directory = "./public"`, `assets.binding = "ASSETS"`, `run_worker_first = ["/api/*"]`, binding D1 `DB`, `migrations_dir = "migrations"`. `vitest.config.ts` aplicando as migrações no D1 de teste.
- [ ] **Step 2: Teste que falha** — `test/health.test.ts`: `SELF.fetch("https://x/api/health")` → status 200, JSON `{ ok: true }`; e `PLANS.mensal` igual a `{ quota: 100, days: 30, priceBRL: 27 }`, `PLANS.trimestral` igual a `{ quota: 300, days: 90, priceBRL: 47 }`.
- [ ] **Step 3:** Rodar `npx vitest run test/health.test.ts` → FAIL.
- [ ] **Step 4:** Implementar `src/index.ts` (roteador simples por `pathname`; rota desconhecida em `/api/*` → 404 JSON; resto → `env.ASSETS.fetch`), `src/env.ts`, `src/plans.ts`, a migração.
- [ ] **Step 5:** `npx vitest run` → PASS. `npx tsc --noEmit` → sem erros.
- [ ] **Step 6:** Commit `chore: esqueleto do worker, D1 e planos`.

---

### Task 2: Saldo de gerações

**Files:**
- Create: `src/access.ts`
- Test: `test/access.test.ts`

**Interfaces:**
- Consumes: tabela `subscriptions`, `PLANS`.
- Produces (em `src/access.ts`):
  - `getBalance(db: D1Database, email: string, now: number): Promise<{ remaining: number; nextRenewal: number | null; activeCount: number }>` — soma `quota - used` das assinaturas com `cycle_end > now` e `status != 'ended'`.
  - `consumeGeneration(db: D1Database, email: string, now: number): Promise<{ ok: true; remaining: number } | { ok: false; nextRenewal: number | null }>` — escolhe a assinatura válida com saldo e menor `cycle_end`, e faz `UPDATE subscriptions SET used = used + 1 WHERE id = ? AND used < quota AND cycle_end > ?`; se `changes = 0`, tenta a próxima; nenhuma → `ok: false`.

- [ ] **Step 1: Testes que falham** em `test/access.test.ts` (inserindo linhas direto no D1):
  - `getBalance` com uma assinatura mensal `used=13` → `remaining: 87`.
  - Duas assinaturas ativas (100 e 300, nenhuma usada) → `remaining: 400`, `activeCount: 2`.
  - Assinatura com `cycle_end < now` → não conta.
  - `consumeGeneration` com duas ativas desconta da que vence antes.
  - **Review Focus 2:** saldo 1, `Promise.all([consume, consume])` → exatamente um `ok: true` e um `ok: false`; `used` final = `quota`.
- [ ] **Step 2:** `npx vitest run test/access.test.ts` → FAIL.
- [ ] **Step 3:** Implementar `getBalance` e `consumeGeneration`.
- [ ] **Step 4:** `npx vitest run test/access.test.ts` → PASS.
- [ ] **Step 5:** Commit `feat: saldo e consumo atômico de gerações`.

---

### Task 3: Webhook da Hotmart

**Files:**
- Create: `src/hotmart.ts`
- Create: `test/fixtures/hotmart/*.json` (um por evento)
- Modify: `src/index.ts` (rota `POST /api/hotmart/webhook`)
- Test: `test/hotmart.test.ts`

**Interfaces:**
- Consumes: `PLANS`, `Env.HOTMART_HOTTOK`, `Env.HOTMART_PLAN_MENSAL`, `Env.HOTMART_PLAN_TRIMESTRAL`.
- Produces:
  - `handleHotmartWebhook(req: Request, env: Env, now: number): Promise<Response>`
  - `applyHotmartEvent(db: D1Database, event: HotmartEvent, planOf: (planId: string) => PlanId | null, now: number): Promise<void>`
  - `type HotmartEvent = { id: string; event: string; createdAt: number /* creation_date, epoch ms */; email: string; transaction: string; subscriberCode: string; hotmartPlanId: string }` e `parseHotmartPayload(json: unknown): HotmartEvent | null`

Regras (spec §6):

| Evento Hotmart | Efeito |
|---|---|
| `PURCHASE_APPROVED` | se assinante novo: cria com `cycle_end = now + days`, `used = 0`; se existente: `cycle_end = max(cycle_end, now) + days`, `used = 0`, `status='active'`; grava `transaction` em `transactions` |
| `SUBSCRIPTION_CANCELLATION`, `PURCHASE_CANCELED`, `PURCHASE_DELAYED` | `status = 'canceled'` (vale até `cycle_end`) |
| `PURCHASE_REFUNDED`, `PURCHASE_CHARGEBACK` | `status = 'ended'`, `cycle_end = now` |
| outros | ignora, responde 200 |

- Cabeçalho `X-HOTMART-HOTTOK` diferente de `env.HOTMART_HOTTOK` → 401.
- `id` já presente em `webhook_events` → 200 sem efeito (idempotência).
- Plano desconhecido → 200, ignora e registra só o `id` do evento (sem dados pessoais).
- Ordem: um evento de status (cancelamento, reembolso) com `createdAt` menor que `last_event_at` da assinatura não muda o `status`. Uma aprovação sempre estende o ciclo (pagamento recebido), mas só muda `status` se for mais nova que `last_event_at`.

- [ ] **Step 1:** Montar as fixtures a partir do formato do Webhook 2.0 da documentação da Hotmart (developers.hotmart.com) e, se o dono já tiver o produto criado, de um envio de teste real da ferramenta de webhook da Hotmart. Conferir os caminhos de `email`, `transaction`, `subscriber.code` e `plan.id` antes de escrever `parseHotmartPayload`.
- [ ] **Step 2: Testes que falham** em `test/hotmart.test.ts`:
  - Aprovação nova (mensal) → `getBalance(...).remaining === 100`; login futuro acha `transaction` em `transactions`.
  - Renovação com 40 usadas e 5 dias restantes → `used = 0`, `cycle_end = antigo + 30 dias`.
  - **Review Focus 1:** o mesmo evento enviado 2× → saldo 100, não 200. Renovação (createdAt T1) e cancelamento (createdAt T2 > T1) chegando na ordem cancelamento → renovação → ciclo estendido e `status='canceled'`. Cancelamento antigo (T0 < aprovação) chegando depois → `status` continua `active`.
  - Cancelamento → saldo continua até `cycle_end`; depois de `cycle_end` → 0.
  - Reembolso → saldo 0 na hora; reembolso de uma assinatura não afeta outra do mesmo e-mail.
  - Hottok errado → 401 e nada gravado.
- [ ] **Step 3:** `npx vitest run test/hotmart.test.ts` → FAIL.
- [ ] **Step 4:** Implementar `parseHotmartPayload`, `applyHotmartEvent`, `handleHotmartWebhook` e a rota.
- [ ] **Step 5:** `npx vitest run` → PASS.
- [ ] **Step 6:** Commit `feat: webhook da Hotmart com idempotência`.

---

### Task 4: Login e sessão

**Files:**
- Create: `src/auth.ts`
- Modify: `src/index.ts` (rotas `POST /api/login`, `POST /api/logout`, `GET /api/me`)
- Test: `test/auth.test.ts`

**Interfaces:**
- Consumes: `transactions`, `subscriptions`, `getBalance`.
- Produces:
  - `login(db: D1Database, email: string, transactionCode: string, now: number): Promise<{ ok: true; token: string } | { ok: false; reason: "invalid" | "locked" }>` — e-mail normalizado (trim + minúsculas); código normalizado (trim + maiúsculas); confere `transactions.code` → `subscriptions.email`; token = 32 bytes aleatórios em hex; sessão de 90 dias.
  - `requireSession(req: Request, db: D1Database, now: number): Promise<{ email: string } | null>` — lê `Authorization: Bearer <token>`.
  - `GET /api/me` → `{ email, remaining, nextRenewal, hasProfile }`.
  - Sessão válida mas sem assinatura ativa → `/api/me` responde com `remaining: 0` (o app mostra "assinatura encerrada" com link para renovar).

- [ ] **Step 1: Testes que falham:** login correto → token; e-mail com maiúsculas e espaços funciona; código de outro e-mail → `invalid`; **Review Focus 5:** 5 falhas em 1 h → 6ª tentativa (mesmo correta) → `locked`; após 1 h → libera. `requireSession` com token expirado → `null`. `/api/me` sem token → 401.
- [ ] **Step 2:** `npx vitest run test/auth.test.ts` → FAIL.
- [ ] **Step 3:** Implementar.
- [ ] **Step 4:** `npx vitest run` → PASS.
- [ ] **Step 5:** Commit `feat: login por e-mail e código da transação`.

---

### Task 5: Perfil do cliente

**Files:**
- Create: `src/profile.ts`
- Modify: `src/index.ts` (rotas `GET /api/profile`, `PUT /api/profile`)
- Test: `test/profile.test.ts`

**Interfaces:**
- Consumes: `requireSession`.
- Produces:
  - `ProfileSchema` (Zod) em `src/profile.ts`: `{ name: string(1..40); age: int(18..99); work: string(1..120); fun: string(1..200); quality: string(1..120); values: string(1..200); style: enum("engracado","romantico","direto","tranquilo"); avoid?: string(..120) }`
  - `type Profile = z.infer<typeof ProfileSchema>`
  - `getProfile(db, email): Promise<Profile | null>`; `saveProfile(db, email, profile, now): Promise<void>`

- [ ] **Step 1: Testes que falham:** PUT válido e GET devolve o mesmo; `age: 17` → 400 com mensagem "O app é só para maiores de 18 anos"; campo acima do limite → 400; sem sessão → 401.
- [ ] **Step 2:** FAIL. **Step 3:** Implementar. **Step 4:** PASS.
- [ ] **Step 5:** Commit `feat: perfil do cliente`.

---

### Task 6: Geração de mensagens com IA

**Files:**
- Create: `src/prompt.ts`, `src/claude.ts`, `src/generate.ts`
- Modify: `src/index.ts` (rota `POST /api/generate`)
- Test: `test/generate.test.ts`, `test/prompt.test.ts`

**Interfaces:**
- Consumes: `requireSession`, `getProfile`, `getBalance`, `consumeGeneration`.
- Produces:
  - `GenerateRequestSchema` (Zod), corpo JSON:
    `{ mode: "conversa" | "primeira" | "ex"; image?: { mediaType: "image/jpeg" | "image/png"; data: string /* base64 */ }; who?: "nova" | "ex" /* modo conversa */; goal?: string(..200); channel?: "instagram" | "whatsapp" | "app_namoro" /* modo primeira */; about?: string(..400) /* primeira sem print */; ex?: { since: string(..60); why: string(..300); talking: boolean; changed: string(..300) }; tone?: "charmosa" | "engracada" | "romantica" /* presente = "Outra" */ }`
  - `GenerationSchema` (Zod) — saída da IA: `{ refusal: null | { kind: "menor" | "sem_contato" | "outro"; message: string }; messages: { tone: "charmosa" | "engracada" | "romantica"; text: string }[]; tip: string }`
  - Resposta `200 { refusal, messages, tip, remaining }`; `402 { error: "sem_saldo", nextRenewal }`; `413 { error: "imagem_grande" }`; `502 { error: "ia_indisponivel" }`; `400` para corpo inválido.
  - `SYSTEM_PROMPT: string` em `src/prompt.ts` (fixo, para cache) e `buildUserContent(profile: Profile, req: GenerateRequest): Anthropic.ContentBlockParam[]` (imagem primeiro, depois texto).
  - `type Generator = (system: string, content: Anthropic.ContentBlockParam[]) => Promise<Generation>`; `createClaudeGenerator(env: Env): Generator`.
  - `handleGenerate(req: Request, env: Env, now: number, generate: Generator): Promise<Response>` — o gerador é injetado para os testes.
  - `createFakeGenerator(): Generator` em `src/claude.ts` — devolve 3 mensagens fixas (ou 1, se pedido um tom); `src/index.ts` usa o falso quando `env.MODEL === "fake"` (só para desenvolvimento e e2e).

Fluxo de `handleGenerate`: sessão → validar corpo → imagem com mais de 5 MB (base64 decodificado) → 413 → perfil obrigatório (400 `sem_perfil`) → `getBalance` = 0 → 402 → chamar `generate` → se `refusal` → 200 sem descontar → senão `consumeGeneration` (se falhar por corrida → 402) → 200. Qualquer exceção do gerador → 502 sem descontar. Nunca registrar `image` nem textos.

`createClaudeGenerator`: `client.beta.messages.parse` com `model: env.MODEL`, `max_tokens: 4000`, `output_config: { effort: "low", format: zodOutputFormat(GenerationSchema) }`, `system` com `cache_control: { type: "ephemeral" }`, e — se o modelo escolhido for Opus 5.5 ou Sonnet 5.5 — `betas: ["server-side-fallback-2026-07-01"]` + `fallbacks: "default"`. `stop_reason === "refusal"` ou `parsed_output` nulo → lançar erro (vira 502). Conferir as assinaturas exatas no README TypeScript do SDK antes de escrever.

O `SYSTEM_PROMPT` precisa dizer, em português: quem é o cliente (perfil vem no conteúdo); três tons na ordem fixa (ou só o tom pedido em `tone`); mensagens curtas como em chat, naturais, no jeito do perfil (`style`, `avoid`); partir de algo concreto do print; usar só o que está no print; sedução com charme, humor e confiança — sem manipulação, ciúme, chantagem ou insistência; recusar com `kind: "menor"` se a pessoa aparentar menos de 18 anos; recusar com `kind: "sem_contato"` se houver pedido de não contato, bloqueio ou várias mensagens dele sem resposta (exceto quando o objetivo for pedir desculpas sem pedir nada em troca); `tip` com uma frase prática; no modo `primeira`, a dica lembra de mandar só uma mensagem e esperar.

- [ ] **Step 1: Testes que falham** (`test/generate.test.ts`, com gerador falso):
  - Modo `conversa` com saldo 10 → 200, 3 mensagens nos tons `charmosa`, `engracada`, `romantica`, `remaining: 9`.
  - Com `tone: "engracada"` → o gerador recebe pedido de 1 tom; desconta 1.
  - Gerador devolve `refusal.kind = "menor"` → 200 com `refusal`, saldo inalterado.
  - **Review Focus 4:** gerador lança erro → 502 `ia_indisponivel`, saldo inalterado.
  - **Review Focus 3:** imagem de 6 MB → 413, gerador não é chamado.
  - Saldo 0 → 402 com `nextRenewal`; gerador não chamado.
  - Sem perfil → 400 `sem_perfil`.
- [ ] **Step 2: Testes de prompt** (`test/prompt.test.ts`): `buildUserContent` coloca o bloco de imagem antes do texto; o texto contém `name`, `work` e `style` do perfil e o `goal`; sem `image` não há bloco de imagem; `SYSTEM_PROMPT` não contém nada variável (mesmo valor em duas importações).
- [ ] **Step 3:** `npx vitest run test/generate.test.ts test/prompt.test.ts` → FAIL.
- [ ] **Step 4:** Implementar `prompt.ts`, `claude.ts`, `generate.ts` e a rota.
- [ ] **Step 5:** `npx vitest run` → PASS; `npx tsc --noEmit` limpo.
- [ ] **Step 6: Teste real (custa centavos — só com a chave do dono configurada em `.dev.vars`):** `npx wrangler dev`, gerar 1 vez para cada modo com prints de exemplo fictícios; conferir no `usage` da resposta o custo por geração e anotar no PR. Conferir que um print com aparência de menor dispara recusa.
- [ ] **Step 7:** Commit `feat: geração de mensagens com IA`.

---

### Task 7: Telas do app

**Files:**
- Create: `public/index.html`, `public/style.css`, `public/app.js`, `public/privacidade.html`
- Create: `public/image.js` (redução de imagem)
- Test: `test/e2e/app.spec.ts` (Playwright contra `wrangler dev`, com `MODEL=fake` ativando um gerador falso em dev)

**Interfaces:**
- Consumes: todas as rotas `/api/*` acima.
- Produces:
  - `downscaleImage(file: File): Promise<{ mediaType: "image/jpeg"; data: string }>` em `public/image.js` — desenha no `<canvas>` com lado maior ≤ 1568 px e exporta JPEG qualidade 0,8 (resolve HEIC em navegadores que já decodificam HEIC; se o navegador não decodificar, mostra "Não consegui abrir essa imagem. Tire o print de novo ou envie em JPG/PNG").
  - Telas (uma `<section>` por tela, troca por `hidden`): `login` → `perfil` (8 perguntas, uma por vez, com barra de progresso) → `inicio` (responder conversa) → `resultado`; botões secundários `primeira`, `ex`, `meuPerfil`; saldo visível no rodapé (`87 restantes`).
  - Token salvo em `localStorage` (`ac_token`); 401 em qualquer chamada → volta ao login.
  - `resultado`: 3 cartões (😏 Charmosa, 😂 Engraçada, ❤️ Romântica), cada um com **Copiar** (`navigator.clipboard.writeText`, confirma "Copiado!") e **Outra** (chama com `tone`, substitui só aquele cartão); dica abaixo; se `refusal`, mostra só a mensagem da recusa.
  - Mensagens de erro: 402 → "Suas gerações deste ciclo acabaram. Renovam em DD/MM." (+ sugestão do trimestral para quem está no mensal); 413 → texto da Review Focus 3; 502 → "Não consegui gerar agora, tente de novo."
  - `privacidade.html`: o que é guardado (e-mail, dados da assinatura, perfil, contador) e o que não é (prints).
  - Layout conforme os esboços da spec §5.3 e §5.4; nome do app provisório "Papo Certo" (trocável num único lugar: `<title>` e `<h1>`).

- [ ] **Step 1: Teste e2e que falha:** login com assinatura semeada → preencher perfil → enviar `test/e2e/print-exemplo.png` → 3 cartões visíveis → "Outra" no segundo troca só ele → saldo cai de 100 para 98. **Review Focus 3:** enviar imagem de 4000×8000 px → o corpo enviado tem lado maior ≤ 1568.
- [ ] **Step 2:** `npx playwright test --trace off` → FAIL.
- [ ] **Step 3:** Implementar as telas.
- [ ] **Step 4:** `npx playwright test --trace off` → PASS.
- [ ] **Step 5:** Screenshots em 375×812 das telas `login`, `perfil`, `inicio`, `resultado`, `primeira`, `ex` para o dono ver.
- [ ] **Step 6:** Commit `feat: telas do app`.

---

### Task 8: Publicação

**Files:**
- Create: `README.md` (passo a passo para o dono)

- [ ] **Step 1:** `README.md` em português com: criar conta Cloudflare; `npx wrangler d1 create`; `npx wrangler d1 migrations apply --remote`; `npx wrangler secret put ANTHROPIC_API_KEY` e `HOTMART_HOTTOK`; preencher `MODEL`, `HOTMART_PLAN_MENSAL`, `HOTMART_PLAN_TRIMESTRAL` em `wrangler.jsonc`; `npx wrangler deploy`; na Hotmart, cadastrar a URL `https://<app>.workers.dev/api/hotmart/webhook` (Webhook 2.0) e colocar o link do app na página de entrega; como trocar para domínio próprio depois.
- [ ] **Step 2:** Rodar a suíte inteira: `npx vitest run && npx playwright test --trace off` → tudo PASS.
- [ ] **Step 3:** Commit `docs: guia de publicação`.

O deploy em si é feito pelo dono (ou com a autorização dele), porque usa as contas dele.

---

## Decisões do dono (2026-12-20)

- Modelo inicial: **`claude-sonnet-5-5`** (`MODEL` em `wrangler.jsonc`); comparar depois com `claude-haiku-5-5` usando prints reais.
- Código em repositório novo e próprio (`app-conquista`).
- Execução: subagent-driven (revisão a cada etapa).

## Referência: custo por modelo

Qual modelo de IA usar. Estimativa por geração (1 print + perfil ≈ 3 mil tokens de entrada, ≈ 600 de saída):

| Modelo | Custo aprox. por geração | Uso máximo no mensal (100) | Qualidade |
|---|---|---|---|
| Claude Opus 5.5 | ~R$ 0,13 | ~R$ 13 de R$ 27 | a melhor |
| Claude Sonnet 5.5 | ~R$ 0,07 | ~R$ 7 de R$ 27 | muito boa |
| Claude Haiku 5.5 | ~R$ 0,004 | ~R$ 0,40 de R$ 27 | boa, mais simples |

O teto do desenho (R$ 0,05) fica abaixo de Opus e Sonnet no uso máximo; a maioria dos clientes não usa tudo. O código lê o modelo de `MODEL`, então dá para trocar sem mexer no código.
