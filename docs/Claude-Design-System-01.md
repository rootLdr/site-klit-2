# Claude Design System 01 — KLIT

> Transcrição do Design System que o Leandro criou no **Claude Design**
> (projeto `claude.ai/design/p/68a42b2a-590c-4245-93a9-3a7847b522b2`).
> O link exige login e não é acessível pelas ferramentas da sessão (403), então
> este arquivo é a **cópia de referência** para consulta nas próximas sessões.
>
> **Status:** ✅ **Completo** — 8 prints (Readme + Fundamentos visuais + Iconografia +
> Índice/manifesto + Regras de logo + Componentes Core + Notas de uso + os 3 cards de
> *foundation*: Cores, Espaçamento/Raios/Marca e Tipografia). Cruzado com o `klit.html`.

---

## KLIT — Design System

Sistema de design de **marca e produto** da KLIT, empresa de **serviços gerenciados
de TI** (Brasil, pt-BR). A KLIT entrega suporte, backup / proteção de dados e
monitoramento — com proposta de valor baseada em **qualidade comprovável**:
medida, reportada e continuamente aprimorada.

**Tom:** corporativo, confiável, técnico e premium — solidez e cuidado.
O movimento é **calmo e confiante**, inspirado em **Apple, Aesop e Cubitts** —
sutil, nunca espalhafatoso.

### Fontes (materiais de origem)
Construído a partir de um **brand kit fornecido pelo cliente**. Não houve codebase nem Figma.
- `uploads/klit.html` — o **Brand Kit canônico** da KLIT (paleta, tipografia, regras de logo, tom, estilo visual). **A referência de registro.**
- `uploads/asdasdasd.png` → `assets/klit-logo-color.png` — logo principal (símbolo azul + wordmark navy) para fundos claros.
- `uploads/fwfefw.png` → `assets/klit-logo-white.png` — logo reverso (branco) para fundos escuros.

> **Nota sobre fontes:** Manrope (display) e Inter (corpo) são Google Fonts open-source,
> carregadas via `tokens/fonts.css`. O brand kit menciona **Surgena** como display para
> relatórios — **não usada aqui** (sem licença web conhecida). Se houver licença de webfont
> da Surgena, ela pode substituir a Manrope no display.

---

## Fundamentos de conteúdo

- **Idioma.** Conteúdo principal em **pt-BR**. Rótulos técnicos de UI podem aparecer em inglês quando for convencional.
- **Voz.** Corporativa, confiante, técnica — mas **direta**. A KLIT explica *o que faz* e *como comprova*. Evitar hype e empilhamento de jargão. Começar pelo resultado (disponibilidade, dados protegidos, tranquilidade) e sustentar com o mecanismo (monitoramento, backup, relatórios).
- **Pessoa.** Falar direto com o cliente — **você / sua empresa**. A marca se refere a si como **KLIT** ou **nós**. Calorosa mas profissional; nunca informal demais.
- **Caixa.** **Caixa de frase** (sentence case) para títulos e botões — **não** Title Case, **não** CAIXA ALTA. Única exceção: **eyebrows / rótulos curtos** em caixa alta com tracking aberto (ex.: `SERVIÇOS GERENCIADOS`).
- **Emoji.** **Nenhum.** A marca é premium e técnica.
- **Números e provas.** A KLIT é orientada a evidências: SLAs, % de uptime, janelas de backup, tempos de resposta. Usar números reais e específicos; nunca inventar precisão. **Sempre combinar cor de status com um ícone** (acessibilidade + clareza).

### Exemplos de copy na voz KLIT
- **Eyebrow:** `SERVIÇOS GERENCIADOS DE TI`
- **Título:** "Sua infraestrutura monitorada, protegida e comprovada."
- **Subtítulo:** "Suporte, backup e monitoramento contínuo — com relatórios que mostram o resultado."
- **CTA:** "Falar com um especialista" · "Ver planos"
- **Reforço:** "Acompanhamento contínuo. Dados protegidos. Qualidade comprovável."

---

## Fundamentos visuais

