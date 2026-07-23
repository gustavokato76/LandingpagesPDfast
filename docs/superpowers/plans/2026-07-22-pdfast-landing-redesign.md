# PDFast Landing Page Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild `index.html` so it covers every current PDFast feature, leads with the AI Detector and voice-reading (TTS) capabilities, and adds a research/statistics section — while keeping the existing dark/green visual identity and the single-file, no-build HTML/CSS/JS stack.

**Architecture:** One static HTML file (`index.html`) with inline `<style>` and a small inline `<script>`. No build tools, no external JS libraries. New sections are inserted between the existing `stats-bar` block and the existing `features` section. All new visuals (AI report card mockup, TTS player mockup) are pure CSS/HTML — no images.

**Tech Stack:** Vanilla HTML5, CSS (custom properties already defined in `:root`), vanilla JS (existing `IntersectionObserver` reveal animation, reused as-is — no changes needed to the script block).

**Spec:** `docs/superpowers/specs/2026-07-22-pdfast-landing-redesign-design.md`

---

## Before you start

- File under edit: `D:\Desenvolvimento\PDFapps\LandingPagesPDFast\LandingpagesPDfast\index.html`
- This is a single 397-line HTML file. Every task below references exact line ranges from the **current** file (before any edits in this plan are applied). If a prior task has already changed the file, line numbers for later tasks may have shifted — search for the quoted `old_string` text instead of trusting line numbers blindly.
- There is no test runner. "Verification" for each task means: (1) the exact string you inserted is present via `grep`, and (2) the page still parses as valid HTML (no unclosed tags — visually confirm by opening in a browser, or use the `verify` skill / Playwright to screenshot it).
- Commit after every task with a small, focused commit message.
- Do not touch `privacy_policy.html`, `index.html.bak`, or `privacy_policy.html.bak` — out of scope per the spec.

---

### Task 1: Add secondary accent color + update meta title/description

**Files:**
- Modify: `index.html:6-7` (meta description + title)
- Modify: `index.html:26` (CSS custom properties)

- [ ] **Step 1: Update meta description and title**

Old:
```html
  <meta name="description" content="PDFast — Leitor de PDF leve e rápido para Android. Sem anúncios invasivos, funciona offline." />
  <title>PDFast — Leitor de PDF para Android</title>
```

New:
```html
  <meta name="description" content="PDFast — Leitor de PDF para Android com Detector de IA Invisível, leitura por voz e 100% offline. Grátis, sem cadastro, sem anúncios na leitura." />
  <title>PDFast — Leitor de PDF com Detector de IA para Android</title>
```

- [ ] **Step 2: Add a secondary accent color for the research/TTS sections**

Old:
```css
      --accent:       #4ade80;
      --accent-2:     #86efac;
      --accent-dim:   #4ade8015;
      --accent-glow:  #4ade802E;
```

New:
```css
      --accent:       #4ade80;
      --accent-2:     #86efac;
      --accent-dim:   #4ade8015;
      --accent-glow:  #4ade802E;
      --accent-b:     #f0b429;
      --accent-b-2:   #f7cc6b;
```

- [ ] **Step 3: Verify**

Run: `grep -n "Detector de IA Invisível\|accent-b:" index.html`
Expected: both the new meta description and the new `--accent-b` line print.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Update landing page meta tags and add secondary accent color"
```

---

### Task 2: Update nav links

**Files:**
- Modify: `index.html:253-257`

- [ ] **Step 1: Replace nav links**

Old:
```html
      <div class="nav-links">
        <a href="#features" class="nav-link">Features</a>
        <a href="privacy_policy.html" class="nav-link">Privacidade</a>
        <a href="https://play.google.com/store/apps/details?id=com.katostudio.pdfast" class="nav-cta" target="_blank" rel="noopener">↓ Google Play</a>
      </div>
```

New:
```html
      <div class="nav-links">
        <a href="#detector" class="nav-link">Detector IA</a>
        <a href="#voz" class="nav-link">Leitura por voz</a>
        <a href="#features" class="nav-link">Recursos</a>
        <a href="privacy_policy.html" class="nav-link">Privacidade</a>
        <a href="https://play.google.com/store/apps/details?id=com.katostudio.pdfast" class="nav-cta" target="_blank" rel="noopener">↓ Google Play</a>
      </div>
```

- [ ] **Step 2: Verify**

Run: `grep -n 'href="#detector"\|href="#voz"' index.html`
Expected: two matches (nav links only, at this point — more will appear after later tasks add the sections themselves).

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "Add Detector IA and Leitura por voz links to nav"
```

