# Curso Open Design â€” 3 Trilhas (formato ARCKHÉ AI)

## Contexto

Open Design (OD) Ã© a alternativa open-source ao [Claude Design][cd] da Anthropic â€” um produto que viralizou em abril/2026 ao mostrar que LLMs podiam parar de escrever prosa e comeÃ§ar a entregar artefatos de design HTML rodÃ¡veis. Mas o Claude Design Ã© fechado, pago, na nuvem, preso ao Anthropic. O OD Ã© local-first, BYOK em todas as camadas, e usa **a CLI de agente que jÃ¡ estÃ¡ no laptop do usuÃ¡rio** (Claude Code, Codex, Cursor, Gemini, etc.) como motor de design â€” conduzida por **31 skills componÃ­veis** (`SKILL.md`) e **72 design systems** (`DESIGN.md`).

O usuÃ¡rio pediu um curso profundo sobre OD em **3 trilhas** (Fundamentos Â· Exemplos de Uso Â· TÃ©cnicas AvanÃ§adas), seguindo o formato ARCKHÉ AI que ele jÃ¡ usa em outros cursos. O curso precisa ser conteÃºdo denso de verdade â€” nÃ£o panorama superficial â€” porque o OD nÃ£o Ã© um produto raso: ele empilha 6+ tradiÃ§Ãµes (huashu-design, guizang-ppt, open-codesign, multica, awesome-claude-design, Claude Code skills) numa stack de prompts componÃ­vel que Ã© o **produto real** (nÃ£o a UI). Aprender OD bem significa aprender:

1. **Filosofia de design** (anti-AI-slop, junior-designer mode, 5-dim critique, brand-spec extraction)
2. **Engenharia de prompt-stack** (composiÃ§Ã£o de camadas: discovery + identity + DESIGN + SKILL + metadata)
3. **Arquitetura local-first** (daemon, sidecar IPC, BYOK proxy, ACP, agent adapters, multi-CLI dispatch)

**DecisÃµes fechadas com o usuÃ¡rio:**
- **Local:** `/home/nmaldaner/projetos/curso-od/`
- **AudiÃªncia:** hÃ­brida (designer-engineer) â€” Trilha 1 cobre os dois; T2 puxa pro uso; T3 puxa pra arquitetura/extensibilidade
- **Tamanho:** 6 mÃ³dulos por trilha (18 mÃ³dulos no total, 6+ tÃ³picos por mÃ³dulo = 100+ tÃ³picos)
- **Idioma:** PortuguÃªs (BR)
- **Formato:** ARCKHÉ AI (skill `formato-curso`) â€” Tailwind via CDN, dark/light, navegaÃ§Ã£o global, ARCKHÉ AI link, light-mode CSS completo, tÃ³picos numerados em cÃ­rculo, 3 seÃ§Ãµes por tÃ³pico (O que Ã© / Por que aprender / Conceitos-chave)

---

## Arquitetura do Curso

```
/home/nmaldaner/projetos/curso-od/
â”œâ”€â”€ index.html                          â† Landing do curso (pitch + 3 trilhas)
â””â”€â”€ curso/
    â”œâ”€â”€ trilha1-fundamentos/            â† cor emerald (T1)
    â”‚   â”œâ”€â”€ index.html                  â† cards de 6 mÃ³dulos + tÃ³picos expansÃ­veis
    â”‚   â”œâ”€â”€ modulo-1-1.html             â† Por que Open Design existe
    â”‚   â”œâ”€â”€ modulo-1-2.html             â† Arquitetura mental
    â”‚   â”œâ”€â”€ modulo-1-3.html             â† O Stack de Prompts Ã© o Produto
    â”‚   â”œâ”€â”€ modulo-1-4.html             â† Skills (SKILL.md)
    â”‚   â”œâ”€â”€ modulo-1-5.html             â† Design Systems (DESIGN.md)
    â”‚   â””â”€â”€ modulo-1-6.html             â† Junior-Designer Mode
    â”œâ”€â”€ trilha2-exemplos/               â† cor blue (T2)
    â”‚   â”œâ”€â”€ index.html
    â”‚   â”œâ”€â”€ modulo-2-1.html             â† Pitch Deck (guizang-ppt)
    â”‚   â”œâ”€â”€ modulo-2-2.html             â† Landing Page SaaS
    â”‚   â”œâ”€â”€ modulo-2-3.html             â† App Mobile Multi-tela
    â”‚   â”œâ”€â”€ modulo-2-4.html             â† Carrossel Social
    â”‚   â”œâ”€â”€ modulo-2-5.html             â† Dashboard / Tool UI
    â”‚   â””â”€â”€ modulo-2-6.html             â† CrÃ­tica & Tweaks
    â””â”€â”€ trilha3-avancado/               â† cor purple (T3)
        â”œâ”€â”€ index.html
        â”œâ”€â”€ modulo-3-1.html             â† BYOK Proxy & Multi-modelo
        â”œâ”€â”€ modulo-3-2.html             â† Agent Client Protocol (ACP) & adapters
        â”œâ”€â”€ modulo-3-3.html             â† Brand-Spec Extraction AvanÃ§ada
        â”œâ”€â”€ modulo-3-4.html             â† Critique 5-dim como Loop
        â”œâ”€â”€ modulo-3-5.html             â† Criando uma Skill PrÃ³pria
        â””â”€â”€ modulo-3-6.html             â† Daemon, Sidecar IPC & Multi-namespace
```