- **Cor.** Base institucional **navy** (`#0C121D → #4B6387`) ancora a marca; destaque **azul-claro** (`#A3C5F1`, igual ao símbolo do logo) conduz CTAs, links e realces. Neutros são a rampa **Slate** (`#F8FAFC` página → `#0F172A` texto). Seções alternam **claro (cinza-50)** e **escuro (navy)** para criar ritmo. Como o azul de destaque é claro, sobre branco ele é combinado com `--blue-ink` (`#2E6BB8`) em texto/links para manter contraste; sobre navy, o azul-claro brilha como destaque.
- **Tipografia.** Display e títulos em **Manrope** (700–800, tracking fechado `-0.02em`); corpo e rótulos em **Inter** (400–600, altura de linha 1,6). Saltos generosos de tamanho criam hierarquia. **Eyebrows** são Inter 600 em caixa alta com tracking `+0.04em`.
- **Espaçamento e layout.** Escala **base-4** com bastante respiro. Largura máxima de conteúdo **~1200px**; colunas de leitura **~760px**. Seções recebem **~96px** de padding vertical. Limpo, desafogado, alinhado a uma grade.
- **Fundos.** Majoritariamente chapados — cards brancos sobre cinza-50, ou seções navy sólidas. **Sem gradientes chamativos, sem roxo, sem texturas carregadas.** Gradiente navy→navy-black muito sutil ou textura de grade pontilhada discreta são aceitáveis apenas em **heros escuras**. Imagens (quando usadas) tendem ao frio, limpo, corporativo — data centers, dashboards, equipes — nunca quentes ou granuladas.
- **Raios de canto.** Suaves, sem arredondar tudo em pílula: cards **10px** (`--radius-md`), inputs/botões **6–10px**, pílulas só para **tags/badges**. Nada de cantos retos, nada de bolha.
- **Cards.** Superfície branca, **borda hairline 1px** `--border` (cinza-300), `--radius-md` e **sombra sutil** (`0 1px 3px rgba(12,18,29,.08)`). A marca se apoia em **hairline + sombra leve**, não em elevação pesada. No hover, cards sobem suavemente (`--shadow-md`) e transladam ~2px para cima.
- **Sombras.** Baixo espalhamento e suaves. `xs`/`sm` para cards e inputs em repouso; `md` para hover/active; `lg` reservada para diálogos e popovers. Nunca duras ou escuras.
- **Bordas e divisórias.** Hairline (1px) cinza-300 no claro; sobre navy, hairline azul translúcida (`rgba(163,197,241,.22)`).
- **Movimento.** Calmo e premium. Easing padrão `cubic-bezier(0.16,1,0.3,1)` (assentamento desacelerado); durações **140ms** (rápido) / **240ms** (base) / **420ms** (lento). Hovers fazem **fade e sobem**, não quicam. Revelações ao rolar são fade-up gentil em **~640ms**. **Sempre respeitar `prefers-reduced-motion`.**
- **Estados de hover.** Botões primários escurecem levemente + sobem; secundários/ghost ganham fundo de leve tom azul; links vão para `--blue-ink` com sublinhado. Estados de clique descem ~1px e removem a elevação (compressão sutil), nunca virada brusca de cor.
- **Foco.** Anel visível de **3px** em `--focus-ring` (`rgba(126,179,255,.55)`) — acessibilidade é inegociável para público técnico/corporativo.
- **Transparência e blur.** Usados com parcimônia: headers fixos podem usar backdrop branco/navy com blur; overlays usam scrim navy a ~50%. **Não é uma marca de glassmorphism decorativo.**

---

## Iconografia

- **Sistema:** ícones de linha no **estilo Lucide** — traço de 1,5–2px, pontas/junções arredondadas, grade de 24px. (Brand kit: "Ícones de linha (estilo lucide), consistentes.")
- **Entrega:** Lucide disponível via CDN (`https://unpkg.com/lucide@latest`). SVGs inline nos cards copiam a mesma linguagem de traço. (O kit especifica o *estilo* Lucide, não um conjunto custom embutido.)
- **Cor:** ícones herdam a cor do texto; ícones de destaque usam `--blue-ink` no claro, `--blue-pale` no navy. Ícones de status usam os tons de status mais escuros para contraste.
- **Emoji:** nunca usado como ícone. Sem glifos unicode. Sempre SVGs de linha reais.
- **Símbolo do logo:** a marca de **"nós conectados" / molécula** é identidade de marca, **não um ícone** — não substituir em espaços de ícone.

---

## Índice / manifesto

**Raiz**
- `styles.css` — ponto de entrada global (consumidores linkam este arquivo). Apenas linhas `@import`.
- `readme.md` — este guia.
- `SKILL.md` — wrapper de Agent Skill.

