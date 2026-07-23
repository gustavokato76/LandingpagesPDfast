# PDFast Landing Page Redesign — Design Spec

Data: 2026-07-22

## Contexto

A landing page atual (`index.html`) reflete uma versão antiga do app PDFast, focada em "leitura rápida e leve". O app evoluiu significativamente e hoje tem dois diferenciais que não aparecem na página:

1. **Detector de IA Invisível** — analisa documentos em busca de texto oculto, marcas d'água de IA, caracteres invisíveis, homóglifos, injeção de prompt e metadados de ferramentas de IA. É o diferencial competitivo único do app no Android.
2. **Leitura por voz (TTS)** — recurso novo (build 25), com proteção que filtra texto oculto/malicioso antes de narrar.

Objetivo: reformular a página para atrair e converter usuários, cobrindo todas as funcionalidades atuais do app, com destaque para o detector de IA e a leitura por voz, e reforçando a parte gratuita/privacidade.

## Decisões já validadas com o usuário

- **Posicionamento:** Detector de IA vira o destaque principal (ao lado da leitura por voz), acima da mensagem genérica de "simplicidade e velocidade".
- **Identidade visual:** mantém o tema atual (dark + verde `#4ade80`, Playfair Display + Jost), refinado, não redesenhado do zero.
- **Stack:** HTML/CSS/JS puro, um único `index.html`, sem build step, sem frameworks — consistente com o arquivo atual.
- **Mockups de tela:** feitos em CSS/SVG ilustrativo (sem depender de screenshots reais), inspirados nos prints reais do app fornecidos pelo usuário (`TelasSite/1.png`, `2.png`, `3.png`) — principalmente o card de "Análise de Segurança" com score, badges de categoria (Prompt Injection, Texto Oculto, Unicode Suspeito, Distribuição de Fontes).
- **Escopo:** apenas `index.html`. `privacy_policy.html` fica fora de escopo nesta rodada.

## Estrutura da página (ordem final)

1. **Nav** — logo, links (Detector IA, Recursos, Voz, Privacidade), CTA "Baixar"
2. **Hero** — headline em torno de confiança + velocidade, subtexto cobrindo os 3 pilares (detector de IA, leitura por voz, offline/grátis), CTAs duplos, badge "Grátis · Sem cadastro · 100% offline"
3. **Stats bar** — ~5MB, 100% offline, 50+ idiomas, 0 dados coletados
4. **Seção Detector de IA (destaque principal)**
   - Mockup CSS de um "relatório de análise" com dados fictícios (score de risco, badges de categoria: Prompt Injection, Texto Oculto, Unicode Suspeito, Distribuição de Fontes) — espelha a tela real do app
   - Lista dos tipos de detecção: aspas tipográficas vs. retas, caracteres invisíveis Unicode, marcas d'água/fingerprints de IA, homóglifos, injeção de prompt, metadados de ferramentas de IA, texto oculto em PDF (fonte micro, opacidade, render mode)
   - Badge "Único no Android"
5. **Seção "Por que isso importa" (estatísticas)** — nova seção logo após o Detector de IA
   - 4-6 cards com números grandes e fonte em texto pequeno abaixo de cada um (sem hyperlink de marca, texto puro):
     - 340% de aumento em ataques de prompt injection em 2026 — Fonte: OWASP LLM Security Report 2026
     - 32% de alta em tentativas de prompt injection indireto em provedores de nuvem de grande porte (nov/2025–fev/2026)
     - 38% dos sistemas de IA testados vazaram instruções/prompts confidenciais via injeção indireta
     - 18 manuscritos acadêmicos (arXiv, jul/2025, 14 instituições, 8 países) continham instruções ocultas para manipular revisores de IA, com até 100% de eficácia em testes — Fonte: arXiv, jul/2025
     - ~19% dos pesquisadores já usaram LLM no processo de revisão de artigos — Fonte: Nature, mar/2025
     - 27% dos trabalhos entregues em uma turma continham texto de IA detectado via marca oculta em um PDF-armadilha (nov/2025)
   - Todas as fontes citadas apenas como texto (nome + data), sem nomes de produtos/marcas de IA e sem links clicáveis
6. **Seção Leitura por Voz (TTS)**
   - Mockup CSS de player (play/pause/stop)
   - Badge "Novidade"
   - Explicação da proteção na leitura (filtra texto oculto/suspeito antes de narrar)
7. **Grade de Recursos completa** — cards cobrindo: múltiplos formatos (PDF/TXT/DOCX/MD), zoom/modo noturno, favoritos, busca, miniaturas, sumário/outline, rotação de página, retomar leitura, seleção de texto
8. **Seção Grátis/Privacidade** — banner discreto só na home, zero anúncios na leitura, sem rastreamento, sem permissões desnecessárias, sem conta, 100% offline
9. **CTA final** — ponte de conversão + botão download
10. **Footer** — igual ao atual (privacidade, contato)

## Visual

- Mantém tema escuro + verde `#4ade80` como accent principal.
- Adiciona um accent secundário (tom âmbar ou ciano sutil) apenas para diferenciar visualmente a seção de estatísticas/TTS da seção do Detector de IA, evitando monotonia visual.
- Tipografia: Playfair Display (headers) + Jost (corpo), como hoje.
- Mockups (relatório de análise, player de TTS) construídos em HTML/CSS puro (divs, gradientes, ícones inline SVG), sem imagens externas.
- Scroll reveal animations via IntersectionObserver, como na versão atual.

## Fora de escopo

- `privacy_policy.html` não será alterado.
- Não usar screenshots reais do app (ficam como mockups ilustrativos).
- Não mencionar nomes de ferramentas/marcas de IA (ChatGPT, Claude, Gemini, SynthID, etc.) nem nas estatísticas nem na cópia de marketing.