---

### Task 3: Rewrite hero section + add hero badges

**Files:**
- Modify: `index.html:140` (CSS, add `.hero-badges` rule after `.hero-actions`)
- Modify: `index.html:261-282` (hero markup)

- [ ] **Step 1: Add hero-badges CSS**

Old:
```css
    .hero-sub { font-size: 16px; font-weight: 300; color: var(--text-2); max-width: 490px; line-height: 1.85; margin-bottom: 52px; }
    .hero-actions { display: flex; gap: 14px; flex-wrap: wrap; }
```

New:
```css
    .hero-sub { font-size: 16px; font-weight: 300; color: var(--text-2); max-width: 490px; line-height: 1.85; margin-bottom: 52px; }
    .hero-actions { display: flex; gap: 14px; flex-wrap: wrap; }
    .hero-badges { display: flex; gap: 22px; flex-wrap: wrap; margin-top: 32px; }
    .hero-badge { display: flex; align-items: center; gap: 8px; font-size: 12px; color: var(--text-2); font-weight: 400; }
    .hero-badge::before { content: '✓'; color: var(--accent); font-weight: 700; }
```

- [ ] **Step 2: Rewrite hero markup**

Old:
```html
  <section class="hero">
    <div class="container">
      <div class="hero-eyebrow">Android · Gratuito · Offline</div>
      <h1>Abra PDFs.<br/><em>Sem travar.</em></h1>
      <div class="hero-ornament">
        <div class="hero-ornament-line"></div>
        <div class="hero-ornament-dots">
          <div class="hero-ornament-dot"></div>
          <div class="hero-ornament-dot"></div>
          <div class="hero-ornament-dot"></div>
        </div>
      </div>
      <p class="hero-sub">
        PDFast é um leitor de PDF direto ao ponto. Abre rápido, funciona
        sem internet e não te enche de anúncios. Só o documento, na tela.
      </p>
      <div class="hero-actions">
        <a href="https://play.google.com/store/apps/details?id=com.katostudio.pdfast" class="btn btn-primary" target="_blank" rel="noopener">↓ Baixar grátis</a>
        <a href="#features" class="btn btn-ghost">Ver funcionalidades</a>
      </div>
    </div>
  </section>
```

New:
```html
  <section class="hero">
    <div class="container">
      <div class="hero-eyebrow">Android · Detector de IA · Offline</div>
      <h1>Leia PDFs.<br/><em>Veja o que a IA escondeu.</em></h1>
      <div class="hero-ornament">
        <div class="hero-ornament-line"></div>
        <div class="hero-ornament-dots">
          <div class="hero-ornament-dot"></div>
          <div class="hero-ornament-dot"></div>
          <div class="hero-ornament-dot"></div>
        </div>
      </div>
      <p class="hero-sub">
        PDFast abre PDF, TXT, DOCX e Markdown na hora, lê qualquer página em voz alta
        e analisa cada documento em busca de texto oculto, marcas d'água e instruções
        escondidas por IA — tudo processado no aparelho, sem enviar nada pra nuvem.
      </p>
      <div class="hero-actions">
        <a href="https://play.google.com/store/apps/details?id=com.katostudio.pdfast" class="btn btn-primary" target="_blank" rel="noopener">↓ Baixar grátis</a>
        <a href="#detector" class="btn btn-ghost">Ver detector de IA</a>
      </div>
      <div class="hero-badges">
        <span class="hero-badge">Sem cadastro</span>
        <span class="hero-badge">100% offline</span>
        <span class="hero-badge">Sem anúncio na leitura</span>
      </div>
    </div>
  </section>
```

- [ ] **Step 3: Verify**

Run: `grep -n "Veja o que a IA escondeu\|hero-badges" index.html`
Expected: both match.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Rewrite hero section around AI detector positioning"
```

---

### Task 4: Update stats bar to 4 items

**Files:**
- Modify: `index.html:161` (CSS grid-template-columns)
- Modify: `index.html:284-299` (stats bar markup)
- Modify: `index.html:235-241` (mobile media query)

- [ ] **Step 1: Update grid to 4 columns**

Old:
```css
    .stats-bar {
      display: grid; grid-template-columns: repeat(3, 1fr);
      border: 1px solid var(--border); border-radius: var(--radius);
      overflow: hidden; margin: 64px 0;
      background: var(--surface); position: relative; z-index: 1;
    }
