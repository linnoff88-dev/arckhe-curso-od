# Curso Open Design ê¢â¬â 3 Trilhas (formato ARCKHê AI)

## Contexto

Open Design (OD) êÂ© a alternativa open-source ao [Claude Design][cd] da Anthropic ê¢â¬â um produto que viralizou em abril/2026 ao mostrar que LLMs podiam parar de escrever prosa e comeêÂ§ar a entregar artefatos de design HTML rodêÂ¡veis. Mas o Claude Design êÂ© fechado, pago, na nuvem, preso ao Anthropic. O OD êÂ© local-first, BYOK em todas as camadas, e usa **a CLI de agente que jêÂ¡ estêÂ¡ no laptop do usuêÂ¡rio** (Claude Code, Codex, Cursor, Gemini, etc.) como motor de design ê¢â¬â conduzida por **31 skills componêÂ­veis** (`SKILL.md`) e **72 design systems** (`DESIGN.md`).

O usuêÂ¡rio pediu um curso profundo sobre OD em **3 trilhas** (Fundamentos êÂ· Exemplos de Uso êÂ· TêÂ©cnicas AvanêÂ§adas), seguindo o formato ARCKHê AI que ele jêÂ¡ usa em outros cursos. O curso precisa ser conteêÂºdo denso de verdade ê¢â¬â nêÂ£o panorama superficial ê¢â¬â porque o OD nêÂ£o êÂ© um produto raso: ele empilha 6+ tradiêÂ§êÂµes (huashu-design, guizang-ppt, open-codesign, multica, awesome-claude-design, Claude Code skills) numa stack de prompts componêÂ­vel que êÂ© o **produto real** (nêÂ£o a UI). Aprender OD bem significa aprender:

1. **Filosofia de design** (anti-AI-slop, junior-designer mode, 5-dim critique, brand-spec extraction)
2. **Engenharia de prompt-stack** (composiêÂ§êÂ£o de camadas: discovery + identity + DESIGN + SKILL + metadata)
3. **Arquitetura local-first** (daemon, sidecar IPC, BYOK proxy, ACP, agent adapters, multi-CLI dispatch)

**DecisêÂµes fechadas com o usuêÂ¡rio:**
- **Local:** `/home/nmaldaner/projetos/arckhe-curso-od/`
- **AudiêÂªncia:** hêÂ­brida (designer-engineer) ê¢â¬â Trilha 1 cobre os dois; T2 puxa pro uso; T3 puxa pra arquitetura/extensibilidade
- **Tamanho:** 6 mêÂ³dulos por trilha (18 mêÂ³dulos no total, 6+ têÂ³picos por mêÂ³dulo = 100+ têÂ³picos)
- **Idioma:** PortuguêÂªs (BR)
- **Formato:** ARCKHê AI (skill `formato-curso`) ê¢â¬â Tailwind via CDN, dark/light, navegaêÂ§êÂ£o global, ARCKHê AI link, light-mode CSS completo, têÂ³picos numerados em cêÂ­rculo, 3 seêÂ§êÂµes por têÂ³pico (O que êÂ© / Por que aprender / Conceitos-chave)

---

## Arquitetura do Curso

```
/home/nmaldaner/projetos/arckhe-curso-od/
ê¢âÅê¢ââ¬ê¢ââ¬ index.html                          ê¢â Â Landing do curso (pitch + 3 trilhas)
ê¢ââê¢ââ¬ê¢ââ¬ curso/
    ê¢âÅê¢ââ¬ê¢ââ¬ trilha1-fundamentos/            ê¢â Â cor emerald (T1)
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ index.html                  ê¢â Â cards de 6 mêÂ³dulos + têÂ³picos expansêÂ­veis
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-1-1.html             ê¢â Â Por que Open Design existe
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-1-2.html             ê¢â Â Arquitetura mental
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-1-3.html             ê¢â Â O Stack de Prompts êÂ© o Produto
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-1-4.html             ê¢â Â Skills (SKILL.md)
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-1-5.html             ê¢â Â Design Systems (DESIGN.md)
    ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ modulo-1-6.html             ê¢â Â Junior-Designer Mode
    ê¢âÅê¢ââ¬ê¢ââ¬ trilha2-exemplos/               ê¢â Â cor blue (T2)
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ index.html
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-2-1.html             ê¢â Â Pitch Deck (guizang-ppt)
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-2-2.html             ê¢â Â Landing Page SaaS
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-2-3.html             ê¢â Â App Mobile Multi-tela
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-2-4.html             ê¢â Â Carrossel Social
    ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo-2-5.html             ê¢â Â Dashboard / Tool UI
    ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ modulo-2-6.html             ê¢â Â CrêÂ­tica & Tweaks
    ê¢ââê¢ââ¬ê¢ââ¬ trilha3-avancado/               ê¢â Â cor purple (T3)
        ê¢âÅê¢ââ¬ê¢ââ¬ index.html
        ê¢âÅê¢ââ¬ê¢ââ¬ modulo-3-1.html             ê¢â Â BYOK Proxy & Multi-modelo
        ê¢âÅê¢ââ¬ê¢ââ¬ modulo-3-2.html             ê¢â Â Agent Client Protocol (ACP) & adapters
        ê¢âÅê¢ââ¬ê¢ââ¬ modulo-3-3.html             ê¢â Â Brand-Spec Extraction AvanêÂ§ada
        ê¢âÅê¢ââ¬ê¢ââ¬ modulo-3-4.html             ê¢â Â Critique 5-dim como Loop
        ê¢âÅê¢ââ¬ê¢ââ¬ modulo-3-5.html             ê¢â Â Criando uma Skill PrêÂ³pria
        ê¢ââê¢ââ¬ê¢ââ¬ modulo-3-6.html             ê¢â Â Daemon, Sidecar IPC & Multi-namespace
```

