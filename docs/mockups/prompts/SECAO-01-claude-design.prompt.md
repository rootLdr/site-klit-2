# Prompt para o Claude Design — Seção 1 (HERO) do site KLIT
# Conceito: "De um nó a uma rede"

> Cole este prompt no Claude Design (o design system KLIT já é o padrão da conta).

---

Crie a **HERO (Seção 1, a primeira tela ao abrir o site)** da landing page institucional da **KLIT**, usando o **design system KLIT** (tokens, fontes Manrope/Inter e componentes Button/Eyebrow já existentes — não redefina a marca).

O coração da seção é uma **animação central** que conta a história do negócio: **"de um nó a uma rede"** — a KLIT faz o cliente **crescer sem perder o controle**. Tom premium, calmo e confiante (nunca espalhafatoso).

## ESTRUTURA E DIMENSÕES

**Container `.hero`:**
- min-height: 100vh; position: relative; overflow: hidden
- background: `radial-gradient(120% 120% at 78% 0%, var(--navy-dark, #1E2B40) 0%, var(--navy-black, #0C121D) 62%)`
- cor do texto: clara (branco / `--text-inverse-muted`)
- display: flex; flex-direction: column; align-items: center; justify-content: center
- padding: 120px 24px 64px
- Textura sutil ao fundo: grade de pontos (`radial-gradient(var(--border-inverse) 1px, transparent 1px)`, background-size ~34px), opacidade ~0.5, mascarada com `radial-gradient(80% 70% at 72% 18%, #000 25%, transparent 78%)`.

**Conteúdo centralizado (um `.hero__inner`, max-width var(--container-max, 1200px)):**
1. A **cena animada** (canvas) — largura 90%, max 1100px, altura ~46vh.
2. Eyebrow, H1, subtítulo, CTAs e selos de confiança (abaixo da cena).

## A ANIMAÇÃO CENTRAL — "DE UM NÓ A UMA REDE" (o ponto mais importante)

Um **`<canvas>`** ocupando a cena, animado em **JavaScript vanilla** com `requestAnimationFrame` (60fps), dimensionado por `devicePixelRatio` para ficar nítido. A animação **cresce e reinicia em loop**:

1. **Início:** um **único nó** no centro (o "ponto" do logo da KLIT), pulsando suavemente com glow.
2. **Crescimento por etapas** (a cada ~350–500ms): nós existentes **brotam** novos nós conectados por arestas. Os nós se distribuem de forma **equilibrada e organizada** em órbitas/anéis concêntricos ao redor do centro (sem sobreposição, sensação de ordem — NÃO caótico). Cada nó novo surge com tween de escala em ease-out `cubic-bezier(0.16, 1, 0.3, 1)`.
3. **Nós:** círculos `var(--blue-pale, #A3C5F1)` com glow suave (sombra/blur radial). Alguns "hubs" levemente maiores.
4. **Arestas:** linhas finas translúcidas (`rgba(163,197,241,0.22)`). Ao nascer, a aresta se **desenha** do nó-pai até o novo nó.
5. **Pulsos de dados:** pequenos pontos (branco/azul-claro) percorrem as arestas continuamente, em ritmo calmo — a rede está "viva" e monitorada.
6. **Rede madura:** ao atingir ~18–22 nós, **segura ~2–2,5s** com tudo respirando/pulsando saudável (uma rede próspera e sob controle).
7. **Reset suave:** a rede **recolhe/desvanece gentilmente** de volta ao nó único (fade + colapso suave) e o loop recomeça.
8. **Acessibilidade:** respeitar `prefers-reduced-motion: reduce` → mostrar direto a **rede madura estática** (sem crescimento nem pulsos).

A sensação alvo: começar pequeno e **escalar com ordem e controle** — crescimento orgânico, porém organizado.

## TÍTULO E COPY (abaixo da cena, centralizados)

- **Eyebrow** (componente Eyebrow, ou Inter 600 caixa alta, tracking ~0.16em, cor `--blue-pale`): `SERVIÇOS GERENCIADOS DE TI`
- **H1** — Manrope 800, **caixa de frase** (NÃO caixa alta), `clamp(40px, 7vw, 84px)`, line-height ~1.04, letter-spacing -0.03em. Aplicar **gradiente animado** em cores claras:
  - `background: linear-gradient(100deg, #A3C5F1 0%, #FFFFFF 32%, #7EB3FF 60%, #A3C5F1 100%)`; background-size: 220% auto; `-webkit-background-clip: text; background-clip: text; color: transparent`; animação 9s ease-in-out infinite (background-position 0% → 100% → 0%).
  - Texto: **"Cresça sem perder o controle"**
- **Subtítulo** — Inter, `clamp(17px, 2.2vw, 20px)`, line-height 1.6, cor `--text-inverse-muted`, max-width 540px, centralizado:
  - **"Da primeira máquina ao parque inteiro — a KLIT escala sua TI com monitoramento contínuo."**

## CTAs (linha horizontal, gap 14px, abaixo do subtítulo)
- Botão 1 — componente **Button** `variant="inverse"` (preenchimento azul-claro, texto navy), tamanho lg, com ícone de seta à direita: **"Falar com especialista"**
- Botão 2 — **Button** `variant="ghost"` (transparente, borda translúcida, texto branco), tamanho lg: **"Ver planos"**

## SELOS DE CONFIANÇA (abaixo dos CTAs)
Linha com 3 itens, cada um com uma bolinha verde (`--ok, #22C55E`) + texto Inter 14px cor `--text-inverse-muted`:
- "99,9% uptime" · "Resposta < 15min" · "Backup diário"

## NAVBAR (fixa no topo)
- position: fixed; top: 0; width: 100%; z-index: 100
- background: `rgba(12,18,29,0.55)` + `backdrop-filter: saturate(160%) blur(14px)`; borda inferior `1px solid var(--border-inverse)`
- padding: 14px 32px; flex: logo à esquerda, links ao centro, CTA à direita
- **Logo:** o símbolo da KLIT (nós conectados) + wordmark "KLIT". Se não houver asset, desenhe um símbolo SVG de nós conectados (um nó grande + 2 menores ligados por linhas, em `--blue-pale`).
- **Links** (Inter 15px, cor `--text-inverse-muted`, hover branco): Serviços · Como funciona · Planos · Sobre (ocultar em telas estreitas)
- **CTA:** Button `variant="inverse"` tamanho sm: "Falar com especialista"

## SCROLL-DRIVEN (sutil!)
Conforme o usuário rola para baixo, o `.hero__inner` faz, de forma suave:
- scale 1 → 0.95
- translateY 0 → -3vh
- opacity 1 → 0.5 (nos últimos ~30% da saída)
Controlar via scroll listener com `requestAnimationFrame` (ou IntersectionObserver). Respeitar `prefers-reduced-motion`.

## TECH / DIRETRIZES
- Usar o **design system KLIT** (tokens CSS + componentes Button/Eyebrow + fontes Manrope/Inter já carregadas).
- A animação central em **`<canvas>` + JavaScript vanilla** (`requestAnimationFrame`, `devicePixelRatio`).
- Movimento calmo/premium: easing `cubic-bezier(0.16, 1, 0.3, 1)`; durações ~140/240/420ms; revelações ~640ms.
- **Sem** roxo, **sem** gradientes berrantes, **sem** texturas pesadas. Sóbrio, técnico, confiável.
- Garantir legibilidade do texto sobre a animação e bom desempenho.