```

New:
```css
    .stats-bar {
      display: grid; grid-template-columns: repeat(4, 1fr);
      border: 1px solid var(--border); border-radius: var(--radius);
      overflow: hidden; margin: 64px 0;
      background: var(--surface); position: relative; z-index: 1;
    }
```

- [ ] **Step 2: Add a 4th stat item**

Old:
```html
      <div class="stat-item">
        <span class="stat-value">0</span>
        <span class="stat-label">Anúncios invasivos</span>
      </div>
      <div class="stat-item">
        <span class="stat-value">100%</span>
        <span class="stat-label">Offline</span>
      </div>
    </div>
  </div>
```

New:
```html
      <div class="stat-item">
        <span class="stat-value">50+</span>
        <span class="stat-label">Idiomas suportados</span>
      </div>
      <div class="stat-item">
        <span class="stat-value">100%</span>
        <span class="stat-label">Offline</span>
      </div>
      <div class="stat-item">
        <span class="stat-value">0</span>
        <span class="stat-label">Dados coletados</span>
      </div>
    </div>
  </div>
```

- [ ] **Step 3: Add mobile 2-column rule for the stats bar**

Old:
```css
    @media (max-width: 720px) {
      h1 { font-size: clamp(38px, 9vw, 64px); }
      .hero { padding: 80px 0 60px; }
      .nav-link { display: none; }
      .cta-bridge { padding: 48px 24px; }
      .features-grid { grid-template-columns: 1fr; }
    }
```

New:
```css
    @media (max-width: 720px) {
      h1 { font-size: clamp(38px, 9vw, 64px); }
      .hero { padding: 80px 0 60px; }
      .nav-link { display: none; }
      .cta-bridge { padding: 48px 24px; }
      .features-grid { grid-template-columns: 1fr; }
      .stats-bar { grid-template-columns: repeat(2, 1fr); }
      .split-grid { grid-template-columns: 1fr; gap: 36px; }
    }
```

(The `.split-grid` rule is added now so it's ready for Task 5 and Task 7, which both use that class.)

- [ ] **Step 4: Verify**

Run: `grep -n "Idiomas suportados\|Dados coletados\|repeat(4, 1fr)" index.html`
Expected: all three match.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Expand stats bar to 4 items and add mobile grid rules"
```

---

### Task 5: Add AI Detector section (`#detector`)