**Total:** 1 landing + 3 êÂ­ndices de trilha + 18 mêÂ³dulos = **22 pêÂ¡ginas HTML**

---

## Trilha 1 ê¢â¬â Fundamentos (emerald)

> **Objetivo:** Construir o modelo mental sêÂ³lido do OD. Ao final, o aluno entende **por que** o OD existe, **como** ele pensa, e **quais** sêÂ£o as peêÂ§as que se combinam.

### MêÂ³dulo 1.1 êÂ· Por que Open Design existe

**Resultado de aprendizagem:** O aluno consegue articular o problema que o OD resolve em 30 segundos, e diferenciêÂ¡-lo de Claude Design, Figma AI, V0.dev e ferramentas de "AI freestyle".

**TêÂ³picos (mêÂ­nimo 6):**
1. **O viral do Claude Design (abril/2026)** ê¢â¬â o que ele provou e o que ele trava
2. **O problema do "AI freestyle"** ê¢â¬â por que prompts longos nêÂ£o bastam
3. **Anti-AI-slop como tese** ê¢â¬â o que conta como slop (gradiente roxo, emoji icons, mêÂ©tricas inventadas...)
4. **Local-first como princêÂ­pio** ê¢â¬â daemon, sem nuvem obrigatêÂ³ria, BYOK em toda camada
5. **A CLI que jêÂ¡ estêÂ¡ no laptop** ê¢â¬â agentes como motores plugêÂ¡veis, nêÂ£o como dependêÂªncia
6. **Quatro ombros open-source** ê¢â¬â huashu-design, guizang-ppt, open-codesign, multica (linhagem)
7. **ComparaêÂ§êÂ£o: Claude Design vs Open CoDesign vs Open Design** ê¢â¬â eixos de licenêÂ§a, deploy, runtime, skill

**Fontes no repo:** `README.md`, `docs/spec.md`, `docs/references.md`

---

### MêÂ³dulo 1.2 êÂ· Arquitetura mental do OD

**Resultado de aprendizagem:** O aluno desenha de cabeêÂ§a o data-flow: chat ê¢â â skill picker ê¢â â design-system picker ê¢â â daemon ê¢â â CLI ê¢â â `<artifact>` ê¢â â iframe preview, e sabe onde cada peêÂ§a êÂ© editêÂ¡vel.

**TêÂ³picos:**
1. **As 5 peêÂ§as que se combinam** ê¢â¬â chat, skill, design system, agent CLI, iframe preview
2. **As 3 topologias de deploy** ê¢â¬â A (totalmente local), B (Vercel + tunnel), C (browser-only API direct)
3. **Daemon vs Web vs Desktop** ê¢â¬â quem êÂ© responsêÂ¡vel por o quêÂª
4. **`<artifact>` parser e srcdoc iframe** ê¢â¬â o ciclo de render seguro
5. **SQLite local: projetos, conversas, mensagens, abas, templates** ê¢â¬â `.od/app.sqlite`
6. **ImportaêÂ§êÂ£o de ZIP do Claude Design** ê¢â¬â `POST /api/import/claude-design`

**Fontes no repo:** `docs/architecture.md` êÂ§1-êÂ§3, `apps/daemon/src/server.ts`, `apps/web/src/artifacts/parser.ts`

---

### MêÂ³dulo 1.3 êÂ· O Stack de Prompts êÂ© o Produto

**Resultado de aprendizagem:** O aluno entende que **a UI nêÂ£o êÂ© o produto** ê¢â¬â o produto êÂ© a stack de prompts componêÂ­vel. Sabe ler `system.ts`, `discovery.ts`, `directions.ts` e modificar uma camada sem quebrar as outras.

**TêÂ³picos:**
1. **As 6 camadas da stack** ê¢â¬â discovery + identity charter + DESIGN + SKILL + project metadata + skill side-files + (deck framework)
2. **Por que componêÂ­vel** ê¢â¬â cada camada êÂ© um arquivo, cada arquivo êÂ© editêÂ¡vel
3. **DISCOVERY directives ê¢â¬â RULES 1, 2, 3** ê¢â¬â turn 1 form ê¢â â turn 2 brand branch ê¢â â TodoWrite
4. **Identity charter (OFFICIAL_DESIGNER_PROMPT)** ê¢â¬â anti-slop fixo, junior-pass
5. **Pre-flight de side-files** ê¢â¬â auto-injeêÂ§êÂ£o de `assets/template.html` + `references/*.md`
6. **Override hierarchy** ê¢â¬â discovery domina sobre identity; metadata adapta

**Fontes no repo:** `packages/contracts/src/prompts/system.ts`, `packages/contracts/src/prompts/discovery.ts` (263 linhas), `packages/contracts/src/prompts/official-system.ts`

---

### MêÂ³dulo 1.4 êÂ· Skills (SKILL.md) ê¢â¬â a unidade atêÂ´mica

**Resultado de aprendizagem:** O aluno lêÂª uma SKILL.md e prevêÂª o comportamento do agente. Sabe a diferenêÂ§a entre skill base (Claude Code-compatêÂ­vel) e skill com extensêÂ£o `od:`.

**TêÂ³picos:**
1. **ConvenêÂ§êÂ£o `SKILL.md` do Claude Code** ê¢â¬â frontmatter mêÂ­nimo (name, description, triggers)
2. **Anatomia: `assets/` + `references/`** ê¢â¬â o que vai em cada um
3. **ExtensêÂ£o `od:` no frontmatter** ê¢â¬â mode, platform, scenario, preview, design_system, default_for, featured
4. **As 31 skills da box** ê¢â¬â taxonomia (prototype êâ deck êâ scenario)
5. **Pre-flight reading enforcement** ê¢â¬â por que o agente lêÂª `template.html` antes de escrever CSS
6. **Promessa de compatibilidade** ê¢â¬â uma skill OD roda em Claude Code puro, e vice-versa
7. **Onde skills moram** ê¢â¬â `~/.claude/skills/`, `./skills/`, `./.claude/skills/` (escaneadas no boot)

**Fontes no repo:** `docs/skills-protocol.md` (322 linhas), `skills/web-prototype/SKILL.md`, `skills/guizang-ppt/SKILL.md`, `apps/daemon/src/skills.ts`

---

### MêÂ³dulo 1.5 êÂ· Design Systems (DESIGN.md) ê¢â¬â o vocabulêÂ¡rio visual

**Resultado de aprendizagem:** O aluno escreve um `DESIGN.md` vêÂ¡lido para uma marca real, em OKLch, e sabe escolher quando usar um sistema do catêÂ¡logo vs. criar um novo.

**TêÂ³picos:**
1. **O schema de 9 seêÂ§êÂµes** ê¢â¬â color, typography, spacing, layout, components, motion, voice, brand, anti-patterns
2. **Por que OKLch e nêÂ£o HSL/HEX** ê¢â¬â uniformidade perceptual, Display P3, predictabilidade WCAG
3. **Os 72 sistemas de produto** ê¢â¬â taxonomia (AI/LLM, dev tools, productivity, fintech, e-commerce, media, automotive)
4. **Tokens compartilhados: `--bg`, `--surface`, `--fg`, `--muted`, `--border`, `--accent`** ê¢â¬â vêÂ­nculo no `:root`
5. **Como o agente lêÂª DESIGN.md ao gerar** ê¢â¬â pruning de seêÂ§êÂµes via `design_system.sections`
6. **Importar do upstream** ê¢â¬â `scripts/sync-design-systems.ts` puxando de `awesome-design-md`
7. **Quando criar um sistema novo** ê¢â¬â vs. estender um existente

**Fontes no repo:** `design-systems/README.md`, `design-systems/linear-app/DESIGN.md` (exemplo canêÂ´nico), `scripts/sync-design-systems.ts`. Externa: [evilmartians.com/chronicles/oklch-in-css](https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl)

---

### MêÂ³dulo 1.6 êÂ· Junior-Designer Mode ê¢â¬â a filosofia que evita 80% dos retrabalhos

**Resultado de aprendizagem:** O aluno aplica o protocolo de descoberta antes de qualquer pixel: question form ê¢â â branch de marca ê¢â â 5 direêÂ§êÂµes visuais ê¢â â TodoWrite ê¢â â execuêÂ§êÂ£o ê¢â â checklist P0 ê¢â â crêÂ­tica 5-dim.

**TêÂ³picos:**
1. **A heranêÂ§a do `huashu-design`** ê¢â¬â designer jêÂºnior simula sêÂªnior batendo perguntas
2. **RULE 1: question form no turn 1** ê¢â¬â superfêÂ­cie, audiêÂªncia, tom, contexto de marca, escala
3. **RULE 2 ê¢â¬â branch de marca** ê¢â¬â A (escolha direêÂ§êÂ£o), B (extraêÂ§êÂ£o de brand-spec), C (improvisar)
4. **As 5 direêÂ§êÂµes visuais** ê¢â¬â Editorial Monocle, Modern Minimal, Tech Utility, Brutalist, Soft Warm
5. **RULE 3: TodoWrite + live updates** ê¢â¬â plano visêÂ­vel, redirecionêÂ¡vel
6. **P0/P1/P2 checklist** ê¢â¬â gate pre-emit
7. **CrêÂ­tica 5-dim** ê¢â¬â Philosophy / Hierarchy / Execution / Specificity / Restraint
8. **"Variations, not the answer"** ê¢â¬â 2-3 direêÂ§êÂµes diferenciadas quando o usuêÂ¡rio explora

**Fontes no repo:** `packages/contracts/src/prompts/discovery.ts` (263 linhas ê¢â¬â leitura obrigatêÂ³ria), `packages/contracts/src/prompts/directions.ts` (284 linhas), `skills/critique/SKILL.md`, `skills/tweaks/SKILL.md`. Externa: [github.com/alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)

---

## Trilha 2 ê¢â¬â Exemplos de Uso (blue)

> **Objetivo:** Para cada formato real (deck, landing, mobile, carrossel, dashboard, crêÂ­tica), mostrar o fluxo completo: brief ê¢â â form ê¢â â direction ê¢â â todos ê¢â â artefato ê¢â â autocrêÂ­tica ê¢â â export.

### MêÂ³dulo 2.1 êÂ· Pitch Deck com guizang-ppt

