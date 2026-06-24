# Prompt — Hero "De um nó a uma rede" (KLIT)

> ✅ **Favorito do Leandro** entre as ideias de K/crescimento. Forte candidato à **Seção 1**.
> Gera: `docs/mockups/hero-no-a-rede.html`

## Conceito
Crescimento = escalar. Começa com **um único nó** (o ponto do logo) sozinho no centro. Ele **se ramifica**: brota um segundo nó, depois mais, conexões se formam, pulsos de dados começam a fluir, até virar uma **rede próspera e organizada** que preenche a cena. Crescimento orgânico mas controlado. Mensagem = comece pequeno, escale sem perder o controle.

## Animação central
- **Canvas** (recomendado), 60fps, requestAnimationFrame, devicePixelRatio para nitidez.
- Crescimento progressivo: a cada passo novos nós surgem a partir dos existentes com uma conexão (grafo/árvore que cresce), assentando em layout equilibrado (órbitas concêntricas). Nós azul-claro `#A3C5F1` com glow; arestas translúcidas; pulsos percorrendo.
- Ao amadurecer (~15–22 nós), segura ~2s tudo pulsando saudável, depois recolhe suavemente ao nó único e reinicia (loop). Tweening suave, ease-out.
- **H1:** "Cresça sem perder o controle" — **Sub:** "Da primeira máquina ao parque inteiro — a KLIT escala sua TI com monitoramento contínuo."

## Identidade KLIT (tokens + regras)
Mesmos tokens/casca padrão do design system KLIT (ver `docs/Claude-Design-System-01.md` e os mockups em `docs/mockups/`):
- Tokens `:root` (navy/blue-pale/steel/g50, Manrope+Inter, ease-out `cubic-bezier(0.16,1,0.3,1)`).
- Hero navy `radial-gradient(120% 120% at 78% 0%, #1E2B40 0%, #0C121D 62%)`, textura pontilhada sutil mascarada.
- Movimento calmo/premium (140/240/420ms; reveal ~640ms). Sem roxo, sem gradiente berrante.
- Título em **caixa de frase** (NUNCA caixa alta), Manrope 800, gradiente animado claro `linear-gradient(100deg,#A3C5F1,#FFFFFF,#7EB3FF,#A3C5F1)` clip:text.
- Botões pílula `.btn--inverse` (#A3C5F1 / texto navy) e `.btn--ghost` (transparente, borda translúcida).
- Respeitar `prefers-reduced-motion` (mostrar a rede madura estática).

## Casca padrão (idêntica nas variações)
Navbar fixa (blur + símbolo de nós + wordmark KLIT, links Serviços/Como funciona/Planos/Sobre, CTA "Falar com especialista") → cena central (~90%, max 1100px, ~46vh) → eyebrow "SERVIÇOS GERENCIADOS DE TI" → H1 → sub → CTAs (inverse "Falar com especialista" + ghost "Ver planos") → selos verdes (99,9% uptime · Resposta < 15min · Backup diário) → seção clara #F8FAFC "TI gerenciada de ponta a ponta" → scroll-driven sutil (scale 1→0.95, translateY 0→-3vh, opacity 1→0.5 no fim; gated por reduced-motion).