**Files:**
- Modify: `index.html` (CSS: add new rule block before the `@media` block, i.e. right after the existing `.reveal.visible { opacity: 1; transform: translateY(0); }` rule)
- Modify: `index.html:301-306` (insert new section + orn-rule after the existing stats-bar's closing `orn-rule` block, before `<section class="section" id="features">`)

- [ ] **Step 1: Add CSS for the split layout, detector list, report mockup, and exclusive badge**

Old:
```css
    @keyframes fadeInUp { from { opacity: 0; transform: translateY(26px); } to { opacity: 1; transform: translateY(0); } }
    .reveal { opacity: 0; transform: translateY(22px); transition: opacity 0.7s ease, transform 0.7s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }
```

New:
```css
    @keyframes fadeInUp { from { opacity: 0; transform: translateY(26px); } to { opacity: 1; transform: translateY(0); } }
    .reveal { opacity: 0; transform: translateY(22px); transition: opacity 0.7s ease, transform 0.7s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }

    .split-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: start; }

    .badge-exclusive {
      display: inline-flex; align-items: center; gap: 6px;
      font-size: 11px; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase;
      color: var(--accent); border: 1px solid var(--accent); border-radius: 20px;
      padding: 5px 14px; margin-bottom: 20px;
    }

    .detector-list { display: flex; flex-direction: column; gap: 18px; }
    .detector-item { display: flex; gap: 14px; align-items: flex-start; }
    .detector-item-icon {
      width: 32px; height: 32px; flex-shrink: 0; border-radius: 7px;
      background: var(--accent-dim); border: 1px solid var(--accent);
      display: flex; align-items: center; justify-content: center;
      color: var(--accent); font-size: 14px; font-family: var(--serif);
    }
    .detector-item-text strong { display: block; font-family: var(--serif); font-weight: 600; font-size: 15px; color: var(--text-1); margin-bottom: 4px; }
    .detector-item-text span { font-size: 13px; color: var(--text-2); font-weight: 300; line-height: 1.6; }

    .report-mock { background: var(--surface); border: 1px solid var(--border); border-radius: 8px; padding: 28px; }
    .report-mock-header { display: flex; gap: 18px; align-items: center; margin-bottom: 20px; }
    .report-score {
      width: 64px; height: 64px; border-radius: 8px; flex-shrink: 0;
      background: #3a1414; border: 1px solid #6b2323;
      display: flex; align-items: center; justify-content: center;
      font-family: var(--serif); font-weight: 700; font-size: 18px; color: #f87171;
    }
    .report-mock-title { font-family: var(--serif); font-weight: 600; font-size: 16px; color: var(--text-1); margin-bottom: 4px; }
    .report-mock-sub { font-size: 12px; color: var(--text-2); }
    .report-tags { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 22px; }
    .report-tag { font-size: 11px; font-weight: 500; padding: 5px 10px; border-radius: 5px; background: #3a1414; color: #f87171; border: 1px solid #6b2323; }
    .report-rows { display: flex; flex-direction: column; gap: 12px; }
    .report-row { display: flex; align-items: center; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid var(--border); font-size: 13px; }
    .report-row:last-child { border-bottom: none; }
    .report-row-label { color: var(--text-1); font-weight: 400; }
    .report-row-count { color: var(--text-3); font-size: 12px; }
    .report-mock-note { font-size: 11px; color: var(--text-3); margin-top: 18px; font-style: italic; }
```

- [ ] **Step 2: Insert the new section markup**

Old:
```html
  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="features">
```

New:
```html
  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="detector">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">Detector de IA · Exclusivo</span>
        <h2>O que a IA<br/><em>tentou esconder?</em></h2>
        <p class="section-desc">PDFast analisa cada documento no próprio aparelho, sem internet, e revela o que não deveria estar lá.</p>
      </div>
      <div class="split-grid reveal">
        <div class="detector-list">
          <div class="detector-item">
            <div class="detector-item-icon">"</div>
            <div class="detector-item-text">
              <strong>Aspas e pontuação</strong>
              <span>Compara aspas retas e tipográficas para apontar padrões típicos de texto gerado por IA.</span>
            </div>
          </div>
          <div class="detector-item">
            <div class="detector-item-icon">◌</div>
            <div class="detector-item-text">
              <strong>Caracteres invisíveis</strong>
              <span>Detecta espaços de largura zero, marcadores e outros caracteres Unicode escondidos no texto.</span>
            </div>
          </div>
          <div class="detector-item">
            <div class="detector-item-icon">◈</div>
            <div class="detector-item-text">
              <strong>Marcas d'água de IA</strong>
              <span>Procura fingerprints e marcas d'água digitais deixadas por ferramentas de geração de conteúdo.</span>
            </div>
          </div>
          <div class="detector-item">
            <div class="detector-item-icon">Ѻ</div>
            <div class="detector-item-text">
              <strong>Homóglifos</strong>
              <span>Identifica letras de outros alfabetos usadas para imitar caracteres latinos.</span>
            </div>
          </div>
          <div class="detector-item">
            <div class="detector-item-icon">⌁</div>
            <div class="detector-item-text">
              <strong>Injeção de prompt</strong>
              <span>Encontra instruções escondidas no documento, escritas para manipular assistentes de IA.</span>
            </div>
          </div>
          <div class="detector-item">
            <div class="detector-item-icon">▤</div>
            <div class="detector-item-text">
              <strong>Texto camuflado</strong>
              <span>Revela fontes microscópicas, opacidade zero e outras técnicas de esconder texto no PDF.</span>
            </div>
          </div>
        </div>
        <div>
          <span class="badge-exclusive">Único no Android</span>
          <div class="report-mock">
            <div class="report-mock-header">
              <div class="report-score">100%</div>
              <div>
                <div class="report-mock-title">Análise de Segurança</div>
                <div class="report-mock-sub">1 prompt · 2 textos ocultos · 1 caractere suspeito</div>
              </div>
            </div>
            <div class="report-tags">
              <span class="report-tag">Prompt Injection</span>
              <span class="report-tag">Texto Oculto</span>
            </div>
            <div class="report-rows">
              <div class="report-row"><span class="report-row-label">Prompt Injection</span><span class="report-row-count">1</span></div>
              <div class="report-row"><span class="report-row-label">Texto Oculto</span><span class="report-row-count">2</span></div>
              <div class="report-row"><span class="report-row-label">Unicode Suspeito</span><span class="report-row-count">1</span></div>
              <div class="report-row"><span class="report-row-label">Distribuição de Fontes</span><span class="report-row-count">1</span></div>
            </div>
            <p class="report-mock-note">Ilustração com dados fictícios — o app gera o relatório real a partir do seu documento.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="features">
```

Note: this `old_string` is deliberately the same `orn-rule` + `<section id="features">` block that currently exists once in the file (right after the stats bar). Match on that exact block so the new detector section lands in the right place, with a fresh `orn-rule` separator added after it and before the (still-unmodified-in-this-task) features section.

- [ ] **Step 3: Verify**

Run: `grep -n 'id="detector"\|report-mock\|Único no Android' index.html`
Expected: all match, and the section appears once (`grep -c 'id="detector"' index.html` returns `1`).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Add AI detector section with report mockup"
```

---

### Task 6: Add "Por que isso importa" research/statistics section

**Files:**
- Modify: `index.html` (CSS: add after the CSS block from Task 5)
- Modify: `index.html` (markup: insert between the detector section's closing `orn-rule` and `<section class="section" id="features">`)

- [ ] **Step 1: Add CSS for the research grid**

Old (append immediately after the `.report-mock-note` rule added in Task 5):
```css
    .report-mock-note { font-size: 11px; color: var(--text-3); margin-top: 18px; font-style: italic; }
```

New:
```css
    .report-mock-note { font-size: 11px; color: var(--text-3); margin-top: 18px; font-style: italic; }

    .research-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1px; background: var(--border);
      border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden;
    }
    .research-card { background: var(--surface); padding: 32px 28px; }
    .research-value { font-family: var(--serif); font-weight: 700; font-size: 36px; color: var(--accent-b); display: block; margin-bottom: 10px; }
    .research-desc { font-size: 13px; color: var(--text-1); font-weight: 300; line-height: 1.6; margin-bottom: 12px; }
    .research-source { font-size: 11px; color: var(--text-3); font-style: italic; }