**Resultado de aprendizagem:** O aluno gera um pitch deck rodada-seed estilo Monocle/FT em ~10 minutos. Domina theme rhythm, slide counter, escala-fit-tela.

**TêÂ³picos:**
1. **Por que o `guizang-ppt-skill` êÂ© default para deck** ê¢â¬â magazine-style web PPT
2. **A estrutura: `assets/template.html` + `references/{themes,layouts,components,checklist}.md`**
3. **WebGL hero backgrounds ê¢â¬â quando usar e quando evitar**
4. **Theme rhythm: nunca 3+ slides do mesmo tema seguidos**
5. **Slide counter, navegaêÂ§êÂ£o, persistêÂªncia em localStorage**
6. **Export: HTML êÂºnico + PDF (impressêÂ£o deck-aware)**
7. **Speaker notes ê¢â¬â quando incluir e como o agente decide**

**Hands-on:** Brief = "10 slides para apresentar um SaaS de gestêÂ£o financeira para investidores anjo brasileiros". Output esperado: HTML rodêÂ¡vel, PDF imprimêÂ­vel, speaker notes.

**Fontes no repo:** `skills/guizang-ppt/SKILL.md`, `skills/guizang-ppt/assets/template.html`, `skills/guizang-ppt/references/checklist.md`, `templates/deck-framework.html`

---

### MêÂ³dulo 2.2 êÂ· Landing Page SaaS

**Resultado de aprendizagem:** O aluno gera uma landing com hero/features/pricing/CTA usando direêÂ§êÂ£o visual coerente com a marca.

**TêÂ³picos:**
1. **`saas-landing` skill ê¢â¬â anatomia**
2. **As 8 seêÂ§êÂµes da `references/layouts.md`** ê¢â¬â hero, features, pricing, social proof, testimonials, FAQ, CTA, footer
3. **RêÂ­tmo padrêÂ£o: hero ê¢â â 3 features ê¢â â social proof ê¢â â pricing ê¢â â CTA**
4. **One decisive flourish** ê¢â¬â uma imagem real, um pull-quote, ou uma animaêÂ§êÂ£o de carga (escolher uma)
5. **Pricing table ê¢â¬â 3 colunas, "highlight da do meio"**
6. **Trust signals honestos vs. invented metrics** ê¢â¬â como o agente lida quando nêÂ£o tem nêÂºmeros reais
7. **Responsividade: viewport, breakpoints, touch targets**

**Hands-on:** Brief = "landing para um curso online de CyberseguranêÂ§a para devs". Output: index.html responsivo + pricing/3 planos + FAQ acordeêÂ£o.

**Fontes no repo:** `skills/saas-landing/SKILL.md`, `skills/saas-landing/references/layouts.md`

---

### MêÂ³dulo 2.3 êÂ· App Mobile Multi-tela

**Resultado de aprendizagem:** O aluno produz protêÂ³tipo mobile pixel-accurate (iPhone 15 Pro Dynamic Island), com 3+ telas usando frames compartilhados.

**TêÂ³picos:**
1. **`mobile-app` vs `mobile-onboarding` vs `gamified-app`** ê¢â¬â quando cada um
2. **Os 5 frames compartilhados em `/frames/`** ê¢â¬â iphone-15-pro, android-pixel, ipad-pro, macbook, browser-chrome
3. **PadrêÂ£o multi-tela com `?screen=ê¢â¬Â¦`** ê¢â¬â gallery `index.html` + `screens/*.html`
4. **Status bar SVGs, Dynamic Island, home indicator** ê¢â¬â pixel-accurate
5. **44px hit targets, safe-area insets**
6. **Por que NêÆO redesenhar um celular do zero**
7. **AnimaêÂ§êÂµes entre telas (CSS keyframes ou Framer-style)**

**Hands-on:** Brief = "app mobile de meditaêÂ§êÂ£o ê¢â¬â splash, onboarding (3 slides), home com cards de prêÂ¡ticas, player de êÂ¡udio". Output: 5 telas embed em iPhone frame, êÂ­ndice gallery.

**Fontes no repo:** `skills/mobile-app/`, `skills/mobile-onboarding/`, `apps/web/public/frames/iphone-15-pro.html`, `assets/frames/*.html`

---

### MêÂ³dulo 2.4 êÂ· Carrossel Social

**Resultado de aprendizagem:** O aluno cria carrossel 1080êâ1080 de 3-7 cards com narrativa contêÂ­nua (nêÂ£o cards isolados).

**TêÂ³picos:**
1. **`social-carousel` skill ê¢â¬â quando 1:1 vs 9:16 vs 4:5**
2. **A regra da continuidade visual** ê¢â¬â headlines que se conectam entre cards
3. **Card 1 (hook), 2-N (proof/story), N (CTA/loop)**
4. **Loop affordance ê¢â¬â o êÂºltimo card sugerindo voltar ao primeiro**
5. **Tipografia display em cards quadrados** ê¢â¬â escala mêÂ­nima, contraste
6. **Brand mark: posiêÂ§êÂ£o, tamanho, recorrêÂªncia**
7. **Export: PNG por card via Playwright (workflow imkt4 ou puppeteer)**

**Hands-on:** Brief = "carrossel de 5 cards explicando o que êÂ© OKLch para designers brasileiros". Output: 5 cards encadeados, headline contêÂ­nua, brand mark.

**Fontes no repo:** `skills/social-carousel/SKILL.md`, `skills/social-carousel/assets/template.html`