**Tokens (`tokens/`)**
- `fonts.css` — Manrope + Inter (Google Fonts).
- `colors.css` — base navy, destaque azul, neutros, status + aliases semânticos.
- `typography.css` — famílias, pesos, escala, classes auxiliares.
- `spacing.css` — espaçamento base-4 + layout.
- `effects.css` — raios, sombras, movimento.

**Assets (`assets/`)**
- `klit-logo-color.png` — logo para fundos claros.
- `klit-logo-white.png` — logo para fundos escuros.

**Cards de foundation (`guidelines/`)** — populam a aba Design System: cores navy / destaque / neutros / status, tipografia de títulos e corpo, escala de espaçamento, raios e sombras, ambos os logos.

**Componentes (`components/`)**
- `core/` — Button, Badge, StatusPill, Card, Input, Eyebrow.

**UI kit (`ui_kits/website/`)** — Site institucional KLIT: hero, serviços, provas, CTA, footer.

**Templates (`templates/`)**
- `landing-page/` — landing page institucional pronta para copiar.

---

## Regras de uso do logo (do brand kit)

- Nunca distorcer proporções nem aplicar efeitos (sombra, contorno, gradiente).
- Fundo escuro → símbolo azul-claro (`#A3C5F1`) + wordmark branco (use `klit-logo-white.png`).
- Fundo claro → símbolo azul + wordmark navy (use `klit-logo-color.png`).
- Área de proteção mínima ao redor do logo = a altura do "k" minúsculo.
- Tamanho mínimo legível do símbolo ≈ **24px**.

---

## Componentes — Core
*(Botões, badges, status, inputs, cards)*

**Botões (visual):**
- `Falar com especialista` — **primary** (preenchimento navy)
- `Ver planos` — **secondary** (branco, borda hairline)
- `Saiba mais →` — **ghost** (só texto, ícone à direita)
- `Pequeno` — primary tamanho `sm`
- `Desativado` — estado disabled (cinza)

**Status e badges (visual):**
- `✓ Operacional` — status **success** (verde + check)
- `⚠ Atenção` — status **warning** (âmbar + triângulo)
- `⊗ Backup falhou` — status **error** (vermelho + x)
- `ⓘ Info` — badge info (azul-claro)
- `Novo` — badge **accent** (navy)
- `12` — badge **soft** (azul-claro)
- `Beta` — badge **neutral** (cinza)

**Input e Card (visual):**
- Input "E-mail corporativo" → placeholder `voce@empresa.com`
- Card: eyebrow `BACKUP` → título "Dados protegidos" → "Cópias automáticas e restauração testada."

### Usage notes for Claude (APIs dos componentes)

**`Badge`** — pílula pequena para contagens e rótulos curtos.
```jsx
<Badge>Novo</Badge>
<Badge variant="soft">12</Badge>
<Badge variant="neutral">Beta</Badge>
```
Variantes: `accent` (preenchimento navy), `soft` (tom azul-claro), `neutral` (cinza), `outline`.

**`Button`** — controle de ação principal; CTAs e ações de formulário em todas as telas.
```jsx
<Button variant="primary" size="md" onClick={...}>Falar com um especialista</Button>
<Button variant="secondary">Ver planos</Button>
<Button variant="ghost" iconRight={<ArrowIcon/>}>Saiba mais</Button>
<Button variant="inverse">Começar agora</Button>   {/* em seções navy */}
```
Variantes: `primary` (preenchimento navy, escurece + sobe no hover), `secondary` (branco, borda hairline), `ghost` (só texto, leve tom azul no hover), `inverse` (preenchimento azul-claro para fundos escuros). Tamanhos `sm | md | lg`. Passe `iconLeft` / `iconRight` como nós SVG estilo Lucide. Clique desce 1px.

**`Card`** — contêiner de superfície branca; bloco de construção central para painéis.
```jsx
<Card interactive padding={28}>
  <h3>Backup gerenciado</h3>
  <p>Cópias automáticas e restauração testada.</p>
</Card>
```
Borda hairline cinza-300 + `--radius-md` + sombra sutil. `interactive` adiciona leve elevação no hover.