```

- [ ] **Step 2: Insert the research section markup**

Old (this is the closing `orn-rule` + `<section id="features">` pair added at the end of Task 5's Step 2 — it currently appears once in the file, right after the AI detector section):
```html
  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="features">
```

New:
```html
  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">Por que isso importa</span>
        <h2>Não é<br/><em>paranoia.</em></h2>
        <p class="section-desc">Instruções escondidas em documentos já afetam sistemas de IA em todo o mundo. Alguns números recentes:</p>
      </div>
      <div class="research-grid reveal">
        <div class="research-card">
          <span class="research-value">340%</span>
          <p class="research-desc">de aumento em ataques de prompt injection registrado em 2026.</p>
          <span class="research-source">Fonte: OWASP LLM Security Report, 2026</span>
        </div>
        <div class="research-card">
          <span class="research-value">32%</span>
          <p class="research-desc">de alta em tentativas de injeção indireta em grandes provedores de nuvem entre nov/2025 e fev/2026.</p>
          <span class="research-source">Fonte: relatório de segurança de provedor de nuvem, 2026</span>
        </div>
        <div class="research-card">
          <span class="research-value">38%</span>
          <p class="research-desc">dos sistemas de IA testados vazaram instruções confidenciais por injeção indireta.</p>
          <span class="research-source">Fonte: estudo de segurança em LLMs, 2025</span>
        </div>
        <div class="research-card">
          <span class="research-value">18</span>
          <p class="research-desc">manuscritos acadêmicos continham instruções ocultas para manipular revisores de IA, com até 100% de eficácia em testes.</p>
          <span class="research-source">Fonte: arXiv, jul/2025</span>
        </div>
        <div class="research-card">
          <span class="research-value">19%</span>
          <p class="research-desc">dos pesquisadores já usaram um LLM em algum ponto da revisão de artigos científicos.</p>
          <span class="research-source">Fonte: Nature, mar/2025</span>
        </div>
        <div class="research-card">
          <span class="research-value">27%</span>
          <p class="research-desc">dos trabalhos de uma turma continham texto de IA detectado via marca oculta em um PDF-armadilha.</p>
          <span class="research-source">Fonte: relato de caso educacional, nov/2025</span>
        </div>
      </div>
    </div>
  </section>

  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="features">
```

- [ ] **Step 3: Verify**

Run: `grep -n "Não é\|research-grid\|OWASP LLM Security Report" index.html`
Expected: all match. No product/brand names (ChatGPT, Claude, Gemini, OpenAI, SynthID, C2PA, Midjourney) appear anywhere in this new block — confirm with `grep -niE "chatgpt|openai|claude|gemini|synthid|c2pa|midjourney" index.html` returning no matches within the new section (the command may still be run repo-wide; expected zero output at this stage).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Add research/statistics section on prompt injection risk"
```

