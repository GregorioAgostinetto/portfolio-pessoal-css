# DIAGRAMA EXPLICATIVO — PORTFÓLIO PESSOAL (GREGÓRIO)

Este documento explica a estrutura HTML, o script de navegação e todas as regras CSS reais utilizadas no projeto.

---

# 1. ESTRUTURA DOS ARQUIVOS

```mermaid
flowchart TD
    A[portfolio-pessoal/] --> B[index.html]
    A --> C[css/style.css]
    A --> D[diagrama.md]
    A --> E[README.md]
    A --> F[fonts/ - opcional]
    A --> G[images/ - opcional]

    B --> H[Estrutura semântica, conteúdo e JS do menu]
    C --> I[Variáveis, layout, animações, responsividade e impressão]
```

- **`index.html`:** contém toda a estrutura semântica da página, textos, links e o script JavaScript para abertura/fechamento do menu mobile.
- **`css/style.css`:** controla fontes locais (`@font-face`), variáveis de cores (`:root`), layouts em Grid/Flexbox/Columns, gradientes, animações, acessibilidade e estilos de impressão.
- **`fonts/` (referenciada no CSS):** pasta esperada para os arquivos `SpaceGrotesk-VariableFont_wght.woff2` e `Inter-VariableFont_slnt,wght.woff2` (caso não existam, o navegador usa as fontes alternativas `Space Grotesk`, `Inter` e `Arial`).

---

# 2. ESTRUTURA HTML (`index.html`)

```mermaid
flowchart TD
    A[html lang="pt-BR"] --> B[head]
    A --> C[body]

    B --> D[meta charset, viewport, description]
    B --> E[title: Gregório | Desenvolvedor em formação]
    B --> F[link rel="stylesheet" href="css/style.css"]

    C --> G[header.cabecalho #inicio]
    C --> H[main]
    C --> I[footer.rodape]
    C --> J[script - Menu Mobile]

    G --> K[nav.navegacao.container]
    K --> L[a.logo]
    K --> M[button#menu-toggle.menu-toggle]
    K --> N[ul#menu.menu]
```

## 2.1. Tags HTML utilizadas no projeto

| Tag | Onde é usada no projeto | Função |
|---|---|---|
| `<!DOCTYPE html>` | Linha 1 | Define o documento como HTML5. |
| `<html lang="pt-BR">` | Elemento raiz | Inicia o documento e define o idioma como português do Brasil. |
| `<head>` | Cabeçalho do documento | Guarda metadados, título e importação do CSS. |
| `<meta>` | Dentro de `<head>` | Define codificação `UTF-8`, responsividade (`viewport`) e descrição (`description`). |
| `<title>` | Dentro de `<head>` | Define o título da aba: *Gregório \| Desenvolvedor em formação*. |
| `<link>` | Dentro de `<head>` | Conecta `css/style.css` ao HTML. |
| `<body>` | Corpo do documento | Contém toda a interface visível e o `<script>` final. |
| `<header>` | Topo (`.cabecalho#inicio`) | Cabeçalho fixo (`sticky`) com logotipo e menu. |
| `<nav>` | Dentro do `<header>` | Barra de navegação principal (`aria-label="Navegação principal"`). |
| `<main>` | Conteúdo central | Agrupa todas as 7 seções principais do portfólio. |
| `<section>` | Dentro de `<main>` | Divide o conteúdo em: Hero, Sobre, Projetos, Habilidades, Interesses, Contato e Impressão. |
| `<div>` | Contêineres internos | Agrupa blocos visuais (`.hero-conteudo`, `.codigo-card`, `.projeto-info`, etc.). |
| `<article>` | Projetos e Interesses | Representa cartões independentes (`.projeto-card` e `.interesse-card`). |
| `<h1>` | Seção Hero | Título principal: *"Olá, eu sou Gregório."* |
| `<h2>` | Hero e títulos de seção | Subtítulo do Hero e títulos das seções (`#sobre`, `#projetos`, etc.). |
| `<h3>` | Cartões | Títulos dos projetos, habilidades e interesses. |
| `<p>` | Textos e etiquetas | Parágrafos descritivos, sobretítulos (`.etiqueta`, `.sobretitulo`) e avisos. |
| `<a>` | Navegação e botões | Links internos de âncora (`#projetos`, `#inicio`) e externos (GitHub, LinkedIn, `mailto:`). |
| `<button>` | Menu e Impressão | Botão hambúrguer (`#menu-toggle`) e botão de impressão (`onclick="window.print()"`). |
| `<span>` | Detalhes inline | Destaques coloridos no texto, indicador verde (`.ponto`), ícones e etiquetas de tags. |
| `<ul>` e `<li>` | Menu de navegação | Lista de links do menu principal (`#menu`). |
| `<i>` | `.janela-topo` | Os 3 círculos coloridos (vermelho, amarelo e verde) no topo do card de código. |
| `<pre>` e `<code>` | `.codigo-card` | Exibe o bloco formatado do objeto JavaScript `desenvolvedor`. |
| `<strong>` | `.projeto-imagem` | Símbolos centrais dos cards de projetos (`{ }`, `✕`, `○`, `</>`). |
| `<footer>` | Base (`.rodape`) | Rodapé com logo, créditos (*2026*) e link *Voltar ao topo ↑*. |
| `<script>` | Final do `<body>` | Controla a abertura e fechamento do menu mobile (`#menu-toggle`). |