**`Eyebrow`** — rótulo de destaque em caixa alta e tracking aberto, introduz um título de seção.
```jsx
<Eyebrow>Serviços gerenciados</Eyebrow>
<Eyebrow onDark>Por que a KLIT</Eyebrow>   {/* sobre navy */}
```
Inter 600, tracking `+0.04em`, caixa alta. `onDark` alterna para azul-claro.

**`Input`** — campo de texto com rótulo, anel de foco e erro opcional.
```jsx
<Input label="E-mail corporativo" type="email" placeholder="voce@empresa.com" />
<Input label="Domínio" hint="Sem https://" />
<Input label="Senha" type="password" error="Senha obrigatória" />
```
Foco mostra anel azul de 3px. `error` deixa a borda + texto de apoio em vermelho.

**`StatusPill`** — indicador de status; a cor é **SEMPRE** combinada com um ícone (regra de acessibilidade KLIT, nunca cor sozinha).
```jsx
<StatusPill status="success">Operacional</StatusPill>
<StatusPill status="warning" />              {/* usa o rótulo padrão */}
<StatusPill status="error">Backup falhou</StatusPill>
```
Status: `success | info | warning | error | neutral`. Usa o rótulo padrão se não houver children.

---

## Apêndice — Tokens recuperados do `klit.html` (106 tokens)

> Extraídos diretamente do HTML exportado (descomprimidos do bundle). Conjunto completo
> da fundação; servem de base para o `src/styles/tokens.css` do site Astro.

### Paleta (primitivos)
```css
--navy-black: #0C121D;  --navy-dark: #1E2B40;  --navy-mid: #334663;  --steel: #4B6387;
--blue-pale: #A3C5F1;   --blue-2: #7EB3FF;     --blue-3: #83A2CD;    --blue-ink: #2E6BB8;
--white: #FFFFFF;
--g50: #F8FAFC; --g100: #F1F5F9; --g200: #E2E8F0; --g300: #CBD5E1; --g400: #94A3B8;
--g500: #64748B; --g600: #475569; --g700: #334155; --g900: #0F172A;
/* obs: não há --g800 no export (degrau ausente) */
```

### Cor — semântico
```css
--ok: #22C55E;   --ok-bg: #DCFCE7;
--info: #A3C5F1; --info-bg: #E5EEFB;
--warn: #F59E0B; --warn-bg: #FEF3C7;
--err: #EF4444;  --err-bg: #FEE2E2;   --neutral: #94A3B8;
--surface-page: var(--g50);      --surface-card: var(--white);     --surface-sunken: var(--g100);
--surface-inverse: var(--navy-dark);  --surface-inverse-deep: var(--navy-black);
--text-strong: var(--g900);  --text-body: var(--g700);  --text-muted: var(--g600);
--text-subtle: var(--g400);  --text-inverse: var(--white);  --text-inverse-muted: #B7C4D6;
--text-link: var(--blue-ink);
--accent: var(--blue-pale);  --accent-strong: var(--blue-ink);  --accent-on-dark: var(--blue-pale);
--border: var(--g300);  --border-subtle: var(--g200);  --border-strong: var(--g400);
--border-inverse: rgba(163,197,241,0.22);  --focus-ring: rgba(126,179,255,0.55);
```

### Tipografia
```css
--font-display: 'Manrope', system-ui, -apple-system, 'Segoe UI', sans-serif;
--font-body:    'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
--fs-display: 56px; --fs-h1: 48px; --fs-h2: 36px; --fs-h3: 28px; --fs-h4: 20px;
--fs-body-lg: 18px; --fs-body: 16px; --fs-small: 13px; --fs-caption: 11px;
--fw-regular: 400; --fw-medium: 500; --fw-semibold: 600; --fw-bold: 700; --fw-extra: 800;
--lh-tight: 1.1; --lh-heading: 1.2; --lh-snug: 1.4; --lh-body: 1.6;
--ls-tight: -0.02em; --ls-normal: 0; --ls-wide: 0.04em;
```

### Espaçamento
```css
--space-0: 0; --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px;
--space-5: 20px; --space-6: 24px; --space-8: 32px; --space-10: 40px; --space-12: 48px;
--space-16: 64px; --space-20: 80px; --space-24: 96px; --space-32: 128px;
--gutter: 24px;
```