**Total:** 1 landing + 3 Ã­ndices de trilha + 18 mÃ³dulos = **22 pÃ¡ginas HTML**

---

## Trilha 1 â€” Fundamentos (emerald)

> **Objetivo:** Construir o modelo mental sÃ³lido do OD. Ao final, o aluno entende **por que** o OD existe, **como** ele pensa, e **quais** sÃ£o as peÃ§as que se combinam.

### MÃ³dulo 1.1 Â· Por que Open Design existe

**Resultado de aprendizagem:** O aluno consegue articular o problema que o OD resolve em 30 segundos, e diferenciÃ¡-lo de Claude Design, Figma AI, V0.dev e ferramentas de "AI freestyle".

**TÃ³picos (mÃ­nimo 6):**
1. **O viral do Claude Design (abril/2026)** â€” o que ele provou e o que ele trava
2. **O problema do "AI freestyle"** â€” por que prompts longos nÃ£o bastam
3. **Anti-AI-slop como tese** â€” o que conta como slop (gradiente roxo, emoji icons, mÃ©tricas inventadas...)
4. **Local-first como princÃ­pio** â€” daemon, sem nuvem obrigatÃ³ria, BYOK em toda camada
5. **A CLI que jÃ¡ estÃ¡ no laptop** â€” agentes como motores plugÃ¡veis, nÃ£o como dependÃªncia
6. **Quatro ombros open-source** â€” huashu-design, guizang-ppt, open-codesign, multica (linhagem)
7. **ComparaÃ§Ã£o: Claude Design vs Open CoDesign vs Open Design** â€” eixos de licenÃ§a, deploy, runtime, skill

**Fontes no repo:** `README.md`, `docs/spec.md`, `docs/references.md`

---

### MÃ³dulo 1.2 Â· Arquitetura mental do OD

**Resultado de aprendizagem:** O aluno desenha de cabeÃ§a o data-flow: chat â†’ skill picker â†’ design-system picker â†’ daemon â†’ CLI â†’ `<artifact>` â†’ iframe preview, e sabe onde cada peÃ§a Ã© editÃ¡vel.

**TÃ³picos:**
1. **As 5 peÃ§as que se combinam** â€” chat, skill, design system, agent CLI, iframe preview
2. **As 3 topologias de deploy** â€” A (totalmente local), B (Vercel + tunnel), C (browser-only API direct)
3. **Daemon vs Web vs Desktop** â€” quem Ã© responsÃ¡vel por o quÃª
4. **`<artifact>` parser e srcdoc iframe** â€” o ciclo de render seguro
5. **SQLite local: projetos, conversas, mensagens, abas, templates** â€” `.od/app.sqlite`
6. **ImportaÃ§Ã£o de ZIP do Claude Design** â€” `POST /api/import/claude-design`

**Fontes no repo:** `docs/architecture.md` Â§1-Â§3, `apps/daemon/src/server.ts`, `apps/web/src/artifacts/parser.ts`

---

### MÃ³dulo 1.3 Â· O Stack de Prompts Ã© o Produto

**Resultado de aprendizagem:** O aluno entende que **a UI nÃ£o Ã© o produto** â€” o produto Ã© a stack de prompts componÃ­vel. Sabe ler `system.ts`, `discovery.ts`, `directions.ts` e modificar uma camada sem quebrar as outras.

**TÃ³picos:**
1. **As 6 camadas da stack** â€” discovery + identity charter + DESIGN + SKILL + project metadata + skill side-files + (deck framework)
2. **Por que componÃ­vel** â€” cada camada Ã© um arquivo, cada arquivo Ã© editÃ¡vel
3. **DISCOVERY directives â€” RULES 1, 2, 3** â€” turn 1 form â†’ turn 2 brand branch â†’ TodoWrite
4. **Identity charter (OFFICIAL_DESIGNER_PROMPT)** â€” anti-slop fixo, junior-pass
5. **Pre-flight de side-files** â€” auto-injeÃ§Ã£o de `assets/template.html` + `references/*.md`
6. **Override hierarchy** â€” discovery domina sobre identity; metadata adapta

**Fontes no repo:** `packages/contracts/src/prompts/system.ts`, `packages/contracts/src/prompts/discovery.ts` (263 linhas), `packages/contracts/src/prompts/official-system.ts`

---

### MÃ³dulo 1.4 Â· Skills (SKILL.md) â€” a unidade atÃ´mica

**Resultado de aprendizagem:** O aluno lÃª uma SKILL.md e prevÃª o comportamento do agente. Sabe a diferenÃ§a entre skill base (Claude Code-compatÃ­vel) e skill com extensÃ£o `od:`.