## 2.2. Organização das seções dentro de `<main>`

```mermaid
flowchart TD
    A[main] --> B[section.hero.container]
    A --> C[section#sobre.secao.container]
    A --> D[section#projetos.secao.secao-alternativa]
    A --> E[section#habilidades.secao.container]
    A --> F[section#interesses.secao.secao-alternativa]
    A --> G[section#contato.secao.container.contato]
    A --> H[section.imprimir.container]

    B --> B1[div.hero-conteudo]
    B --> B2[div.hero-visual - orbs + developer.js]

    D --> D1[article.projeto-card.projeto-destaque - API Catálogo de Jogos]
    D --> D2[article.projeto-card - Jogo da Velha]
    D --> D3[article.projeto-card - Exercícios em PHP]

    E --> E1[8 cards .habilidade: HTML, CSS, PHP, Python, JS, MongoDB, Git/GitHub, ChatGPT/Gemini]

    F --> F1[3 cards .interesse-card: Música, Instrumentos musicais, Tecnologia]
```

- **Hero (`.hero`):** apresentação inicial com status (*DESENVOLVEDOR EM FORMAÇÃO*), botões de ação e card decorativo simulando um editor de código (`developer.js`).
- **Sobre (`#sobre`):** biografia dividida em três parágrafos formatados em duas colunas no desktop.
- **Projetos (`#projetos`):** vitrine com 3 `<article class="projeto-card">` (API de Catálogo de Jogos com Node.js/Express/MongoDB, Jogo da Velha em Python e Exercícios em PHP).
- **Habilidades (`#habilidades`):** grade com 8 cartões técnicos (`.habilidade`).
- **Interesses (`#interesses`):** layout assimétrico com título à esquerda e 3 cartões de interesses pessoais à direita.
- **Contato (`#contato`):** seção centralizada com links para GitHub, LinkedIn e e-mail.
- **Impressão (`.imprimir`):** faixa com botão que aciona `window.print()` para imprimir ou salvar em PDF.

## 2.3. Classes, IDs, atributos e eventos

| Atributo / Código | Exemplo no HTML | Explicação |
|---|---|---|
| `class="container"` | `<div class="navegacao container">` | Centraliza o conteúdo com largura máxima de `1120px` ou `90%` da tela. |
| `id="inicio"`, `#sobre`, `#projetos`, `#habilidades`, `#interesses`, `#contato` | `<section id="sobre">` | Âncoras de navegação interna usadas pelos links do `<nav>` e botões. |
| `id="menu-toggle"` e `id="menu"` | `<button id="menu-toggle">` | Identificadores capturados pelo `document.querySelector` no JavaScript. |
| `aria-label` e `aria-expanded` | `aria-expanded="false"` | Atributos de acessibilidade que informam leitores de tela sobre o estado do menu mobile. |
| `target="_blank"` | `<a href="[https://github.com/](https://github.com/)..." target="_blank">` | Abre links externos (GitHub e LinkedIn) em uma nova aba. |
| `rel="noopener noreferrer"` | Nos links externos | Evita vulnerabilidades de segurança (`tabnabbing`) ao abrir abas externas. |
| `type="button"` e `onclick="window.print()"` | `<button ... onclick="window.print()">` | Evita envio de formulário e dispara a janela de impressão do navegador. |

