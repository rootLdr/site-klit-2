# Prompt — Hero "A rede viva que se cura sozinha" (KLIT)

> Aprovado pelo Leandro como conceito forte (guardar para outra sessão; não é a escolha da Seção 1).
> Gera: `docs/mockups/hero-rede-viva.html`

## Conceito
Animação central = malha de **nós conectados** (o logo da KLIT, vivo). História: detectar → isolar → corrigir falha, sem a operação parar. Mensagem = resiliência/continuidade.

- ~12–16 nós (alguns hubs maiores) ligados por arestas finas. Azul-claro `#A3C5F1` translúcido + glow suave. Nós "respiram" (escala/opacidade leve, lento).
- Pulsos de dados percorrem as arestas continuamente, ritmo calmo.
- A cada ~5–6s: um nó aleatório **falha** (âmbar/vermelho, escurece, arestas piscam); em ~1s a malha **reage** — pulso de correção dos vizinhos, caminho alternativo se acende (reroteamento), e o nó **volta ao verde/azul-claro**. Nunca apaga por inteiro. Elegante, contido.
- Canvas ou SVG, 60fps, requestAnimationFrame.
- **H1:** "Sua operação nunca para" — **Sub:** "Monitoramento contínuo que detecta, isola e corrige — antes de você sentir."

## Identidade KLIT (tokens + regras)
Mesmos tokens/casca padrão do design system KLIT (ver `docs/Claude-Design-System-01.md`):
- Tokens `:root` (navy/blue-pale/steel/g50, Manrope+Inter, ease-out `cubic-bezier(0.16,1,0.3,1)`).
- Hero navy `radial-gradient(120% 120% at 78% 0%, #1E2B40 0%, #0C121D 62%)`, textura pontilhada sutil mascarada.
- Movimento calmo/premium (140/240/420ms; reveal ~640ms). Sem roxo, sem gradiente berrante.
- Título em **caixa de frase** (NUNCA caixa alta), Manrope 800, gradiente animado claro `linear-gradient(100deg,#A3C5F1,#FFFFFF,#7EB3FF,#A3C5F1)` clip:text.
- Botões pílula: `.btn--inverse` (#A3C5F1 / texto navy) e `.btn--ghost` (transparente, borda translúcida).
- Respeitar `prefers-reduced-motion` (estado estático saudável).

## Casca padrão (idêntica nas variações)
Navbar fixa (blur + símbolo de nós + wordmark KLIT, links Serviços/Como funciona/Planos/Sobre, CTA "Falar com especialista") → cena central (~90%, max 1100px, ~46vh) → eyebrow "SERVIÇOS GERENCIADOS DE TI" → H1 → sub → CTAs (inverse "Falar com especialista" + ghost "Ver planos") → selos verdes (99,9% uptime · Resposta < 15min · Backup diário) → seção clara #F8FAFC "TI gerenciada de ponta a ponta" → scroll-driven sutil (scale 1→0.95, translateY 0→-3vh, opacity 1→0.5 no fim; gated por reduced-motion).