**TÃ³picos:**
1. **ConvenÃ§Ã£o `SKILL.md` do Claude Code** â€” frontmatter mÃ­nimo (name, description, triggers)
2. **Anatomia: `assets/` + `references/`** â€” o que vai em cada um
3. **ExtensÃ£o `od:` no frontmatter** â€” mode, platform, scenario, preview, design_system, default_for, featured
4. **As 31 skills da box** â€” taxonomia (prototype Ã— deck Ã— scenario)
5. **Pre-flight reading enforcement** â€” por que o agente lÃª `template.html` antes de escrever CSS
6. **Promessa de compatibilidade** â€” uma skill OD roda em Claude Code puro, e vice-versa
7. **Onde skills moram** â€” `~/.claude/skills/`, `./skills/`, `./.claude/skills/` (escaneadas no boot)

**Fontes no repo:** `docs/skills-protocol.md` (322 linhas), `skills/web-prototype/SKILL.md`, `skills/guizang-ppt/SKILL.md`, `apps/daemon/src/skills.ts`

---

### MÃ³dulo 1.5 Â· Design Systems (DESIGN.md) â€” o vocabulÃ¡rio visual

**Resultado de aprendizagem:** O aluno escreve um `DESIGN.md` vÃ¡lido para uma marca real, em OKLch, e sabe escolher quando usar um sistema do catÃ¡logo vs. criar um novo.

**TÃ³picos:**
1. **O schema de 9 seÃ§Ãµes** â€” color, typography, spacing, layout, components, motion, voice, brand, anti-patterns
2. **Por que OKLch e nÃ£o HSL/HEX** â€” uniformidade perceptual, Display P3, predictabilidade WCAG
3. **Os 72 sistemas de produto** â€” taxonomia (AI/LLM, dev tools, productivity, fintech, e-commerce, media, automotive)
4. **Tokens compartilhados: `--bg`, `--surface`, `--fg`, `--muted`, `--border`, `--accent`** â€” vÃ­nculo no `:root`
5. **Como o agente lÃª DESIGN.md ao gerar** â€” pruning de seÃ§Ãµes via `design_system.sections`
6. **Importar do upstream** â€” `scripts/sync-design-systems.ts` puxando de `awesome-design-md`
7. **Quando criar um sistema novo** â€” vs. estender um existente

**Fontes no repo:** `design-systems/README.md`, `design-systems/linear-app/DESIGN.md` (exemplo canÃ´nico), `scripts/sync-design-systems.ts`. Externa: [evilmartians.com/chronicles/oklch-in-css](https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl)

---

### MÃ³dulo 1.6 Â· Junior-Designer Mode â€” a filosofia que evita 80% dos retrabalhos

**Resultado de aprendizagem:** O aluno aplica o protocolo de descoberta antes de qualquer pixel: question form â†’ branch de marca â†’ 5 direÃ§Ãµes visuais â†’ TodoWrite â†’ execuÃ§Ã£o â†’ checklist P0 â†’ crÃ­tica 5-dim.

**TÃ³picos:**
1. **A heranÃ§a do `huashu-design`** â€” designer jÃºnior simula sÃªnior batendo perguntas
2. **RULE 1: question form no turn 1** â€” superfÃ­cie, audiÃªncia, tom, contexto de marca, escala
3. **RULE 2 â€” branch de marca** â€” A (escolha direÃ§Ã£o), B (extraÃ§Ã£o de brand-spec), C (improvisar)
4. **As 5 direÃ§Ãµes visuais** â€” Editorial Monocle, Modern Minimal, Tech Utility, Brutalist, Soft Warm
5. **RULE 3: TodoWrite + live updates** â€” plano visÃ­vel, redirecionÃ¡vel
6. **P0/P1/P2 checklist** â€” gate pre-emit
7. **CrÃ­tica 5-dim** â€” Philosophy / Hierarchy / Execution / Specificity / Restraint
8. **"Variations, not the answer"** â€” 2-3 direÃ§Ãµes diferenciadas quando o usuÃ¡rio explora

**Fontes no repo:** `packages/contracts/src/prompts/discovery.ts` (263 linhas â€” leitura obrigatÃ³ria), `packages/contracts/src/prompts/directions.ts` (284 linhas), `skills/critique/SKILL.md`, `skills/tweaks/SKILL.md`. Externa: [github.com/alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)

---

## Trilha 2 â€” Exemplos de Uso (blue)

> **Objetivo:** Para cada formato real (deck, landing, mobile, carrossel, dashboard, crÃ­tica), mostrar o fluxo completo: brief â†’ form â†’ direction â†’ todos â†’ artefato â†’ autocrÃ­tica â†’ export.

### MÃ³dulo 2.1 Â· Pitch Deck com guizang-ppt

**Resultado de aprendizagem:** O aluno gera um pitch deck rodada-seed estilo Monocle/FT em ~10 minutos. Domina theme rhythm, slide counter, escala-fit-tela.

**TÃ³picos:**
1. **Por que o `guizang-ppt-skill` Ã© default para deck** â€” magazine-style web PPT
2. **A estrutura: `assets/template.html` + `references/{themes,layouts,components,checklist}.md`**
3. **WebGL hero backgrounds â€” quando usar e quando evitar**
4. **Theme rhythm: nunca 3+ slides do mesmo tema seguidos**
5. **Slide counter, navegaÃ§Ã£o, persistÃªncia em localStorage**
6. **Export: HTML Ãºnico + PDF (impressÃ£o deck-aware)**
7. **Speaker notes â€” quando incluir e como o agente decide**