---

### MêÂ³dulo 2.5 êÂ· Dashboard / Tool UI

**Resultado de aprendizagem:** O aluno gera dashboard denso (KPIs + chart + tabela + sidebar) onde **densidade êÂ© feature**, nêÂ£o bug.

**TêÂ³picos:**
1. **`dashboard` skill ê¢â¬â premissa de density-first**
2. **Sidebar fixa + canvas central + right rail (opcional)**
3. **Numerais tabulares (mono digits) ê¢â¬â por que e como**
4. **KPIs: hierarquia visual, sparklines, deltas com sinal**
5. **Tabela com tipografia tabular, hover row, sticky header**
6. **Chart: SVG inline > biblioteca pesada (escolha do agente)**
7. **Sem decoraêÂ§êÂ£o: shadows, gradients e rounded sêÂ£o inimigos aqui**
8. **`dating-web` como caso editorial dentro de dashboard** ê¢â¬â quando densidade encontra editorial

**Hands-on:** Brief = "dashboard de mêÂ©tricas de uma startup B2B SaaS ê¢â¬â MRR, churn, NPS, top 10 contas". Output: index.html denso, dark mode, real-data feel.

**Fontes no repo:** `skills/dashboard/`, `skills/dating-web/` (case especial)

---

### MêÂ³dulo 2.6 êÂ· CrêÂ­tica & Tweaks ê¢â¬â fechando o loop

**Resultado de aprendizagem:** O aluno usa `critique` skill para auditar artefatos prêÂ³prios, e `tweaks` skill para ajustes finos guiados pelo modelo.

**TêÂ³picos:**
1. **Quando rodar `critique` skill** ê¢â¬â depois do primeiro draft, antes do export
2. **As 5 dimensêÂµes pontuadas 0-10** ê¢â¬â Philosophy, Visual Hierarchy, Detail, Functionality, Innovation
3. **Output: relatêÂ³rio HTML com radar chart + Keep/Fix/Quick-wins**
4. **`tweaks` skill ê¢â¬â painel de tweaks emitido pelo modelo**
5. **Quando o modelo decide o que tweakar** ê¢â¬â sliders por hue, spacing, font-scale, opacity
6. **`POST /api/artifacts/lint` ê¢â¬â checagem estrutural** (broken `<artifact>`, missing side-files, palette tokens velhos)
7. **IteraêÂ§êÂ£o: 2 passes êÂ© normal, mais que 3 êÂ© sinal de brief errado**

**Hands-on:** Pegar um artefato gerado nos mêÂ³dulos 2.1-2.5 e rodar `critique`. Aplicar Quick-wins. Re-pontuar.

**Fontes no repo:** `skills/critique/SKILL.md`, `skills/tweaks/SKILL.md`, `apps/daemon/src/server.ts` (`/api/artifacts/lint`)

---

## Trilha 3 ê¢â¬â TêÂ©cnicas AvanêÂ§adas (purple)

> **Objetivo:** Power-user e extensibilidade. Ao final, o aluno troca providers, escreve skills prêÂ³prias, integra com outros sistemas, e entende a engenharia do daemon.

### MêÂ³dulo 3.1 êÂ· BYOK Proxy & Multi-modelo

**Resultado de aprendizagem:** O aluno troca o motor de design entre Claude Code, Codex, Ollama local, MiMo, DeepSeek, OpenRouter, vLLM auto-hospedado ê¢â¬â sabendo o trade-off de cada.

**TêÂ³picos:**
1. **`POST /api/proxy/stream` ê¢â¬â anatomia** ê¢â¬â `{ baseUrl, apiKey, model, messages }` ê¢â â SSE pass-through
2. **Por que SSRF guard** ê¢â¬â bloqueio de loopback / link-local / RFC1918
3. **Compatibilidade OpenAI ê¢â¬â o padrêÂ£o de fato** ê¢â¬â `/v1/chat/completions`
4. **MiMo (Xiaomi), DeepSeek, Groq, OpenRouter ê¢â¬â preset com `KNOWN_PROVIDERS`**
5. **Ollama local ê¢â¬â `http://localhost:11434/v1` + qual modelo escolher** (qwen2.5-coder:32b > generalistas para HTML)
6. **Tool_choice: 'none' para MiMo ê¢â¬â por que (schema malcomportado em geraêÂ§êÂ£o free-form)**
7. **Quando usar BYOK proxy vs CLI agent ê¢â¬â trade-off de skills do Claude Code**

**Hands-on:** Trocar de Claude Code para Ollama local na mesma sessêÂ£o; comparar qualidade de output do mesmo brief.

**Fontes no repo:** `apps/daemon/src/server.ts` (`/api/proxy/stream`), `apps/web/src/state/config.ts` (`KNOWN_PROVIDERS`), `apps/daemon/src/agents.ts`

---

### MêÂ³dulo 3.2 êÂ· Agent Client Protocol (ACP) & adapters

**Resultado de aprendizagem:** O aluno entende o ACP (JSON-RPC stdio bidirecional, "LSP para coding agents"), reconhece as 6 famêÂ­lias de stream format, e adiciona um adapter novo.