---

### Task 7: Add TTS (voice reading) section (`#voz`)

**Files:**
- Modify: `index.html` (CSS: add after the CSS block from Task 6)
- Modify: `index.html` (markup: insert between the research section's closing `orn-rule` and `<section class="section" id="features">`)

- [ ] **Step 1: Add CSS for the player mockup**

Old (append immediately after the `.research-source` rule added in Task 6):
```css
    .research-source { font-size: 11px; color: var(--text-3); font-style: italic; }
```

New:
```css
    .research-source { font-size: 11px; color: var(--text-3); font-style: italic; }

    .player-mock { background: var(--surface); border: 1px solid var(--border); border-radius: 8px; padding: 32px; max-width: 420px; }
    .player-mock-title { font-family: var(--serif); font-weight: 600; font-size: 15px; color: var(--text-1); margin-bottom: 4px; }
    .player-mock-page { font-size: 12px; color: var(--text-2); margin-bottom: 22px; }
    .player-progress { height: 4px; background: var(--surface-3); border-radius: 2px; margin-bottom: 22px; overflow: hidden; }
    .player-progress-fill { width: 38%; height: 100%; background: var(--accent-b); }
    .player-controls { display: flex; align-items: center; justify-content: center; gap: 22px; margin-bottom: 22px; }
    .player-btn { width: 42px; height: 42px; border-radius: 50%; border: 1px solid var(--border-light); display: flex; align-items: center; justify-content: center; color: var(--text-1); font-size: 14px; background: transparent; cursor: default; }
    .player-btn-play { width: 54px; height: 54px; background: var(--accent-b); color: #0C0906; border: none; }
    .player-shield { display: flex; align-items: center; gap: 8px; font-size: 12px; color: var(--text-2); justify-content: center; }
```

- [ ] **Step 2: Insert the TTS section markup**

Old (this is the closing `orn-rule` + `<section id="features">` pair now positioned right after the research section, following Task 6's Step 2):
```html
  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="features">
```

New:
```html
  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="voz">
    <div class="container">
      <div class="split-grid reveal">
        <div>
          <span class="badge-exclusive">Novidade</span><br/>
          <span class="section-tag">Leitura por voz</span>
          <h2>Ouça seus<br/><em>documentos.</em></h2>
          <p class="section-desc">Toque em play e o PDFast lê a página em voz alta. A leitura passa pelo mesmo detector de IA: texto oculto ou suspeito nunca é narrado.</p>
        </div>
        <div class="player-mock">
          <div class="player-mock-title">Lendo em voz alta</div>
          <div class="player-mock-page">Página 4 de 12</div>
          <div class="player-progress"><div class="player-progress-fill"></div></div>
          <div class="player-controls">
            <button class="player-btn" type="button" aria-label="Parar" disabled>■</button>
            <button class="player-btn player-btn-play" type="button" aria-label="Reproduzir" disabled>▶</button>
            <button class="player-btn" type="button" aria-label="Pausar" disabled>❚❚</button>
          </div>
          <div class="player-shield">🛡 Proteção na leitura ativada</div>
        </div>
      </div>
    </div>
  </section>

  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section" id="features">
```

The mockup buttons use `disabled` because they are illustrative only, not functional playback controls — this also gives them the correct default (non-interactive, no pointer cursor) styling for free.

- [ ] **Step 3: Verify**

Run: `grep -n 'id="voz"\|player-mock\|Proteção na leitura' index.html`
Expected: all match, `grep -c 'id="voz"' index.html` returns `1`.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Add voice reading (TTS) section with player mockup"
```

---

### Task 8: Expand the features grid to cover all app features

**Files:**
- Modify: `index.html:314-345` (features-grid contents)

- [ ] **Step 1: Replace the 6 feature cards with the full 12-card set**

Old:
```html
      <div class="features-grid reveal">
        <div class="feature-card">
          <div class="feature-icon">⚡</div>
          <div class="feature-title">Abertura rápida</div>
          <p class="feature-desc">Sem splash screen desnecessária. O arquivo abre.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">✈️</div>
          <div class="feature-title">Funciona offline</div>
          <p class="feature-desc">Não faz nenhuma chamada de rede. Pode colocar no modo avião.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🧹</div>
          <div class="feature-title">Interface limpa</div>
          <p class="feature-desc">Sem popup, sem menu com 40 opções. Só o PDF.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">📦</div>
          <div class="feature-title">Leve no sistema</div>
          <p class="feature-desc">Menos de 5MB instalado. Não fica pesado com o tempo.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔒</div>
          <div class="feature-title">Sem rastreamento</div>
          <p class="feature-desc">Sem analytics, sem telemetria. O app não sabe nada sobre você.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">✏️</div>
          <div class="feature-title">Anotações</div>
          <p class="feature-desc">Destaque trechos e adicione notas direto no PDF.</p>
        </div>
      </div>
```

New:
```html
      <div class="features-grid reveal">
        <div class="feature-card">
          <div class="feature-icon">⚡</div>
          <div class="feature-title">Abertura rápida</div>
          <p class="feature-desc">Motor otimizado (PDFium). O arquivo abre na hora, sem travar.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">📄</div>
          <div class="feature-title">Múltiplos formatos</div>
          <p class="feature-desc">Leia PDF, TXT, DOCX e Markdown no mesmo app.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">✈️</div>
          <div class="feature-title">Funciona offline</div>
          <p class="feature-desc">Não faz nenhuma chamada de rede. Pode colocar no modo avião.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🌙</div>
          <div class="feature-title">Modo noturno e zoom</div>
          <p class="feature-desc">Toque duplo pra ampliar, cores invertidas pra leitura no escuro.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔖</div>
          <div class="feature-title">Retomar leitura</div>
          <p class="feature-desc">Volta exatamente de onde parou, na última página aberta.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">⭐</div>
          <div class="feature-title">Favoritos e histórico</div>
          <p class="feature-desc">Marque documentos importantes e acesse os 20 últimos abertos.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔍</div>
          <div class="feature-title">Busca no documento</div>
          <p class="feature-desc">Encontre qualquer trecho de texto dentro do arquivo.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🗂️</div>
          <div class="feature-title">Sumário e miniaturas</div>
          <p class="feature-desc">Navegue pelo índice ou pela grade de páginas em miniatura.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔄</div>
          <div class="feature-title">Rotação e propriedades</div>
          <p class="feature-desc">Gire páginas e veja os metadados do documento.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">✂️</div>
          <div class="feature-title">Seleção de texto</div>
          <p class="feature-desc">Toque e segure pra selecionar e copiar qualquer trecho.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔒</div>
          <div class="feature-title">Sem rastreamento</div>
          <p class="feature-desc">Sem analytics, sem telemetria. O app não sabe nada sobre você.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">📦</div>
          <div class="feature-title">Leve no sistema</div>
          <p class="feature-desc">Menos de 5MB instalado. Não fica pesado com o tempo.</p>
        </div>
      </div>
```

- [ ] **Step 2: Verify**

Run: `grep -c "feature-card" index.html`
Expected: `24` (12 opening `<div class="feature-card">` + 12 closing references — actually each card has exactly one `feature-card` string, so expect `12`). Confirm with `grep -o "feature-card\"" index.html | wc -l` returning `12`.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "Expand features grid to cover full current app feature set"
```

---

### Task 9: Add "Grátis & Privado" section

**Files:**
- Modify: `index.html` (CSS: add after the CSS block from Task 7)
- Modify: `index.html` (markup: insert between the closing `</section>` of the features section and the `<div class="orn-rule">` that precedes the `cta-bridge` section)

- [ ] **Step 1: Add CSS for the privacy checklist grid**

Old (append immediately after the `.player-shield` rule added in Task 7):
```css
    .player-shield { display: flex; align-items: center; gap: 8px; font-size: 12px; color: var(--text-2); justify-content: center; }
```

New:
```css
    .player-shield { display: flex; align-items: center; gap: 8px; font-size: 12px; color: var(--text-2); justify-content: center; }

    .privacy-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; }
    .privacy-item { display: flex; align-items: flex-start; gap: 12px; font-size: 13px; color: var(--text-2); font-weight: 300; line-height: 1.6; }
    .privacy-item-check { color: var(--accent); font-weight: 700; flex-shrink: 0; }
```

- [ ] **Step 2: Insert the privacy section markup**

Old (the features section's closing tag, followed by the existing `orn-rule` that leads into `cta-bridge` — this exact pair currently appears once in the file):
```html
      </div>
    </div>
  </section>

  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section">
    <div class="container">
      <div class="cta-bridge reveal">
```

New:
```html
      </div>
    </div>
  </section>

  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">Grátis & Privado</span>
        <h2>Grátis de<br/><em>verdade.</em></h2>
        <p class="section-desc">Sem assinatura, sem versão paga escondida atrás de um paywall. Só um banner discreto.</p>
      </div>
      <div class="privacy-grid reveal">
        <div class="privacy-item"><span class="privacy-item-check">✓</span>Banner discreto só na tela inicial</div>
        <div class="privacy-item"><span class="privacy-item-check">✓</span>Zero anúncio durante a leitura</div>
        <div class="privacy-item"><span class="privacy-item-check">✓</span>Sem rastreamento ou telemetria</div>
        <div class="privacy-item"><span class="privacy-item-check">✓</span>Sem permissões desnecessárias</div>
        <div class="privacy-item"><span class="privacy-item-check">✓</span>Sem cadastro ou conta</div>
        <div class="privacy-item"><span class="privacy-item-check">✓</span>100% offline, arquivos nunca saem do aparelho</div>
      </div>
    </div>
  </section>

  <div class="orn-rule">
    <div class="orn-rule-center">
      <div class="orn-dot"></div><div class="orn-diamond"></div><div class="orn-dot"></div>
    </div>
  </div>

  <section class="section">
    <div class="container">
      <div class="cta-bridge reveal">
```

- [ ] **Step 3: Verify**

Run: `grep -n "Grátis de\|privacy-grid\|arquivos nunca saem" index.html`
Expected: all match.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Add Grátis & Privado section"
```

---

### Task 10: Update final CTA copy

**Files:**
- Modify: `index.html` (the `<p>` inside `.cta-bridge`)

- [ ] **Step 1: Update CTA copy**

Old:
```html
        <p>Baixe gratuitamente. Funciona do primeiro uso.</p>
```

New:
```html
        <p>Baixe grátis, sem cadastro. Detector de IA e leitura por voz já incluídos.</p>
```

- [ ] **Step 2: Verify**

Run: `grep -n "Detector de IA e leitura por voz já incluídos" index.html`
Expected: match.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "Update final CTA copy to mention AI detector and voice reading"
```

---

### Task 11: Full-page manual verification

**Files:** none (verification only)

- [ ] **Step 1: Confirm no forbidden brand/product names were introduced**

Run: `grep -niE "chatgpt|openai|claude|gemini|synthid|c2pa|midjourney|content credentials" index.html`
Expected: no output (exit code 1 / no matches). If anything matches, remove the brand name and rephrase generically per the spec's "Fora de escopo" rule.

- [ ] **Step 2: Confirm every new anchor target exists exactly once**

Run: `grep -c 'id="detector"' index.html && grep -c 'id="voz"' index.html && grep -c 'id="features"' index.html`
Expected: `1`, `1`, `1`.

- [ ] **Step 3: Open the page in a browser and visually check each section**

Use the `verify` skill (or Playwright) to open `index.html` directly (file:// URL) and take screenshots at desktop width (1280px) and mobile width (375px). Confirm:
- Nav links scroll to the correct sections (`Detector IA` → AI detector section, `Leitura por voz` → TTS section, `Recursos` → features grid)
- The report mockup card and player mockup render without overlapping text or broken layout
- The research grid cards wrap correctly on mobile (single column under ~480px, per `auto-fit, minmax(240px, 1fr)`)
- The `.split-grid` sections stack to one column under 720px (per the Task 4 media query addition)
- No layout shows a horizontal scrollbar on mobile width

If any visual issue is found, fix the specific CSS rule causing it and re-screenshot — do not proceed to Step 4 until the page renders cleanly at both widths.

- [ ] **Step 4: Final commit (only if Step 3 required fixes)**

```bash
git add index.html
git commit -m "Fix responsive/layout issues found during visual verification"
```

(Skip this commit if Step 3 required no changes.)

---

## Self-review notes (for whoever executes this plan)

- **Spec coverage:** Hero repositioning (Task 3), stats bar (Task 4), AI detector section with mockup (Task 5), research/statistics section with cited sources (Task 6), TTS section with mockup (Task 7), full features grid (Task 8), Grátis/Privacidade section (Task 9), CTA update (Task 10) — every section from the spec's "Estrutura da página" list is covered. Nav (Task 2) and meta/accent color (Task 1) support the new structure. `privacy_policy.html` is untouched, matching the spec's out-of-scope note.
- **No brand names:** Task 11 Step 1 explicitly greps for banned AI product/brand names before calling the work done.
- **Mockups only, no real screenshots:** Tasks 5 and 7 build the report card and player entirely from HTML/CSS, matching the spec's "Fora de escopo" constraint.
