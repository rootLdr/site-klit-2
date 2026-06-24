# Prompt — Hero "Do caos ao controle" (KLIT)

> Aprovado pelo Leandro como conceito forte (guardar para outra sessão; não é a escolha da Seção 1).
> Gera: `docs/mockups/hero-caos-controle.html`

## Conceito
Animação central = transformação em loop: fragmentos de TI caóticos que **se organizam sozinhos** num painel limpo sob o monitoramento da KLIT. Mensagem = a KLIT transforma caos em ordem (o "antes e depois").

- **Canvas**, ~50–70 fragmentos pequenos (retângulos finos tipo "linhas de log" e/ou pontos).
- **Fase A (caos, ~2,5s):** fragmentos espalhados, tremendo/derivando, dim/dessaturados (cinza-azulado, flecos âmbar sutis) — TI sem gestão.
- **Transição (~1,5s, ease-out):** onda calma de monitoramento atravessa; fragmentos **assentam** numa GRADE ordenada (painel/linhas de status alinhadas), virando azul-claro `#A3C5F1` / verde `#22C55E`.
- **Hold (~2s)** no estado ordenado, depois volta gentilmente ao caos (loop). Tweening suave (lerp/ease) entre posição aleatória e posição-alvo.
- 60fps, rAF, canvas com devicePixelRatio.
- **H1:** "Do caos ao controle" — **Sub:** "A KLIT organiza, monitora e comprova — sua TI sob controle, todos os dias."

## Identidade KLIT (tokens + regras)
Mesmos tokens/casca padrão do design system KLIT (ver `docs/Claude-Design-System-01.md`):
- Tokens `:root` (navy/blue-pale/steel/g50, Manrope+Inter, ease-out `cubic-bezier(0.16,1,0.3,1)`).
- Hero navy `radial-gradient(120% 120% at 78% 0%, #1E2B40 0%, #0C121D 62%)`, textura pontilhada sutil mascarada.
- Movimento calmo/premium. Sem roxo, sem gradiente berrante.
- Título em **caixa de frase**, Manrope 800, gradiente animado claro clip:text.
- Botões pílula `.btn--inverse` / `.btn--ghost`.
- Respeitar `prefers-reduced-motion` → mostrar direto o estado ORDENADO (sem loop caótico).

## Casca padrão (idêntica nas variações)
Navbar fixa (blur + símbolo de nós + wordmark KLIT, links Serviços/Como funciona/Planos/Sobre, CTA "Falar com especialista") → cena central (~90%, max 1100px, ~46vh) → eyebrow "SERVIÇOS GERENCIADOS DE TI" → H1 → sub → CTAs (inverse + ghost) → selos verdes → seção clara #F8FAFC → scroll-driven sutil (scale/translate/opacity; gated por reduced-motion).