**TêÂ³picos:**
1. **O que êÂ© ACP ê¢â¬â JSON-RPC 2.0 sobre stdio, bidirecional simêÂ©trico** ([agentclientprotocol.com](https://agentclientprotocol.com))
2. **Por que stdio (nêÂ£o HTTP)** ê¢â¬â process isolation, language independence, sem porta
3. **Os 11 CLIs suportados ê¢â¬â taxonomia por stream format** ê¢â¬â `claude-stream-json`, `copilot-stream-json`, `json-event-stream` (Codex/Gemini/OpenCode/Cursor), `acp-json-rpc` (Hermes/Kimi/Kiro), `pi-rpc`, `plain` (Qwen)
4. **DetecêÂ§êÂ£o automêÂ¡tica no boot ê¢â¬â `PATH` scan**
5. **Por-CLI argv builders & promptViaStdin** ê¢â¬â Windows-friendly fallbacks
6. **`AGENT_DEFS` em `apps/daemon/src/agents.ts` ê¢â¬â anatomia**
7. **Como adicionar um novo CLI ê¢â¬â uma entrada + um eventParser**

**Hands-on:** Adicionar um adapter "fake" (mock CLI que responde com texto fixo) ao `AGENT_DEFS` e ver aparecer no picker.

**Fontes no repo:** `apps/daemon/src/agents.ts`, `docs/agent-adapters.md` (279 linhas), `apps/daemon/src/claude-stream.ts`. Externa: [agentclientprotocol.com](https://agentclientprotocol.com), [Kiro ACP docs](https://kiro.dev/docs/cli/acp/)

---

### MêÂ³dulo 3.3 êÂ· Brand-Spec Extraction AvanêÂ§ada

**Resultado de aprendizagem:** O aluno extrai um sistema visual de uma URL/screenshot que o cliente forneceu, sem inventar cores. Domina o protocolo de 5 passos.

**TêÂ³picos:**
1. **O problema: agente alucinando hex codes**
2. **Os 5 passos do protocolo** ê¢â¬â Locate êÂ· Download êÂ· grep hex êÂ· Codify êÂ· Vocalise
3. **Locate: WebFetch em `/brand`, `/press`, `/about`**
4. **Download: CSS, brand-guide PDF, screenshots ê¢â¬â qualquer artefato**
5. **`grep -E '#[0-9a-fA-F]{3,8}'` no CSS ê¢â¬â extraêÂ§êÂ£o mecêÂ¢nica**
6. **Codify: `brand-spec.md` com 6 tokens em OKLch + 3 font stacks + 3-5 posture rules**
7. **Vocalise: declarar o sistema em uma frase** ê¢â¬â "warm cream background, single rust accent at oklch(58% 0.15 35), Newsreader display + system body"
8. **Quando converter HEX existente para OKLch ê¢â¬â preservar `L` perceptual**

**Hands-on:** Extrair brand-spec de uma URL (ex: stripe.com, vercel.com) usando o protocolo. Comparar com `design-systems/stripe/DESIGN.md` do repo.

**Fontes no repo:** `packages/contracts/src/prompts/discovery.ts` (Branch B), `design-systems/stripe/DESIGN.md`, `design-systems/vercel/DESIGN.md`

---

### MêÂ³dulo 3.4 êÂ· Critique 5-dim como Loop ê¢â¬â auto-crêÂ­tica integrada

**Resultado de aprendizagem:** O aluno entende a crêÂ­tica nêÂ£o como ferramenta avulsa, mas como **gate pre-emit** rodado pelo agente em todo turn.

**TêÂ³picos:**
1. **A diferenêÂ§a entre `skills/critique/` (manual) e a crêÂ­tica embutida no `discovery.ts`** (automêÂ¡tica)
2. **As 5 dimensêÂµes ê¢â¬â definiêÂ§êÂ£o operacional precisa** ê¢â¬â Philosophy, Hierarchy, Execution, Specificity, Restraint
3. **Score 0-10 vs. 1-5 ê¢â¬â quando usar qual escala**
4. **O gate "anything < 3/5 êÂ© regressêÂ£o"**
5. **Loop de 2 passes como norma**
6. **IntegraêÂ§êÂ£o com `POST /api/artifacts/lint`** ê¢â¬â findings reais alimentam a prêÂ³xima rodada
7. **Como aumentar/reduzir a barra por skill** ê¢â¬â `references/checklist.md` por skill (P0 hard gate)
8. **A "anti-AI-slop blacklist" como Specificity check**

**Hands-on:** Configurar uma skill custom com critique mais agressivo (P0 inclui "no rounded cards"). Rodar e ver o agente refazer.

**Fontes no repo:** `packages/contracts/src/prompts/discovery.ts` (RULE 3, Step 8), `skills/critique/SKILL.md`, `skills/critique/references/dimensions.md`

---

### MêÂ³dulo 3.5 êÂ· Criando uma Skill PrêÂ³pria

**Resultado de aprendizagem:** O aluno escreve uma skill end-to-end (`SKILL.md` + `assets/template.html` + `references/{layouts,checklist}.md`), instala, e o agente a usa.

**TêÂ³picos:**
1. **Quando criar uma skill nova vs. estender uma existente**
2. **O template de pasta** ê¢â¬â `<skill-name>/{SKILL.md, assets/, references/}`
3. **Frontmatter passo a passo** ê¢â¬â name, description, triggers (com palavras-chave em vêÂ¡rios idiomas), `od:` extensions
4. **`assets/template.html` ê¢â¬â boas prêÂ¡ticas de seed** ê¢â¬â tokens em `:root`, comentêÂ¡rios por seêÂ§êÂ£o
5. **`references/layouts.md` ê¢â¬â por que paste-ready importa**
6. **`references/checklist.md` ê¢â¬â escrevendo P0 que vale a pena**
7. **`example_prompt` no frontmatter ê¢â¬â UX do picker**
8. **Onde instalar para testar ê¢â¬â `~/.claude/skills/<nome>/`**
9. **Restart do daemon e apariêÂ§êÂ£o no picker**
10. **Submeter ao upstream open-design (PR pattern)**

**Hands-on:** Criar uma skill `landing-curso` especêÂ­fica para landings de cursos online no estilo ARCKHê. Tornar default para cenêÂ¡rio "education". Testar.

**Fontes no repo:** `docs/skills-protocol.md`, `skills/web-prototype/` (template referêÂªncia), `skills/dating-web/` (case complexo). Externa: [Claude Code Skills convention](https://docs.anthropic.com/en/docs/claude-code/skills)

---

### MêÂ³dulo 3.6 êÂ· Daemon, Sidecar IPC & Multi-namespace

**Resultado de aprendizagem:** O aluno entende a engenharia do daemon, opera mêÂºltiplos namespaces em paralelo (Playwright + dev + projetos reais), e debuga via inspect tools.

**TêÂ³picos:**
1. **`pnpm tools-dev` ê¢â¬â o êÂºnico entrypoint de lifecycle** ê¢â¬â start/stop/run/status/logs/inspect/check
2. **Stamps tipados de 5 campos** ê¢â¬â `app êÂ· mode êÂ· namespace êÂ· ipc êÂ· source`
3. **Sidecar IPC em `/tmp/open-design/ipc/<namespace>/<app>.sock`** ê¢â¬â STATUS, EVAL, SCREENSHOT, CONSOLE, CLICK, SHUTDOWN
4. **`OD_DATA_DIR` e `--namespace` ê¢â¬â isolamento de êÂ¡rvore `.od/`**
5. **Por que namespaces ê¢â¬â Playwright, beta, projetos reais sem colisêÂ£o de SQLite**
6. **`tools-dev inspect desktop screenshot` ê¢â¬â automaêÂ§êÂ£o E2E sem harness prêÂ³prio**
7. **`apps/desktop` Electron shell ê¢â¬â discovery de URL via IPC, sem adivinhar porta**
8. **`packages/sidecar-proto` vs `packages/sidecar` vs `packages/platform` ê¢â¬â separaêÂ§êÂ£o genêÂ©rico/especêÂ­fico**
9. **Logs estruturados em `.tmp/tools-dev/<namespace>/logs/`**
10. **Debug: `pnpm tools-dev logs --namespace <name> --json`**

**Hands-on:** Rodar 2 namespaces em paralelo (`default` + `experiments`), com SQLite isolada cada um. Tirar screenshot do desktop em cada um.

**Fontes no repo:** `tools/dev/`, `apps/desktop/src/main/`, `packages/sidecar-proto/`, `packages/sidecar/`, `apps/AGENTS.md`, `tools/AGENTS.md`

---

## Estrutura por PêÂ¡gina (formato ARCKHê AI)

### Landing (`index.html`)
- Hero com pitch do curso (1 frase + 3 bullets)
- 3 cards de trilha (cores emerald/blue/purple), cada um clicêÂ¡vel
- SeêÂ§êÂ£o "Para quem êÂ©" (designers, engineers, hêÂ­bridos)
- SeêÂ§êÂ£o "PrêÂ©-requisitos" (curiosidade + qualquer terminal)
- Footer com link ARCKHê AI e GitHub do open-design

### Index de cada trilha (`trilhaN/index.html`)
- Header com nome da trilha + progresso visual
- 6 cards de mêÂ³dulo, cada um com:
  - TêÂ­tulo numerado (1.1, 1.2, ...)
  - Resumo em 1 linha
  - Lista expansêÂ­vel de têÂ³picos (mêÂ­nimo 6 por mêÂ³dulo)
  - BotêÂ£o **"Ver Completo"** apontando para `modulo-N-N.html`
- Light mode CSS completo (obrigatêÂ³rio)

### PêÂ¡gina de mêÂ³dulo (`modulo-N-N.html`)
- TêÂ­tulo `text-2xl font-bold`
- Resultado de aprendizagem (callout)
- 6+ têÂ³picos expansêÂ­veis, cada um com 3 seêÂ§êÂµes:
  - **O que êÂ©** (definiêÂ§êÂ£o clara)
  - **Por que aprender** (justificativa)
  - **Conceitos-chave** (lista bulletada)
- Bloco "Hands-on" (quando aplicêÂ¡vel) ê¢â¬â comando real para rodar
- Bloco "Fontes" (paths no repo + URLs externas)
- BotêÂµes `justify-start`, ARCKHê AI link com `text-sky-400`
- Number-circle indicator nos têÂ³picos (NUNCA setas)

---

## VerificaêÂ§êÂ£o (como testar end-to-end)

1. **Compliance ARCKHê AI** ê¢â¬â rodar a skill `revisar-curso` em cada pêÂ¡gina gerada. Cada item do checklist deve passar.
2. **Open Browser Test** ê¢â¬â abrir `arckhe-curso-od/index.html` localmente:
   - Theme toggle funciona em todas as pêÂ¡ginas
   - Cores corretas por trilha (emerald/blue/purple)
   - Light mode CSS completo (sem gradientes em fundo claro)
   - ARCKHê AI link presente em todas
3. **NavegaêÂ§êÂ£o** ê¢â¬â clicar em qualquer card de trilha ê¢â â ver index ê¢â â clicar em qualquer mêÂ³dulo ê¢â â ver pêÂ¡gina completa ê¢â â voltar
4. **TêÂ³picos** ê¢â¬â todo mêÂ³dulo tem **mêÂ­nimo 6 têÂ³picos**, cada um com **3 seêÂ§êÂµes** (O que êÂ© / Por que / Conceitos-chave)
5. **Hands-on** ê¢â¬â comandos sugeridos rodam de fato (testar 1-2 por trilha)
6. **Fontes** ê¢â¬â todos os paths citados existem no repo OD; todas as URLs externas resolvem

---

## Arquivos crêÂ­ticos do OD a referenciar (jêÂ¡ mapeados)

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

## ReferêÂªncias externas (jêÂ¡ validadas via WebSearch)

- [Anthropic Claude Design (techcrunch, 2026-04-17)](https://techcrunch.com/2026/04/17/anthropic-launches-claude-design-a-new-product-for-creating-quick-visuals/) ê¢â¬â M 1.1
- [Anthropic news: Introducing Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs) ê¢â¬â M 1.1
- [github.com/alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) ê¢â¬â M 1.6
- [github.com/op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) ê¢â¬â M 2.1
- [github.com/OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) ê¢â¬â M 1.1
- [github.com/multica-ai/multica](https://github.com/multica-ai/multica) ê¢â¬â M 1.1
- [agentclientprotocol.com](https://agentclientprotocol.com) ê¢â¬â M 3.2
- [github.com/agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) ê¢â¬â M 3.2
- [evilmartians.com ê¢â¬â OKLCH in CSS: why we moved from RGB and HSL](https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl) ê¢â¬â M 1.5, 3.3
- [docs.anthropic.com ê¢â¬â Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills) ê¢â¬â M 1.4, 3.5
- [github.com/farion1231/cc-switch](https://github.com/farion1231/cc-switch) ê¢â¬â M 3.1

---

## Plano de execuêÂ§êÂ£o (fases)

**Fase A ê¢â¬â Esqueleto (sessêÂ£o 1, ~2h)**
1. `mkdir /home/nmaldaner/projetos/arckhe-curso-od/curso/{trilha1-fundamentos,trilha2-exemplos,trilha3-avancado}`
2. Carregar skill `formato-curso` e ler `MASTER_COMPLETO.md`
3. Criar `index.html` (landing) ê¢â¬â pitch + 3 cards de trilha + footer
4. Criar 3 `trilhaN/index.html` (cards de mêÂ³dulo + têÂ³picos expansêÂ­veis), respeitando cor por trilha
5. Validar com skill `revisar-curso` o esqueleto

**Fase B ê¢â¬â Trilha 1 conteêÂºdo (sessêÂ£o 2, ~3h)**
- Escrever 6 mêÂ³dulos da Trilha 1, lendo material-fonte do repo OD para cada
- Cada mêÂ³dulo: 6+ têÂ³picos, 3 seêÂ§êÂµes por têÂ³pico, 1 hands-on quando aplicêÂ¡vel
- Auditar com `revisar-curso`

**Fase C ê¢â¬â Trilha 2 conteêÂºdo (sessêÂ£o 3, ~3h)**
- 6 mêÂ³dulos da Trilha 2 ê¢â¬â uso prêÂ¡tico
- Hands-on em todos (formatos diferentes)

**Fase D ê¢â¬â Trilha 3 conteêÂºdo (sessêÂ£o 4, ~3-4h)**
- 6 mêÂ³dulos da Trilha 3 ê¢â¬â avanêÂ§ado
- Hands-on em todos (BYOK switch, ACP adapter, brand-spec, custom skill, namespace duplo)

**Fase E ê¢â¬â Polish (sessêÂ£o 5, ~1-2h)**
- Revisar consistêÂªncia cross-modules (terminologia, nomenclatura)
- Light mode em todas as pêÂ¡ginas
- Validar links entre pêÂ¡ginas
- Rodar `revisar-curso` final

**EsforêÂ§o total estimado:** 12-15 horas distribuêÂ­das em 5 sessêÂµes.

---

## MêÂ©tricas de qualidade do curso (nêÂ£o negociêÂ¡veis)

| MêÂ©trica | Alvo |
|---|---|
| PêÂ¡ginas HTML criadas | 22 (1 landing + 3 trilha-index + 18 mêÂ³dulos) |
| TêÂ³picos por mêÂ³dulo | ê¢â°Â¥ 6 |
| SeêÂ§êÂµes por têÂ³pico | exatamente 3 (O que êÂ© / Por que / Conceitos-chave) |
| Hands-on por trilha | ê¢â°Â¥ 4 mêÂ³dulos com hands-on real |
| Links externos validados | 100% (jêÂ¡ validados via WebSearch) |
| Paths no repo OD validados | 100% (jêÂ¡ mapeados via Bash + Read) |
| PêÂ¡ginas sem light-mode CSS | 0 |
| PêÂ¡ginas sem ARCKHê AI link | 0 |
| BotêÂµes `justify-center` (errado) | 0 ê¢â¬â sempre `justify-start` |
| Indicadores ê¢âÂ¶ (errado) | 0 ê¢â¬â sempre nêÂºmero em cêÂ­rculo |