### Raio / Sombra
```css
--radius-xs: 4px; --radius-sm: 6px; --radius-md: 10px; --radius-lg: 16px; --radius-xl: 24px; --radius-pill: 999px;
--shadow-xs: 0 1px 2px rgba(12,18,29,0.06);
--shadow-sm: 0 1px 3px rgba(12,18,29,0.08);
--shadow-md: 0 4px 16px rgba(12,18,29,0.08);
--shadow-lg: 0 12px 32px rgba(12,18,29,0.12);
--shadow-focus: 0 0 0 3px var(--focus-ring);
```

### Layout / Motion
```css
--container-max: 1200px; --container-narrow: 760px; --section-pad-y: 96px;
--ease-out: cubic-bezier(0.16, 1, 0.3, 1);
--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
--ease-standard: cubic-bezier(0.4, 0, 0.2, 1);
--dur-fast: 140ms; --dur-base: 240ms; --dur-slow: 420ms; --dur-reveal: 640ms;
```

---

## Foundation cards (aba Design System) — nomes oficiais dos swatches

### Cores

**Azul de destaque — CTAs, links, realces** *(o destaque primário acompanha o logo)*
| Nome | Hex | Token |
|------|-----|-------|
| Azul Claro · primário | `#A3C5F1` | `--blue-pale` |
| Azul 2 · secundário | `#7EB3FF` | `--blue-2` |
| Azul 3 · suave | `#83A2CD` | `--blue-3` |
| Azul Tinta · texto/links | `#2E6BB8` | `--blue-ink` |

**Navy — base institucional** *(fundos navy profundos e seções escuras)*
| Nome | Hex | Token |
|------|-----|-------|
| Navy Black | `#0C121D` | `--navy-black` |
| Navy Escuro | `#1E2B40` | `--navy-dark` |
| Navy Médio | `#334663` | `--navy-mid` |
| Azul Aço | `#4B6387` | `--steel` |

**Neutros** *(fundos, cards, bordas, texto)*
| Nome | Hex | Token |
|------|-----|-------|
| Branco · cards | `#FFFFFF` | `--white` |
| Cinza 50 · página | `#F8FAFC` | `--g50` |
| Cinza 100 | `#F1F5F9` | `--g100` |
| Cinza 300 · borda | `#CBD5E1` | `--g300` |
| Cinza 600 · txt 2° | `#475569` | `--g600` |
| Cinza 900 · texto | `#0F172A` | `--g900` |

**Status** *(sempre combine cor com ícone — nunca cor sozinha)*
| Nome | Hex | Ícone |
|------|-----|-------|
| Sucesso | `#22C55E` | ✓ check |
| Info | `#A3C5F1` | ⓘ info |
| Alerta | `#F59E0B` | ⚠ triângulo |
| Erro | `#EF4444` | ⊗ x-circle |

### Raios e sombras
Raios: `sm 6` · `md 10` · `lg 16` · `pill` (999). Sombras: `sm` · `md` · `lg` (cantos suaves, elevação sutil).

### Escala de espaçamento (ritmo base-4)
`1·4` · `2·8` · `3·12` · `4·16` · `6·24` · `8·32` · `12·48` · `16·64` (px).

### Tipografia — espécimes
**Corpo e rótulos — Inter** (texto corrido, texto pequeno, eyebrow em caixa alta):
eyebrow `SERVIÇOS GERENCIADOS` · corpo Inter 16px / lh 1,6 · "Pequeno · 13px" para legendas, metadados, células de tabela e textos de apoio.

**Display e títulos — Manrope** (tracking fechado, peso confiante):
| Nível | Tamanho/Peso | Exemplo |
|-------|--------------|---------|
| Display | 56 / 800 | "TI gerenciada, comprovada" |
| H1 | 48 / 700 | "Infraestrutura confiável" |
| H2 | 36 / 700 | "Monitoramento e backup" |
| H3 | 28 / 600 | "Acompanhamento contínuo" |
| H4 | 20 / 500 | "Relatórios de nível de serviço" |

### Marca — logo (confirmado visualmente)
- **Símbolo:** marca de **"nós conectados" / molécula** — um nó maior conectado a nós menores por linhas/hastes (NÃO é a letra "K" das explorações antigas do Canva; é o símbolo de rede/integração).
- **Logo colorido (fundos claros):** símbolo **azul** + wordmark **navy** "KLIT" → `klit-logo-color.png`.
- **Logo branco (fundos escuros):** símbolo + wordmark **brancos** sobre navy → `klit-logo-white.png`. Área de proteção = altura do "k".