## 2.4. Interatividade JavaScript (Menu Mobile)

No final do `index.html`, há um bloco `<script>` que adiciona dois comportamentos:
1. Ao clicar em `#menu-toggle`, alterna a classe `.menu-aberto` na lista `#menu` e atualiza o atributo `aria-expanded` (`true` ou `false`).
2. Ao clicar em qualquer link interno (`.menu a`), remove a classe `.menu-aberto` e redefine `aria-expanded="false"`, fechando o menu automaticamente após a escolha.

---

# 3. ESTRUTURA CSS (`css/style.css`)

```mermaid
flowchart TD
    A[css/style.css] --> B[1. @font-face - Fontes Locais]
    A --> C[2. :root - Variáveis de Cores]
    A --> D[3. Reset e Estilos Globais]
    A --> E[4. Cabeçalho e Navegação Sticky]
    A --> F[5. Hero, Orbs e Card de Código]
    A --> G[6. Seções e Sobre Mim - Columns]
    A --> H[7. Grade de Projetos - Grid 3 col]
    A --> I[8. Habilidades e Interesses]
    A --> J[9. Contato, Impressão e Rodapé]
    A --> K[10. @media max-width: 850px e 600px]
    A --> L[11. @media prefers-reduced-motion]
    A --> M[12. @page e @media print]
```

---

# 4. EXPLICAÇÃO DETALHADA DOS CÓDIGOS CSS

## 4.1. Fontes personalizadas (`@font-face`)

```css
@font-face {
    font-family: "Space Grotesk Local";
    src: url("../fonts/SpaceGrotesk-VariableFont_wght.woff2") format("woff2");
    font-weight: 300 700;
    font-style: normal;
    font-display: swap;
}

@font-face {
    font-family: "Inter Local";
    src: url("../fonts/Inter-VariableFont_slnt,wght.woff2") format("woff2");
    font-weight: 100 900;
    font-style: normal;
    font-display: swap;
}
```

- Registra duas fontes variáveis locais: `"Space Grotesk Local"` (usada em títulos, logo e símbolos de projetos) e `"Inter Local"` (usada no corpo do texto).
- `font-display: swap`: exibe imediatamente uma fonte alternativa (`Space Grotesk`, `Inter` ou `Arial`) enquanto a fonte personalizada carrega ou caso os arquivos `.woff2` não estejam na pasta `fonts/`.

## 4.2. Variáveis CSS (`:root`)

```css
:root {
    --fundo: #0B0B12;
    --superficie: #151521;
    --superficie-clara: #1D1D2B;
    --roxo: #8B5CF6;
    --azul: #3B82F6;
    --texto: #FFFFFF;
    --texto-suave: #A1A1AA;
    --borda: rgba(255, 255, 255, 0.09);
}
```

- Centraliza a paleta escura do portfólio.
- Essas variáveis também são sobrescritas dentro de `@media print` para transformar o fundo em branco (`#FFFFFF`) e os textos em preto (`#111111`) na hora de imprimir.

## 4.3. Seletores CSS reais do projeto