**Hands-on:** Brief = "10 slides para apresentar um SaaS de gestÃ£o financeira para investidores anjo brasileiros". Output esperado: HTML rodÃ¡vel, PDF imprimÃ­vel, speaker notes.

**Fontes no repo:** `skills/guizang-ppt/SKILL.md`, `skills/guizang-ppt/assets/template.html`, `skills/guizang-ppt/references/checklist.md`, `templates/deck-framework.html`

---

### MÃ³dulo 2.2 Â· Landing Page SaaS

**Resultado de aprendizagem:** O aluno gera uma landing com hero/features/pricing/CTA usando direÃ§Ã£o visual coerente com a marca.

**TÃ³picos:**
1. **`saas-landing` skill â€” anatomia**
2. **As 8 seÃ§Ãµes da `references/layouts.md`** â€” hero, features, pricing, social proof, testimonials, FAQ, CTA, footer
3. **RÃ­tmo padrÃ£o: hero â†’ 3 features â†’ social proof â†’ pricing â†’ CTA**
4. **One decisive flourish** â€” uma imagem real, um pull-quote, ou uma animaÃ§Ã£o de carga (escolher uma)
5. **Pricing table â€” 3 colunas, "highlight da do meio"**
6. **Trust signals honestos vs. invented metrics** â€” como o agente lida quando nÃ£o tem nÃºmeros reais
7. **Responsividade: viewport, breakpoints, touch targets**

**Hands-on:** Brief = "landing para um curso online de CyberseguranÃ§a para devs". Output: index.html responsivo + pricing/3 planos + FAQ acordeÃ£o.

**Fontes no repo:** `skills/saas-landing/SKILL.md`, `skills/saas-landing/references/layouts.md`

---

### MÃ³dulo 2.3 Â· App Mobile Multi-tela

**Resultado de aprendizagem:** O aluno produz protÃ³tipo mobile pixel-accurate (iPhone 15 Pro Dynamic Island), com 3+ telas usando frames compartilhados.

**TÃ³picos:**
1. **`mobile-app` vs `mobile-onboarding` vs `gamified-app`** â€” quando cada um
2. **Os 5 frames compartilhados em `/frames/`** â€” iphone-15-pro, android-pixel, ipad-pro, macbook, browser-chrome
3. **PadrÃ£o multi-tela com `?screen=â€¦`** â€” gallery `index.html` + `screens/*.html`
4. **Status bar SVGs, Dynamic Island, home indicator** â€” pixel-accurate
5. **44px hit targets, safe-area insets**
6. **Por que NÃƒO redesenhar um celular do zero**
7. **AnimaÃ§Ãµes entre telas (CSS keyframes ou Framer-style)**

**Hands-on:** Brief = "app mobile de meditaÃ§Ã£o â€” splash, onboarding (3 slides), home com cards de prÃ¡ticas, player de Ã¡udio". Output: 5 telas embed em iPhone frame, Ã­ndice gallery.

**Fontes no repo:** `skills/mobile-app/`, `skills/mobile-onboarding/`, `apps/web/public/frames/iphone-15-pro.html`, `assets/frames/*.html`

---

### MÃ³dulo 2.4 Â· Carrossel Social

**Resultado de aprendizagem:** O aluno cria carrossel 1080Ã—1080 de 3-7 cards com narrativa contÃ­nua (nÃ£o cards isolados).

**TÃ³picos:**
1. **`social-carousel` skill â€” quando 1:1 vs 9:16 vs 4:5**
2. **A regra da continuidade visual** â€” headlines que se conectam entre cards
3. **Card 1 (hook), 2-N (proof/story), N (CTA/loop)**
4. **Loop affordance â€” o Ãºltimo card sugerindo voltar ao primeiro**
5. **Tipografia display em cards quadrados** â€” escala mÃ­nima, contraste
6. **Brand mark: posiÃ§Ã£o, tamanho, recorrÃªncia**
7. **Export: PNG por card via Playwright (workflow imkt4 ou puppeteer)**

**Hands-on:** Brief = "carrossel de 5 cards explicando o que Ã© OKLch para designers brasileiros". Output: 5 cards encadeados, headline contÃ­nua, brand mark.

**Fontes no repo:** `skills/social-carousel/SKILL.md`, `skills/social-carousel/assets/template.html`

---

### MÃ³dulo 2.5 Â· Dashboard / Tool UI

**Resultado de aprendizagem:** O aluno gera dashboard denso (KPIs + chart + tabela + sidebar) onde **densidade Ã© feature**, nÃ£o bug.

**TÃ³picos:**
1. **`dashboard` skill â€” premissa de density-first**
2. **Sidebar fixa + canvas central + right rail (opcional)**
3. **Numerais tabulares (mono digits) â€” por que e como**
4. **KPIs: hierarquia visual, sparklines, deltas com sinal**
5. **Tabela com tipografia tabular, hover row, sticky header**
6. **Chart: SVG inline > biblioteca pesada (escolha do agente)**
7. **Sem decoraÃ§Ã£o: shadows, gradients e rounded sÃ£o inimigos aqui**
8. **`dating-web` como caso editorial dentro de dashboard** â€” quando densidade encontra editorial

**Hands-on:** Brief = "dashboard de mÃ©tricas de uma startup B2B SaaS â€” MRR, churn, NPS, top 10 contas". Output: index.html denso, dark mode, real-data feel.

