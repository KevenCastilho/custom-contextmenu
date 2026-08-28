# Custom Context Menu — POC (CodingNepal tutorial)

# Custom Context Menu — POC Tutorial (CodingNepal, 2023)

    2023

  Proof-of-concept educacional de context menu customizado com submenu "Share" (hover lateral), baseada no tutorial do **CodingNepal (YouTube)**. **3 arquivos apenas**: `index.html`, `style.css`, `script.js`. Demonstra `contextmenu` event override, viewport bounds calculation com auto-flip do submenu, CSS-only submenu hover. **Terceiros** — código tutorial, não production-ready. Zero backend, zero build, zero framework.

## Arquitetura: Single-Page Static (3 Arquivos)

```
0-POC/Custom_Context_Menu/
├── index.html      # Wrapper + menu structure + Unicons CDN + Google Fonts Poppins
├── style.css       # Gradient bg, flexbox center, absolute positioning, submenu hover CSS
└── script.js       # contextmenu event, viewport bounds, visibility toggle, click outside
```

  Fluxo: usuário right-click → `e.preventDefault()` bloqueia menu nativo → JS calcula `x,y` ajustando bounds → seta `wrapper.style.left/top` → `visibility: visible` → submenu "Share" abre via `:hover` CSS-only → click fora → `visibility: hidden`.

## Context Menu Override + Viewport Bounds (O Core Técnico)

```
// script.js
window.addEventListener('contextmenu', e => {
  e.preventDefault(); // Bloqueia menu nativo DO BROWSER INTEIRO

  let x = e.offsetX, y = e.offsetY;
  const winWidth = window.innerWidth;
  const winHeight = window.innerHeight;
  const cmWidth = contextMenu.offsetWidth;
  const cmHeight = contextMenu.offsetHeight;

  // Ajusta para não sair da viewport
  if (x + cmWidth + 5 > winWidth) x = winWidth - cmWidth - 5;
  if (y + cmHeight + 5 > winHeight) y = winHeight - cmHeight - 5;

  contextMenu.style.left = `${x}px`;
  contextMenu.style.top = `${y}px`;
  contextMenu.style.visibility = 'visible';
});

document.addEventListener('click', () => {
  contextMenu.style.visibility = 'hidden';
});
```

### Submenu Share Auto-Flip (Smart Positioning)

```
// script.js — verifica se submenu "Share" cabe à direita
const shareMenu = document.querySelector('.share-menu');
const shareBtn = document.querySelector('.share');

if (x + cmWidth + shareMenu.offsetWidth + 5 > winWidth) {
  // Inverte: submenu abre à ESQUERDA
  shareMenu.style.left = '-200px';
  shareMenu.style.right = 'auto';
} else {
  // Padrão: abre à DIREITA
  shareMenu.style.left = '200px';
  shareMenu.style.right = 'auto';
}
```

## CSS-Only Submenu Hover (Zero JS para Submenu)

```
/* style.css */
.share-menu {
  position: absolute;
  top: 0;
  left: 200px; /* ou -200px se invertido */
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.2s ease, transform 0.2s ease;
  transform: translateX(-10px);
}

.share:hover .share-menu {
  opacity: 1;
  pointer-events: auto;
  transform: translateX(0);
}
```

    - Transição suave `opacity 0.2s ease` + `transform translateX`

    - `pointer-events: none/auto` previne interação quando invisível

    - Zero JavaScript para abrir/fechar submenu — puro CSS

## HTML Structure

```

     Preview

       Share

         Twitter
         Instagram
         Dribbble
         Telegram

     Get Link
     Rename
     Delete

     Settings
```

## Dependencies CDN

    DependencyCDN

      Google Fonts Poppinsfonts.googleapis.com/css2?family=Poppins
      Unicons 4.0.0unicons.iconscout.com/release/v4.0.0/css/line.css

## Deploy

    1. Servir estático (Apache, Nginx, Netlify, Vercel, GitHub Pages, `python -m http.server`)

    2. Abrir `index.html`

## Limitações Críticas (Bloqueiam Uso em Produção)

    - **Bloqueia context menu nativo GLOBAL** — impede inspeção DevTools, copy/paste nativo, spellcheck, etc. em toda a página

    - **Acessibilidade ZERO** — sem ARIA roles (`role="menu"`, `role="menuitem"`), sem keyboard navigation (Esc, Arrow keys, Enter), sem focus management

    - **Submenu hover não touch-friendly** — não funciona em mobile/tablet (hover não existe)

    - **`visibility: hidden` não remove do flow** — elemento ainda ocupa espaço/layout

    - **Unicons CDN dependência externa** — falha offline, versão fixa v4.0.0 (2023)

    - **Google Fonts Poppins CDN** — dependência externa, bloqueia render se offline

    - **Zero cleanup event listeners** — memory leak se página SPA (não é o caso)

    - **Código não modular** — variáveis globais, funções soltas, sem IIFE/ESM

    - **Tutorial 2023** — práticas desatualizadas, sem manutenção

  Valor educacional: demonstra `contextmenu` API nativa + viewport bounds calculation + CSS-only submenu hover + auto-flip logic. Para uso real: refatoração completa seguindo **ARIA Authoring Practices - Menu Pattern** (roving tabindex, keyboard nav, focus trap, `role="menu"`), touch support (long-press), event delegation, modular ESM, fallback graceful (não bloquear menu nativo se devtools aberto), testes a11y (axe, screen readers).

    Terceiros (2023) — Tutorial CodingNepal (youtube.com/codingnepal). HTML5 + CSS3 (flexbox, gradient, transitions, absolute positioning) + Vanilla JS ES6 (contextmenu API, viewport bounds) + Google Fonts Poppins/Unicons 4.0.0 CDN. Zero backend, zero DB, zero build. Não production-ready.