| Tipo de Seletor | Exemplo real em `style.css` | Função |
|---|---|---|
| Universal | `*` | Zera `margin` e `padding`, define `box-sizing: border-box` e `scroll-behavior: smooth`. |
| Elemento | `body`, `a`, `button` | Estiliza tags base da página. |
| Classe | `.container`, `.projeto-card` | Estiliza componentes reutilizáveis. |
| ID | `#menu-toggle` | Define `color: rgb(255, 255, 255);` no botão do menu. |
| Agrupado | `h1, h2, h3, p` / `.etiqueta, .sobretitulo, .projeto-tipo` | Aplica regras compartilhadas a múltiplos seletores. |
| Descendente | `.hero h1 span`, `.menu a` | Estiliza elementos internos de um bloco específico. |
| Filho direto (`>`) | `.projeto-info > p:not(.projeto-tipo)`, `.interesse-card > span` | Seleciona apenas filhos diretos, evitando afetar elementos aninhados. |
| Pseudoclasse estrutural | `.janela-topo i:nth-child(2)` e `:nth-child(3)` | Pinta a 2ª bolinha de amarelo (`#FBBF24`) e a 3ª de verde (`#4ADE80`). |
| Pseudoclasse de estado | `.botao:hover`, `.projeto-card:hover`, `.link-projeto:hover span` | Cria efeitos interativos ao passar o mouse. |
| Negação (`:not()`) | `.projeto-info > p:not(.projeto-tipo)` | Aplica altura mínima (`78px`) apenas ao parágrafo de descrição do projeto, ignorando o parágrafo `.projeto-tipo`. |

## 4.4. Formatos de cores utilizados

| Formato | Exemplo real em `style.css` | Onde aparece |
|---|---|---|
| **HEX** | `#0B0B12`, `#8B5CF6`, `#22C55E` | Variáveis `:root`, ponto verde de status e textos. |
| **RGB** | `rgb(255, 255, 255)` | Regra do seletor `#menu-toggle`. |
| **RGBA** | `rgba(11, 11, 18, 0.88)`, `rgba(255, 255, 255, 0.09)` | Fundo translúcido do `.cabecalho` (com `backdrop-filter: blur(16px)`) e bordas sutis. |
| **Nomeada** | `white`, `transparent` | Barras do `.menu-toggle` e borda base do `.codigo-card`. |
| **currentColor** | `color: currentColor;` | Faz a tag `<a>` herdar automaticamente a cor do elemento pai. |

## 4.5. Gradientes e múltiplos backgrounds

O projeto aplica gradientes em diversos pontos:
1. **Múltiplos backgrounds no `.hero`:** combina dois `radial-gradient` (luzes difusas roxa e azul) sobre um `linear-gradient(135deg, #0B0B12 0%, #10101D 100%)`.
2. **Botão principal (`.botao-principal`):** `linear-gradient(100deg, #7C3AED, #3B82F6)` (escurece no `:hover`).
3. **Cards de projetos (`.imagem-api`, `.imagem-python`, `.imagem-php`):** três gradientes lineares distintos em `135deg`.
4. **Rodapé (`.rodape`):** `linear-gradient(100deg, #171126, #101827, #0B0B12)`.

## 4.6. Sistemas de Layout (Grid, Flexbox e CSS Columns)

- **CSS Grid (`display: grid`):**
  - `.hero`: `grid-template-columns: 1.1fr 0.9fr;` (divide apresentação e card de código).
  - `.grade-projetos`: `grid-template-columns: repeat(3, 1fr);` (3 colunas de projetos no desktop).
  - `.grade-habilidades`: `grid-template-columns: repeat(2, 1fr);` (2 colunas de habilidades).
  - `.interesses-layout`: `grid-template-columns: 0.8fr 1.2fr;`.
  - `.hero-visual` e `.habilidade-icone`: usam `display: grid; place-items: center;` para centralização rápida.
- **Flexbox (`display: flex`):**
  - Usado em `.navegacao`, `.menu`, `.etiqueta`, `.botoes`, `.contato-links`, `.janela-topo`, `.projeto-imagem`, `.tags`, `.habilidade`, `.interesse-card`, `.imprimir` e `.rodape-conteudo`.
- **CSS Columns (`columns: 2`):**
  - Usado em `.sobre-conteudo` com `column-gap: 48px` e `break-inside: avoid` nos parágrafos para impedir que um parágrafo seja cortado ao meio entre as colunas.

## 4.7. Transformações 2D, Transições e Animações (`@keyframes`)

