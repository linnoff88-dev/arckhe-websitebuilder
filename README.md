# Construtor de Sites â€” Gerador de Prompts IA

Uma ferramenta web que guia vocÃª em 5 passos simples e gera um prompt otimizado para colar em qualquer builder de IA (Lovable, Bolt, v0 e outros).

**Demo:** [inema.vip](https://inema.vip)

---

## O que Ã©

Em vez de escrever prompts do zero, vocÃª preenche 5 campos e a ferramenta monta automaticamente um prompt estruturado e detalhado â€” pronto para gerar um site completo com qualquer AI builder.

---

## Como funciona

| Passo | O que vocÃª faz |
|---|---|
| **1 â€” Para que Ã© o site?** | Descreve livremente o propÃ³sito do site |
| **2 â€” Tipo de negÃ³cio** | Escolhe entre 12 nichos ou digita o seu |
| **3 â€” Estilo visual** | Seleciona entre 6 estilos com preview animado |
| **4 â€” SeÃ§Ãµes da pÃ¡gina** | Adiciona, remove e reordena seÃ§Ãµes com drag-and-drop |
| **5 â€” Texto do botÃ£o** | Define o CTA principal (ex: "Agendar Consulta") |

ApÃ³s preencher, o prompt Ã© gerado em tempo real. Clique em **Copiar Prompt** e cole em Lovable, Bolt, v0 ou qualquer outra ferramenta.

---

## Estilos disponÃ­veis

| Estilo | DescriÃ§Ã£o |
|---|---|
| **Limpo & Moderno** | Fundo branco, tipografia nÃ­tida, acentos azuis |
| **Ousado & Escuro** | Fundo quase preto, acentos violeta, alto contraste |
| **Quente & Natural** | Tons creme e Ã¢mbar, sensaÃ§Ã£o orgÃ¢nica e confiÃ¡vel |
| **Divertido & Suave** | PastÃ©is amarelos e lavanda, formas arredondadas |
| **Luxuoso & Elegante** | Preto quente, dourado/champagne, estilo premium |
| **Vibrante & Gradiente** | Roxo profundo, gradientes multi-cor, criativo e energÃ©tico |

---

## SeÃ§Ãµes disponÃ­veis

Hero Â· Prova Social Â· Funcionalidades Â· Como Funciona Â· Depoimentos Â· PreÃ§os Â· FAQ Â· FormulÃ¡rio de Contato Â· Newsletter Â· EstatÃ­sticas Â· Banner CTA Â· RodapÃ©

---

## Stack

| Tecnologia | Uso |
|---|---|
| **React 18** | Framework principal |
| **Vite** | Build tool |
| **Tailwind CSS v3** | EstilizaÃ§Ã£o |
| **Framer Motion** | AnimaÃ§Ãµes (drag-and-drop, transiÃ§Ãµes, orbs) |
| **Lucide React** | Ãcones SVG |
| **Google Fonts** | Inter + JetBrains Mono |

100% client-side â€” sem backend, sem banco de dados, sem autenticaÃ§Ã£o.

---

## Estrutura do projeto

```
src/
â”œâ”€â”€ components/
â”‚   â”œâ”€â”€ BackgroundOrbs.jsx        # Blobs animados do hero
â”‚   â”œâ”€â”€ CommunityIllustration.jsx # IlustraÃ§Ã£o SVG animada da comunidade
â”‚   â”œâ”€â”€ CopyButton.jsx            # BotÃ£o com rainbow border + feedback
â”‚   â”œâ”€â”€ Divider.jsx               # Separador com glow hover
â”‚   â”œâ”€â”€ MockupPreview.jsx         # Preview visual de cada estilo (JSX puro)
â”‚   â”œâ”€â”€ NicheSelector.jsx         # Grid de nichos + input livre
â”‚   â”œâ”€â”€ PromptDisplay.jsx         # Caixa expansÃ­vel + contador de palavras
â”‚   â”œâ”€â”€ SectionManager.jsx        # Drag-and-drop de seÃ§Ãµes
â”‚   â”œâ”€â”€ StepHeader.jsx            # Badge numerado + tÃ­tulo de step
â”‚   â””â”€â”€ StylePicker.jsx           # Grid de cards de estilo
â”œâ”€â”€ data/
â”‚   â”œâ”€â”€ niches.js                 # 12 nichos com emoji
â”‚   â”œâ”€â”€ sections.js               # 12 tipos de seÃ§Ã£o com Ã­cones lucide
â”‚   â””â”€â”€ styles.js                 # 6 estilos visuais com paletas de cores
â”œâ”€â”€ utils/
â”‚   â””â”€â”€ generatePrompt.js         # FunÃ§Ã£o pura de geraÃ§Ã£o do prompt
â””â”€â”€ index.css                     # Tokens CSS, animaÃ§Ãµes shimmer/rainbow
```

---

## Rodando localmente

```bash
# Clonar o repositÃ³rio
git clone https://github.com/inematds/websitebuilder.git
cd websitebuilder

# Instalar dependÃªncias
npm install

# Iniciar servidor de desenvolvimento
npm run dev
# â†’ http://localhost:5173

# Build de produÃ§Ã£o
npm run build

# Preview do build
npm run preview
```

---

## Design

### Tokens CSS

```css
--bg:           #0c0c10   /* Fundo da pÃ¡gina */
--surface:      #16161c   /* Cards e superfÃ­cies */
--accent:       #8b6cff   /* Roxo principal */
--text:         #f2f2f5   /* Texto primÃ¡rio */
--text-muted:   #b8b8c4   /* Texto secundÃ¡rio */
--input-bg:     #111116   /* Fundo dos inputs */
```

### AnimaÃ§Ãµes CSS customizadas

- **Shimmer** â€” gradiente animado no tÃ­tulo principal
- **Rainbow border** â€” borda cÃ´nica rotativa com `@property --angle` (CSS Houdini)
- **Rainbow strip** â€” linha 2px com gradiente em movimento
- **Pulse dot** â€” indicador verde pulsante de status

---

## Estrutura do prompt gerado

O prompt Ã© sempre gerado em inglÃªs para mÃ¡xima compatibilidade com os AI builders:

```
Build me a beautiful, complete, single-page website.

**What it's for:** [descriÃ§Ã£o do usuÃ¡rio]
**Type of business:** [nicho selecionado]
**Main button text:** "[CTA]"

**Visual style:** [estilo] â€” [descriÃ§Ã£o detalhada da paleta]

Pick a color palette that feels right for this type of business...

**Page sections (build them in this order):**
1. Hero â€” Full-width hero with bold headline, CTA button...
2. ...

**Important:**
- Make it fully responsive
- Use real, realistic placeholder text â€” not lorem ipsum
- Add smooth, subtle animations
- Use React with Tailwind CSS
```

---

## Comunidade

Quer ir mais fundo em IA, automaÃ§Ãµes e sites que funcionam de verdade?

**[inema.vip](https://inema.vip)**

---

## LicenÃ§a

MIT

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe