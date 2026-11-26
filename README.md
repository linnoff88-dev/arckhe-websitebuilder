ï»¿# Construtor de Sites ê¢â¬â Gerador de Prompts IA

Uma ferramenta web que guia vocêÂª em 5 passos simples e gera um prompt otimizado para colar em qualquer builder de IA (Lovable, Bolt, v0 e outros).

**Demo:** [ARCKHÉ.vip](https://ARCKHÉ.vip)

---

## O que êÂ©

Em vez de escrever prompts do zero, vocêÂª preenche 5 campos e a ferramenta monta automaticamente um prompt estruturado e detalhado ê¢â¬â pronto para gerar um site completo com qualquer AI builder.

---

## Como funciona

| Passo | O que vocêÂª faz |
|---|---|
| **1 ê¢â¬â Para que êÂ© o site?** | Descreve livremente o propêÂ³sito do site |
| **2 ê¢â¬â Tipo de negêÂ³cio** | Escolhe entre 12 nichos ou digita o seu |
| **3 ê¢â¬â Estilo visual** | Seleciona entre 6 estilos com preview animado |
| **4 ê¢â¬â SeêÂ§êÂµes da pêÂ¡gina** | Adiciona, remove e reordena seêÂ§êÂµes com drag-and-drop |
| **5 ê¢â¬â Texto do botêÂ£o** | Define o CTA principal (ex: "Agendar Consulta") |

ApêÂ³s preencher, o prompt êÂ© gerado em tempo real. Clique em **Copiar Prompt** e cole em Lovable, Bolt, v0 ou qualquer outra ferramenta.

---

## Estilos disponêÂ­veis

| Estilo | DescriêÂ§êÂ£o |
|---|---|
| **Limpo & Moderno** | Fundo branco, tipografia nêÂ­tida, acentos azuis |
| **Ousado & Escuro** | Fundo quase preto, acentos violeta, alto contraste |
| **Quente & Natural** | Tons creme e êÂ¢mbar, sensaêÂ§êÂ£o orgêÂ¢nica e confiêÂ¡vel |
| **Divertido & Suave** | PastêÂ©is amarelos e lavanda, formas arredondadas |
| **Luxuoso & Elegante** | Preto quente, dourado/champagne, estilo premium |
| **Vibrante & Gradiente** | Roxo profundo, gradientes multi-cor, criativo e energêÂ©tico |

---

## SeêÂ§êÂµes disponêÂ­veis

Hero êÂ· Prova Social êÂ· Funcionalidades êÂ· Como Funciona êÂ· Depoimentos êÂ· PreêÂ§os êÂ· FAQ êÂ· FormulêÂ¡rio de Contato êÂ· Newsletter êÂ· EstatêÂ­sticas êÂ· Banner CTA êÂ· RodapêÂ©

---

## Stack

| Tecnologia | Uso |
|---|---|
| **React 18** | Framework principal |
| **Vite** | Build tool |
| **Tailwind CSS v3** | EstilizaêÂ§êÂ£o |
| **Framer Motion** | AnimaêÂ§êÂµes (drag-and-drop, transiêÂ§êÂµes, orbs) |
| **Lucide React** | êÂcones SVG |
| **Google Fonts** | Inter + JetBrains Mono |

100% client-side ê¢â¬â sem backend, sem banco de dados, sem autenticaêÂ§êÂ£o.

---

## Estrutura do projeto

```
src/
ê¢âÅê¢ââ¬ê¢ââ¬ components/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ BackgroundOrbs.jsx        # Blobs animados do hero
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ CommunityIllustration.jsx # IlustraêÂ§êÂ£o SVG animada da comunidade
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ CopyButton.jsx            # BotêÂ£o com rainbow border + feedback
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ Divider.jsx               # Separador com glow hover
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ MockupPreview.jsx         # Preview visual de cada estilo (JSX puro)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ NicheSelector.jsx         # Grid de nichos + input livre
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ PromptDisplay.jsx         # Caixa expansêÂ­vel + contador de palavras
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ SectionManager.jsx        # Drag-and-drop de seêÂ§êÂµes
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ StepHeader.jsx            # Badge numerado + têÂ­tulo de step
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ StylePicker.jsx           # Grid de cards de estilo
ê¢âÅê¢ââ¬ê¢ââ¬ data/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ niches.js                 # 12 nichos com emoji
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ sections.js               # 12 tipos de seêÂ§êÂ£o com êÂ­cones lucide
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ styles.js                 # 6 estilos visuais com paletas de cores
ê¢âÅê¢ââ¬ê¢ââ¬ utils/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ generatePrompt.js         # FunêÂ§êÂ£o pura de geraêÂ§êÂ£o do prompt
ê¢ââê¢ââ¬ê¢ââ¬ index.css                     # Tokens CSS, animaêÂ§êÂµes shimmer/rainbow
```

---

## Rodando localmente

```bash
# Clonar o repositêÂ³rio
git clone https://github.com/linnoff88-dev/websitebuilder.git
cd websitebuilder

# Instalar dependêÂªncias
npm install

# Iniciar servidor de desenvolvimento
npm run dev
# ê¢â â http://localhost:5173

# Build de produêÂ§êÂ£o
npm run build

# Preview do build
npm run preview
```

---

## Design

### Tokens CSS

```css
--bg:           #0c0c10   /* Fundo da pêÂ¡gina */
--surface:      #16161c   /* Cards e superfêÂ­cies */
--accent:       #8b6cff   /* Roxo principal */
--text:         #f2f2f5   /* Texto primêÂ¡rio */
--text-muted:   #b8b8c4   /* Texto secundêÂ¡rio */
--input-bg:     #111116   /* Fundo dos inputs */
```

### AnimaêÂ§êÂµes CSS customizadas

- **Shimmer** ê¢â¬â gradiente animado no têÂ­tulo principal
- **Rainbow border** ê¢â¬â borda cêÂ´nica rotativa com `@property --angle` (CSS Houdini)
- **Rainbow strip** ê¢â¬â linha 2px com gradiente em movimento
- **Pulse dot** ê¢â¬â indicador verde pulsante de status

---

## Estrutura do prompt gerado

O prompt êÂ© sempre gerado em inglêÂªs para mêÂ¡xima compatibilidade com os AI builders:

```
Build me a beautiful, complete, single-page website.

**What it's for:** [descriêÂ§êÂ£o do usuêÂ¡rio]
**Type of business:** [nicho selecionado]
**Main button text:** "[CTA]"

**Visual style:** [estilo] ê¢â¬â [descriêÂ§êÂ£o detalhada da paleta]

Pick a color palette that feels right for this type of business...

**Page sections (build them in this order):**
1. Hero ê¢â¬â Full-width hero with bold headline, CTA button...
2. ...

**Important:**
- Make it fully responsive
- Use real, realistic placeholder text ê¢â¬â not lorem ipsum
- Add smooth, subtle animations
- Use React with Tailwind CSS
```

---

## Comunidade

Quer ir mais fundo em IA, automaêÂ§êÂµes e sites que funcionam de verdade?

**[ARCKHÉ.vip](https://ARCKHÉ.vip)**

---

## LicenêÂ§a

MIT

---

Projeto  - ARCKHÉe