- **Transformações 2D:**
  - `.codigo-card`: inicia inclinado com `transform: rotate(-2deg)` e no `:hover` endireita e sobe (`rotate(0deg) translateY(-7px)`).
  - `.botao:hover`: `transform: translateY(-4px) scale(1.03);`.
  - `.projeto-card:hover`: `transform: translateY(-8px) scale(1.01);`.
  - `.link-projeto:hover span`: desloca a seta `↗` na diagonal com `transform: translate(4px, -4px);`.
  - `.habilidade:hover` e `.interesse-card:hover`: deslocam lateralmente com `translateX(7px)` e `translateX(8px)`.
- **Animação contínua (`@keyframes flutuar`):**
  - Aplicada às esferas decorativas `.orb-um` e `.orb-dois` (`animation: flutuar 4s ease-in-out infinite alternate;`), alternando entre `translateY(0) rotate(0deg)` e `translateY(-18px) rotate(8deg)`.

## 4.8. Borda com gradiente (`border-image`)

```css
.codigo-card {
    border: 1px solid transparent;
    border-image: linear-gradient(135deg, #8B5CF6, #3B82F6) 1;
}
```

- Cria uma borda de `1px` com gradiente diagonal do roxo (`#8B5CF6`) para o azul (`#3B82F6`) ao redor da janela de código `developer.js`.

## 4.9. Responsividade (`@media`) e Acessibilidade

- **Tablets (`@media (max-width: 850px)`):**
  - `.hero` e `.interesses-layout` passam para `1fr` (coluna única).
  - `.grade-projetos` reduz de 3 para `repeat(2, 1fr)` (2 colunas).
- **Celulares (`@media (max-width: 600px)`):**
  - Exibe o botão `.menu-toggle` e oculta `.menu` até que a classe `.menu-aberto` seja ativada via JavaScript.
  - `.sobre-conteudo` muda de `columns: 2` para `columns: 1`.
  - `.grade-projetos` e `.grade-habilidades` passam para `1fr` (1 coluna).
  - `.imprimir` e `.rodape-conteudo` empilham seus itens verticalmente (`flex-direction: column`).
- **Acessibilidade (`@media (prefers-reduced-motion: reduce)`):**
  - Desativa o rolamento suave e reduz animações e transições para `0.01ms` caso o usuário tenha ativado a redução de movimento no sistema operacional.

## 4.10. Impressão e PDF (`@page` e `@media print`)

- **`@page`:** configura folha `size: A4;` com margem de `1.5cm`.
- **`@media print`:**
  - Oculta elementos interativos desnecessários no papel (`.cabecalho`, `.menu-toggle`, `.botoes`, `.imprimir`, `.hero-visual`, `.orb` e o link *Voltar ao topo*).
  - Converte o tema escuro para fundo branco (`#FFFFFF`) e textos escuros (`#111111` e `#333333`) para economizar tinta.
  - Mantém as cores dos banners dos projetos com `print-color-adjust: exact;` e evita que cartões sejam quebrados entre páginas com `break-inside: avoid;`.

---

# 5. RESUMO DOS RECURSOS DEMONSTRADOS

| Recurso | Implementação no Projeto |
|---|---|
| **Seletores CSS** | Universal (`*`), elemento, classe, ID (`#menu-toggle`), agrupados, descendentes, filho direto (`>`), `:nth-child()`, `:hover` e `:not()`. |
| **Cores e Transparência** | HEX, RGB, RGBA, `transparent`, `white` e `currentColor`. |
| **Gradientes e Fundos** | 4 gradientes lineares (`.hero`, `.botao-principal`, cards de projeto e `.rodape`) + múltiplos backgrounds radiais no `.hero`. |
| **Layouts Modernos** | CSS Grid, Flexbox e CSS Columns (`columns: 2`). |
| **Movimento e Efeitos** | `scale()`, `rotate()`, `translate()`, `translateX()`, `translateY()`, `transition`, `@keyframes flutuar` e `backdrop-filter: blur()`. |
| **Bordas e Tipografia** | `border-image` com gradiente e `@font-face` com fontes variáveis locais. |
| **Adaptação e Saída** | Breakpoints em `850px` e `600px`, `prefers-reduced-motion`, `@page` (A4) e `@media print`. |+