**Fontes no repo:** `skills/dashboard/`, `skills/dating-web/` (case especial)

---

### MÃ³dulo 2.6 Â· CrÃ­tica & Tweaks â€” fechando o loop

**Resultado de aprendizagem:** O aluno usa `critique` skill para auditar artefatos prÃ³prios, e `tweaks` skill para ajustes finos guiados pelo modelo.

**TÃ³picos:**
1. **Quando rodar `critique` skill** â€” depois do primeiro draft, antes do export
2. **As 5 dimensÃµes pontuadas 0-10** â€” Philosophy, Visual Hierarchy, Detail, Functionality, Innovation
3. **Output: relatÃ³rio HTML com radar chart + Keep/Fix/Quick-wins**
4. **`tweaks` skill â€” painel de tweaks emitido pelo modelo**
5. **Quando o modelo decide o que tweakar** â€” sliders por hue, spacing, font-scale, opacity
6. **`POST /api/artifacts/lint` â€” checagem estrutural** (broken `<artifact>`, missing side-files, palette tokens velhos)
7. **IteraÃ§Ã£o: 2 passes Ã© normal, mais que 3 Ã© sinal de brief errado**

**Hands-on:** Pegar um artefato gerado nos mÃ³dulos 2.1-2.5 e rodar `critique`. Aplicar Quick-wins. Re-pontuar.

**Fontes no repo:** `skills/critique/SKILL.md`, `skills/tweaks/SKILL.md`, `apps/daemon/src/server.ts` (`/api/artifacts/lint`)

---

## Trilha 3 â€” TÃ©cnicas AvanÃ§adas (purple)

> **Objetivo:** Power-user e extensibilidade. Ao final, o aluno troca providers, escreve skills prÃ³prias, integra com outros sistemas, e entende a engenharia do daemon.

### MÃ³dulo 3.1 Â· BYOK Proxy & Multi-modelo

**Resultado de aprendizagem:** O aluno troca o motor de design entre Claude Code, Codex, Ollama local, MiMo, DeepSeek, OpenRouter, vLLM auto-hospedado â€” sabendo o trade-off de cada.

**TÃ³picos:**
1. **`POST /api/proxy/stream` â€” anatomia** â€” `{ baseUrl, apiKey, model, messages }` â†’ SSE pass-through
2. **Por que SSRF guard** â€” bloqueio de loopback / link-local / RFC1918
3. **Compatibilidade OpenAI â€” o padrÃ£o de fato** â€” `/v1/chat/completions`
4. **MiMo (Xiaomi), DeepSeek, Groq, OpenRouter â€” preset com `KNOWN_PROVIDERS`**
5. **Ollama local â€” `http://localhost:11434/v1` + qual modelo escolher** (qwen2.5-coder:32b > generalistas para HTML)
6. **Tool_choice: 'none' para MiMo â€” por que (schema malcomportado em geraÃ§Ã£o free-form)**
7. **Quando usar BYOK proxy vs CLI agent â€” trade-off de skills do Claude Code**

**Hands-on:** Trocar de Claude Code para Ollama local na mesma sessÃ£o; comparar qualidade de output do mesmo brief.

**Fontes no repo:** `apps/daemon/src/server.ts` (`/api/proxy/stream`), `apps/web/src/state/config.ts` (`KNOWN_PROVIDERS`), `apps/daemon/src/agents.ts`

---

### MÃ³dulo 3.2 Â· Agent Client Protocol (ACP) & adapters

**Resultado de aprendizagem:** O aluno entende o ACP (JSON-RPC stdio bidirecional, "LSP para coding agents"), reconhece as 6 famÃ­lias de stream format, e adiciona um adapter novo.

**TÃ³picos:**
1. **O que Ã© ACP â€” JSON-RPC 2.0 sobre stdio, bidirecional simÃ©trico** ([agentclientprotocol.com](https://agentclientprotocol.com))
2. **Por que stdio (nÃ£o HTTP)** â€” process isolation, language independence, sem porta
3. **Os 11 CLIs suportados â€” taxonomia por stream format** â€” `claude-stream-json`, `copilot-stream-json`, `json-event-stream` (Codex/Gemini/OpenCode/Cursor), `acp-json-rpc` (Hermes/Kimi/Kiro), `pi-rpc`, `plain` (Qwen)
4. **DetecÃ§Ã£o automÃ¡tica no boot â€” `PATH` scan**
5. **Por-CLI argv builders & promptViaStdin** â€” Windows-friendly fallbacks
6. **`AGENT_DEFS` em `apps/daemon/src/agents.ts` â€” anatomia**
7. **Como adicionar um novo CLI â€” uma entrada + um eventParser**

**Hands-on:** Adicionar um adapter "fake" (mock CLI que responde com texto fixo) ao `AGENT_DEFS` e ver aparecer no picker.

**Fontes no repo:** `apps/daemon/src/agents.ts`, `docs/agent-adapters.md` (279 linhas), `apps/daemon/src/claude-stream.ts`. Externa: [agentclientprotocol.com](https://agentclientprotocol.com), [Kiro ACP docs](https://kiro.dev/docs/cli/acp/)

---

### MÃ³dulo 3.3 Â· Brand-Spec Extraction AvanÃ§ada

**Resultado de aprendizagem:** O aluno extrai um sistema visual de uma URL/screenshot que o cliente forneceu, sem inventar cores. Domina o protocolo de 5 passos.

**TÃ³picos:**
1. **O problema: agente alucinando hex codes**
2. **Os 5 passos do protocolo** â€” Locate Â· Download Â· grep hex Â· Codify Â· Vocalise
3. **Locate: WebFetch em `/brand`, `/press`, `/about`**
4. **Download: CSS, brand-guide PDF, screenshots â€” qualquer artefato**
5. **`grep -E '#[0-9a-fA-F]{3,8}'` no CSS â€” extraÃ§Ã£o mecÃ¢nica**
6. **Codify: `brand-spec.md` com 6 tokens em OKLch + 3 font stacks + 3-5 posture rules**
7. **Vocalise: declarar o sistema em uma frase** â€” "warm cream background, single rust accent at oklch(58% 0.15 35), Newsreader display + system body"
8. **Quando converter HEX existente para OKLch â€” preservar `L` perceptual**

**Hands-on:** Extrair brand-spec de uma URL (ex: stripe.com, vercel.com) usando o protocolo. Comparar com `design-systems/stripe/DESIGN.md` do repo.

**Fontes no repo:** `packages/contracts/src/prompts/discovery.ts` (Branch B), `design-systems/stripe/DESIGN.md`, `design-systems/vercel/DESIGN.md`

---

### MÃ³dulo 3.4 Â· Critique 5-dim como Loop â€” auto-crÃ­tica integrada

**Resultado de aprendizagem:** O aluno entende a crÃ­tica nÃ£o como ferramenta avulsa, mas como **gate pre-emit** rodado pelo agente em todo turn.

**TÃ³picos:**
1. **A diferenÃ§a entre `skills/critique/` (manual) e a crÃ­tica embutida no `discovery.ts`** (automÃ¡tica)
2. **As 5 dimensÃµes â€” definiÃ§Ã£o operacional precisa** â€” Philosophy, Hierarchy, Execution, Specificity, Restraint
3. **Score 0-10 vs. 1-5 â€” quando usar qual escala**
4. **O gate "anything < 3/5 Ã© regressÃ£o"**
5. **Loop de 2 passes como norma**
6. **IntegraÃ§Ã£o com `POST /api/artifacts/lint`** â€” findings reais alimentam a prÃ³xima rodada
7. **Como aumentar/reduzir a barra por skill** â€” `references/checklist.md` por skill (P0 hard gate)
8. **A "anti-AI-slop blacklist" como Specificity check**

**Hands-on:** Configurar uma skill custom com critique mais agressivo (P0 inclui "no rounded cards"). Rodar e ver o agente refazer.

**Fontes no repo:** `packages/contracts/src/prompts/discovery.ts` (RULE 3, Step 8), `skills/critique/SKILL.md`, `skills/critique/references/dimensions.md`

---

### MÃ³dulo 3.5 Â· Criando uma Skill PrÃ³pria

**Resultado de aprendizagem:** O aluno escreve uma skill end-to-end (`SKILL.md` + `assets/template.html` + `references/{layouts,checklist}.md`), instala, e o agente a usa.

**TÃ³picos:**
1. **Quando criar uma skill nova vs. estender uma existente**
2. **O template de pasta** â€” `<skill-name>/{SKILL.md, assets/, references/}`
3. **Frontmatter passo a passo** â€” name, description, triggers (com palavras-chave em vÃ¡rios idiomas), `od:` extensions
4. **`assets/template.html` â€” boas prÃ¡ticas de seed** â€” tokens em `:root`, comentÃ¡rios por seÃ§Ã£o
5. **`references/layouts.md` â€” por que paste-ready importa**
6. **`references/checklist.md` â€” escrevendo P0 que vale a pena**
7. **`example_prompt` no frontmatter â€” UX do picker**
8. **Onde instalar para testar â€” `~/.claude/skills/<nome>/`**
9. **Restart do daemon e apariÃ§Ã£o no picker**
10. **Submeter ao upstream open-design (PR pattern)**

**Hands-on:** Criar uma skill `landing-curso` especÃ­fica para landings de cursos online no estilo ARCKHÉ. Tornar default para cenÃ¡rio "education". Testar.

**Fontes no repo:** `docs/skills-protocol.md`, `skills/web-prototype/` (template referÃªncia), `skills/dating-web/` (case complexo). Externa: [Claude Code Skills convention](https://docs.anthropic.com/en/docs/claude-code/skills)

---

### MÃ³dulo 3.6 Â· Daemon, Sidecar IPC & Multi-namespace

**Resultado de aprendizagem:** O aluno entende a engenharia do daemon, opera mÃºltiplos namespaces em paralelo (Playwright + dev + projetos reais), e debuga via inspect tools.

**TÃ³picos:**
1. **`pnpm tools-dev` â€” o Ãºnico entrypoint de lifecycle** â€” start/stop/run/status/logs/inspect/check
2. **Stamps tipados de 5 campos** â€” `app Â· mode Â· namespace Â· ipc Â· source`
3. **Sidecar IPC em `/tmp/open-design/ipc/<namespace>/<app>.sock`** â€” STATUS, EVAL, SCREENSHOT, CONSOLE, CLICK, SHUTDOWN
4. **`OD_DATA_DIR` e `--namespace` â€” isolamento de Ã¡rvore `.od/`**
5. **Por que namespaces â€” Playwright, beta, projetos reais sem colisÃ£o de SQLite**
6. **`tools-dev inspect desktop screenshot` â€” automaÃ§Ã£o E2E sem harness prÃ³prio**
7. **`apps/desktop` Electron shell â€” discovery de URL via IPC, sem adivinhar porta**
8. **`packages/sidecar-proto` vs `packages/sidecar` vs `packages/platform` â€” separaÃ§Ã£o genÃ©rico/especÃ­fico**
9. **Logs estruturados em `.tmp/tools-dev/<namespace>/logs/`**
10. **Debug: `pnpm tools-dev logs --namespace <name> --json`**

**Hands-on:** Rodar 2 namespaces em paralelo (`default` + `experiments`), com SQLite isolada cada um. Tirar screenshot do desktop em cada um.

**Fontes no repo:** `tools/dev/`, `apps/desktop/src/main/`, `packages/sidecar-proto/`, `packages/sidecar/`, `apps/AGENTS.md`, `tools/AGENTS.md`

---

## Estrutura por PÃ¡gina (formato ARCKHÉ AI)

### Landing (`index.html`)
- Hero com pitch do curso (1 frase + 3 bullets)
- 3 cards de trilha (cores emerald/blue/purple), cada um clicÃ¡vel
- SeÃ§Ã£o "Para quem Ã©" (designers, engineers, hÃ­bridos)
- SeÃ§Ã£o "PrÃ©-requisitos" (curiosidade + qualquer terminal)
- Footer com link ARCKHÉ AI e GitHub do open-design

### Index de cada trilha (`trilhaN/index.html`)
- Header com nome da trilha + progresso visual
- 6 cards de mÃ³dulo, cada um com:
  - TÃ­tulo numerado (1.1, 1.2, ...)
  - Resumo em 1 linha
  - Lista expansÃ­vel de tÃ³picos (mÃ­nimo 6 por mÃ³dulo)
  - BotÃ£o **"Ver Completo"** apontando para `modulo-N-N.html`
- Light mode CSS completo (obrigatÃ³rio)

### PÃ¡gina de mÃ³dulo (`modulo-N-N.html`)
- TÃ­tulo `text-2xl font-bold`
- Resultado de aprendizagem (callout)
- 6+ tÃ³picos expansÃ­veis, cada um com 3 seÃ§Ãµes:
  - **O que Ã©** (definiÃ§Ã£o clara)
  - **Por que aprender** (justificativa)
  - **Conceitos-chave** (lista bulletada)
- Bloco "Hands-on" (quando aplicÃ¡vel) â€” comando real para rodar
- Bloco "Fontes" (paths no repo + URLs externas)
- BotÃµes `justify-start`, ARCKHÉ AI link com `text-sky-400`
- Number-circle indicator nos tÃ³picos (NUNCA setas)

---

## VerificaÃ§Ã£o (como testar end-to-end)

1. **Compliance ARCKHÉ AI** â€” rodar a skill `revisar-curso` em cada pÃ¡gina gerada. Cada item do checklist deve passar.
2. **Open Browser Test** â€” abrir `curso-od/index.html` localmente:
   - Theme toggle funciona em todas as pÃ¡ginas
   - Cores corretas por trilha (emerald/blue/purple)
   - Light mode CSS completo (sem gradientes em fundo claro)
   - ARCKHÉ AI link presente em todas
3. **NavegaÃ§Ã£o** â€” clicar em qualquer card de trilha â†’ ver index â†’ clicar em qualquer mÃ³dulo â†’ ver pÃ¡gina completa â†’ voltar
4. **TÃ³picos** â€” todo mÃ³dulo tem **mÃ­nimo 6 tÃ³picos**, cada um com **3 seÃ§Ãµes** (O que Ã© / Por que / Conceitos-chave)
5. **Hands-on** â€” comandos sugeridos rodam de fato (testar 1-2 por trilha)
6. **Fontes** â€” todos os paths citados existem no repo OD; todas as URLs externas resolvem

---

## Arquivos crÃ­ticos do OD a referenciar (jÃ¡ mapeados)

| Caminho | Usado em |
|---|---|
| `packages/contracts/src/prompts/discovery.ts` (263L) | M 1.3, 1.6, 3.4 |
| `packages/contracts/src/prompts/directions.ts` (284L) | M 1.6 |
| `packages/contracts/src/prompts/system.ts` (334L) | M 1.3 |
| `packages/contracts/src/prompts/official-system.ts` (118L) | M 1.3 |
| `packages/contracts/src/prompts/deck-framework.ts` (374L) | M 2.1 |
| `apps/daemon/src/server.ts` | M 1.2, 2.6, 3.1 |
| `apps/daemon/src/agents.ts` | M 3.2 |
| `apps/daemon/src/skills.ts` | M 1.4 |
| `apps/daemon/src/claude-stream.ts` | M 3.2 |
| `apps/web/src/artifacts/parser.ts` | M 1.2 |
| `apps/web/src/state/config.ts` (`KNOWN_PROVIDERS`) | M 3.1 |
| `apps/web/src/components/SettingsDialog.tsx` | M 3.1 |
| `docs/architecture.md` (339L) | M 1.2, 3.6 |
| `docs/skills-protocol.md` (322L) | M 1.4, 3.5 |
| `docs/agent-adapters.md` (279L) | M 3.2 |
| `docs/modes.md` (273L) | M 1.4 |
| `docs/spec.md`, `docs/references.md` | M 1.1 |
| `skills/web-prototype/SKILL.md` | M 1.4, 2.2 |
| `skills/guizang-ppt/SKILL.md` + assets | M 2.1 |
| `skills/mobile-app/`, `skills/mobile-onboarding/` | M 2.3 |
| `skills/social-carousel/` | M 2.4 |
| `skills/dashboard/`, `skills/dating-web/` | M 2.5 |
| `skills/critique/`, `skills/tweaks/` | M 2.6, 3.4 |
| `tools/dev/`, `apps/desktop/src/main/` | M 3.6 |
| `packages/sidecar-proto/`, `packages/sidecar/` | M 3.6 |
| `assets/frames/*.html` | M 2.3 |

---

## ReferÃªncias externas (jÃ¡ validadas via WebSearch)

- [Anthropic Claude Design (techcrunch, 2026-04-17)](https://techcrunch.com/2026/04/17/anthropic-launches-claude-design-a-new-product-for-creating-quick-visuals/) â€” M 1.1
- [Anthropic news: Introducing Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs) â€” M 1.1
- [github.com/alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) â€” M 1.6
- [github.com/op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) â€” M 2.1
- [github.com/OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) â€” M 1.1
- [github.com/multica-ai/multica](https://github.com/multica-ai/multica) â€” M 1.1
- [agentclientprotocol.com](https://agentclientprotocol.com) â€” M 3.2
- [github.com/agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) â€” M 3.2
- [evilmartians.com â€” OKLCH in CSS: why we moved from RGB and HSL](https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl) â€” M 1.5, 3.3
- [docs.anthropic.com â€” Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills) â€” M 1.4, 3.5
- [github.com/farion1231/cc-switch](https://github.com/farion1231/cc-switch) â€” M 3.1

---

## Plano de execuÃ§Ã£o (fases)

**Fase A â€” Esqueleto (sessÃ£o 1, ~2h)**
1. `mkdir /home/nmaldaner/projetos/curso-od/curso/{trilha1-fundamentos,trilha2-exemplos,trilha3-avancado}`
2. Carregar skill `formato-curso` e ler `MASTER_COMPLETO.md`
3. Criar `index.html` (landing) â€” pitch + 3 cards de trilha + footer
4. Criar 3 `trilhaN/index.html` (cards de mÃ³dulo + tÃ³picos expansÃ­veis), respeitando cor por trilha
5. Validar com skill `revisar-curso` o esqueleto

**Fase B â€” Trilha 1 conteÃºdo (sessÃ£o 2, ~3h)**
- Escrever 6 mÃ³dulos da Trilha 1, lendo material-fonte do repo OD para cada
- Cada mÃ³dulo: 6+ tÃ³picos, 3 seÃ§Ãµes por tÃ³pico, 1 hands-on quando aplicÃ¡vel
- Auditar com `revisar-curso`

**Fase C â€” Trilha 2 conteÃºdo (sessÃ£o 3, ~3h)**
- 6 mÃ³dulos da Trilha 2 â€” uso prÃ¡tico
- Hands-on em todos (formatos diferentes)

**Fase D â€” Trilha 3 conteÃºdo (sessÃ£o 4, ~3-4h)**
- 6 mÃ³dulos da Trilha 3 â€” avanÃ§ado
- Hands-on em todos (BYOK switch, ACP adapter, brand-spec, custom skill, namespace duplo)

**Fase E â€” Polish (sessÃ£o 5, ~1-2h)**
- Revisar consistÃªncia cross-modules (terminologia, nomenclatura)
- Light mode em todas as pÃ¡ginas
- Validar links entre pÃ¡ginas
- Rodar `revisar-curso` final

**EsforÃ§o total estimado:** 12-15 horas distribuÃ­das em 5 sessÃµes.

---

## MÃ©tricas de qualidade do curso (nÃ£o negociÃ¡veis)

| MÃ©trica | Alvo |
|---|---|
| PÃ¡ginas HTML criadas | 22 (1 landing + 3 trilha-index + 18 mÃ³dulos) |
| TÃ³picos por mÃ³dulo | â‰¥ 6 |
| SeÃ§Ãµes por tÃ³pico | exatamente 3 (O que Ã© / Por que / Conceitos-chave) |
| Hands-on por trilha | â‰¥ 4 mÃ³dulos com hands-on real |
| Links externos validados | 100% (jÃ¡ validados via WebSearch) |
| Paths no repo OD validados | 100% (jÃ¡ mapeados via Bash + Read) |
| PÃ¡ginas sem light-mode CSS | 0 |
| PÃ¡ginas sem ARCKHÉ AI link | 0 |
| BotÃµes `justify-center` (errado) | 0 â€” sempre `justify-start` |
| Indicadores â–¶ (errado) | 0 â€” sempre nÃºmero em cÃ­rculo |
