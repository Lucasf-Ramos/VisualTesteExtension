# Seller Center Extension — Design Briefing para Lovable

## O que é o Seller Center

O **Seller Center** é uma extensão para Google Chrome (Manifest V3) que injeta uma UI de análise de mercado diretamente dentro das páginas de busca dos marketplaces **Shopee**, **Mercado Livre**, **Amazon** e **Shein**.

O usuário abre um marketplace, faz uma busca (ex: "tênis masculino"), e a extensão aparece automaticamente acima dos resultados, mostrando estatísticas, filtros, rankings e análises dos produtos encontrados.

Também há um **popup da extensão** (janela 380×580px que abre ao clicar no ícone no Chrome) que exibe um resumo rápido e permite navegação por abas.

---

## O que você precisa fazer

**Redesenhar o visual.** Nada de lógica, nada de dados reais — apenas a aparência.

Os templates HTML desta pasta mostram como está hoje o visual de cada componente, com **dados fictícios** inseridos. Sua missão é reimaginar esse visual com design mais moderno, limpo e sofisticado, mantendo a estrutura e hierarquia de informações.

---

## Tecnologia do projeto (contexto para entender limitações)

- **Vanilla HTML/CSS/JS** puro — zero frameworks, zero React, zero Vue
- Os componentes são injetados como strings HTML via `innerHTML` em JavaScript
- **Não existe build step** — os arquivos são servidos diretamente pelo Chrome como extensão
- A UI é inserida dentro das páginas dos marketplaces, então precisa ser **autossuficiente** e não depender de CSS global da página
- Todo CSS é injetado via `<style>` tag dentro do próprio componente ou via `document.createElement('style')`
- **Nenhum framework de UI** (sem Tailwind, sem Bootstrap) — apenas CSS custom com variáveis CSS

> **Importante:** Quando você gerar o código, use **React/JSX + Tailwind** normalmente — é o output padrão do Lovable. Eu vou portar o resultado de volta para vanilla HTML/CSS/JS.

---

## Sistema de Temas por Marketplace

Cada marketplace tem suas próprias cores de acento. O sistema usa **CSS Custom Properties** (variáveis CSS) para tematizar todos os componentes automaticamente:

```css
:root {
  --sc:      /* cor principal do marketplace (fundo de botões ativos, borda inferior da top bar) */
  --sc-text: /* cor do texto sobre fundo branco, derivada da cor principal (WCAG AA) */
  --sc-on:   /* cor do texto SOBRE fundo colorido (branco ou preto) */
  --scbg:    #ffffff
  --scbg2:   #f2f5f9   /* fundo de cards, inputs */
  --scbd:    #e8ecf2   /* bordas */
  --scbd2:   #c8d4e6   /* bordas mais fortes */
  --sctx:    #1a2433   /* texto principal */
  --scmt:    #a0afc0   /* texto muted */
  --scmt2:   #5a6e8a   /* texto muted mais escuro */
}
```

| Marketplace  | `--sc` (acento) | `--sc-text` (sobre branco) | `--sc-on` (sobre acento) |
|---|---|---|---|
| Shopee       | `#ee4d2d` | `#ee4d2d` | `#ffffff` |
| Mercado Livre | `#ffe600` | `#92400e` (âmbar) | `#1a1a1a` |
| Amazon       | `#ff9900` | `#c97000` (laranja) | `#1a1a1a` |
| Shein        | `#fe3f6b` | `#fe3f6b` | `#ffffff` |

**A razão dos textes derivados:** amarelo (`#ffe600`) e laranja (`#ff9900`) têm baixo contraste sobre branco, então usamos versões mais escuras para manter legibilidade WCAG AA.

---

## Ícones disponíveis

Todos são PNGs na pasta `icons/` da extensão. Nos templates HTML, eles estão substituídos por SVGs inline para funcionar sem o ambiente da extensão. No redesign, você pode usar ícones de qualquer biblioteca (Lucide, Heroicons, Phosphor) — quando eu portar de volta, vou trocar pelos PNGs reais onde fizer sentido.

| Nome semântico | Arquivo real |
|---|---|
| search / lupa | `pesquisa-de-lupa.png` |
| box / entrega | `caixa-de-entrega.png` |
| cart / carrinho | `carrinho-de-compras.png` |
| tag / etiqueta | `forma-de-etiqueta-preta.png` |
| fire / chama | `chama.png` |
| camera | `simbolo-de-interface-de-camera-fotografica-para-botao.png` |
| chart / gráfico | `progressao-grafica.png` |

**Logos da extensão:**
- `SCLogo-ShopeeTheme.png` — logo 1:1 com tema laranja Shopee
- `SCLogo-MeliTheme.png` — logo 1:1 com tema amarelo ML
- `SCLogo-AmazonTheme.png` — logo 1:1 com tema laranja Amazon
- `SCLogo-minimalBlack.png` / `SCLogo-minimalWhite.png` — logo monocromática
- `SCLogoTypo-*.png` — versão tipográfica horizontal "Seller Center"

---

## Componentes — Arquivos de Template

### `templates/01-topbar-shopee.html`
**Top Bar — Shopee**

Barra horizontal `height: 46px` que aparece acima dos resultados de busca. Ocupa 100% da largura da página.

Estrutura esquerda → direita:
1. **Brand** — logo 24×24 + keyword atual da busca
2. **Stats strip** — estatísticas da busca em células (`sc-bstat`): Produtos, Preço Médio, Mínimo, Máximo, Vendas, Rating, Score pill, FULL%, Vídeo%
3. **Right buttons** — botões "Meu Anúncio", "Profunda", "Filtros", fechar

O **Score pill** é um componente especial: número grande + mini barra de progresso + label (verde/âmbar/vermelho conforme score).

### `templates/02-topbar-mercadolivre.html`
**Top Bar — Mercado Livre**

Mesma estrutura da Shopee, mas:
- Cores do tema ML (amarelo + âmbar)
- Stats específicos: substitui "FULL%" por "ML Líder%"

### `templates/03-topbar-amazon.html`
**Top Bar — Amazon**

Mesma estrutura, stats específicos Amazon:
- Best Seller%, Amazon's Choice%, sem "Vendas Médias" (Amazon não exibe essa info publicamente)

---

### `templates/04-panel-shopee.html`
**Filter Panel — Shopee**

Painel que abre abaixo da top bar quando o usuário clica em "Filtros". Fundo `#f8fafc`, borda superior/inferior. Layout em flex wrap com seções (`sc-panel-section`).

Seções:
- **Ordenar por** — botões tipo chip (Rank, Preço ↑↓, Vendas, Score, Best Sellers, Novos)
- **Preço máximo** — range slider com label "Até R$ X" + contador de visíveis
- **Vendas mínimas** — range slider
- **Filtros** — checkboxes (Só FULL, Com vídeo, Com desconto) + botão Limpar
- **Vendedores únicos** — cards clicáveis com contagem por faixa (verde ≤20, âmbar 21-50, vermelho 50+)
- **Criado há** — cards por faixa de idade (verde ≤6m, âmbar 6-12m, vermelho >1ano)
- **Estatísticas da busca** — mini tabela com Vendas totais, Com vídeo%, Com desconto%
- **Distribuição de preços** — horizontal bar chart com faixas de preço
- **Keywords frequentes** — lista com rank, palavra, mini barra de frequência, contagem

### `templates/05-panel-mercadolivre.html`
**Filter Panel — Mercado Livre**

Igual ao Shopee com filtros exclusivos ML:
- "Só ML Líder" checkbox
- Mini chart "ML Líder%" por categoria
- Stats: ML Líder%, FULL%, Com vídeo, Vendas totais

### `templates/06-panel-amazon.html`
**Filter Panel — Amazon**

Filtros exclusivos Amazon:
- "Só Mais Vendido (BSR)" checkbox
- "Amazon Vendedor" checkbox
- "Amazon's Choice" checkbox
- Cards de BSR Range (Top 100, 101-1k, 1k+)
- Stats: Mais Vendido%, A. Choice%, Com fotos A+, Rating médio

---

### `templates/07-card-badge.html`
**Card Badge Overlay — Todos os marketplaces**

Mostra os três temas (Shopee, ML, Amazon) lado a lado.

O badge é um overlay `position: absolute; bottom: 0` que aparece na parte inferior de cada card de produto nos resultados. **CRÍTICO:** precisa ser `position: absolute` para não alterar a altura do card (o que causaria re-renders do React do marketplace).

Componentes dentro do badge:
- **Chips** (`sc-chip`) — tags de info: FULL, Rating, Desconto%, ML Líder, Mais Vendido, etc.
  - `.hi` — chip destacado na cor do marketplace (fundo + texto accent)
  - `.dim` — chip âmbar para avisos (ex: desconto expirado)
- **Score chip** (`sc-chip-score`) — número de 0-100 no canto direito
- **Progress bar** — barra de preenchimento proporcional ao score
- **Card #1** tem `sc-top` class — ring highlight 2px na cor do marketplace

**Card hover info panel** (`sc-card-info`) — overlay que aparece acima do badge no hover, mostrando Vendas, Rating, Vendedor, Data de criação, Variações. Inclui date pill colorido (verde/âmbar/vermelho por idade).

**Action buttons** (`sc-card-actions`) — 2 botões circulares no canto superior direito, aparecem no hover: Buscar Fornecedor (azul) e Baixar Imagens (laranja).

---

### `templates/08-detail-shopee.html`
**Product Detail Panel — Shopee**

Painel bento que aparece quando o usuário clica em um produto para ver detalhes. `border-radius: 10px`, sombra suave.

Estrutura:
1. **Header** — logo do marketplace em pill colorido + título do produto + botão fechar
2. **Top stats row** — cards grandes (Vendidos com ícone caixa, Avaliação com ★, Favoritos com ♥) + action buttons circulares (Fornecedor azul, Fotos laranja)
3. **Tags row** — pills coloridos (FULL, Shopee Mall, Frete Grátis, Variações esgotadas)
4. **Info cards row** — cards pequenos flex com: Preço, Vendas/mês, Variações, Vendedor, Data criação
5. **Financial calculator row** — boxes interativos: Comissão% (input), Custo R$ (input), Frete R$ (input), Recebe (calculado, destaque), Faturamento (verde grande)
6. **Categorias** — pills de categoria
7. **Reviews negativos** — seção colapsável com items em estilo blockquote vermelho

### `templates/09-detail-mercadolivre.html`
**Product Detail Panel — Mercado Livre**

Igual ao Shopee com dados/tags específicos ML:
- Sem "Favoritos" (ML não exibe), sem "Frete grátis" nativo
- Tags: ML Líder (Platina/Ouro), FULL, Mercado Envios
- Stats extra: Questões respondidas
- Comissão ML diferente (14% + taxa fixa R$6)

### `templates/10-detail-amazon.html`
**Product Detail Panel — Amazon**

Exclusivo Amazon:
- **BSR row** (acima das stats) — badges de Best Seller Rank por categoria + Amazon's Choice
- Tags: Mais Vendido, A. Choice, FBA, Prime, A+ Content, Marca
- Stats: Estoque em vez de Favoritos, Fotos + vídeo em vez de Variações
- Taxas: FBA Fee em vez de Frete

---

### `templates/11-popup.html`
**Extension Popup — Todos os marketplaces**

Janela de popup do Chrome, `width: 380px`. Mostra 3 estados:
1. **Shopee ativo** — header com logo + logotipo, tabs (Análise/Ranking/Conta), cards de stats, score, Meu Anúncio progress bar, top produtos lista, botão CTA
2. **Tela de Login** — logo grande centralizado, campos email/senha, botão entrar
3. **Amazon ativo** — mesmo layout do Shopee com cores Amazon

**Header do popup:**
- Logo mark: imagem PNG 36×36 com `filter: drop-shadow()` — **SEM** background, SEM border-radius no container
- Logo typo: imagem horizontal "Seller Center" `height: 20px`
- Ambos trocam conforme o marketplace ativo

**Importante:** O popup NÃO pode ter bordas arredondadas na janela em si — isso é controlado pelo Chrome, não por CSS. Qualquer "arredondamento" precisa ser visual interno.

---

### `templates/12-mini-popups.html`
**Mini Popups e Estados de Progresso**

Componentes flutuantes que aparecem em momentos específicos:

1. **Deep Scan em andamento** — toast 280px com progress bar + step list mostrando progresso página a página
2. **Deep Scan concluído** — toast com barra verde 100% + stats de resultado
3. **Meu Anúncio encontrado** — toast com checkmark verde + rank/score/preço do anúncio
4. **Meu Anúncio não encontrado** — toast com X vermelho + CTA para Deep Scan
5. **Upgrade Toast** — toast fixo bottom-right com borda laranja, avisa sobre limite de plano
6. **FAB button** — botão circular flutuante 38px, fica no canto inferior direito da página, pulsa ao recarregar
7. **Busca por Páginas** — widget de seleção de páginas para o Deep Scan

---

## Referências visuais

### `screenshots/`
Esta pasta contém prints reais da extensão rodando nos marketplaces. Use como referência de como o UI aparece no contexto real da página.

### `pages/`
Esta pasta pode conter código HTML salvo de páginas reais dos marketplaces. Use para entender o contexto visual em que a extensão é inserida (cores, fontes, layout dos marketplaces).

---

## Guia para o redesign

### O que PODE mudar
- Qualquer coisa visual: tipografia, espaçamentos, bordas, sombras, cores de fundo, iconografia
- Layout dos componentes dentro de cada seção (ex: reorganizar os cards de info)
- Adição de micro-animações, gradientes, blur effects
- Hierarquia visual — aumentar/diminuir peso de elementos conforme faz sentido
- Estilo geral (glassmorphism, bento grid, minimalismo, etc.)

### O que NÃO PODE mudar (restrições funcionais)
- **Estrutura de dados:** todos os elementos de informação precisam existir — não remova campos como "ML Líder%", "Score pill", "reviews negativos", etc.
- **Position: absolute do badge** — o badge dos cards DEVE ser `position: absolute; bottom: 0` — nunca `position: relative` ou `in-flow`
- **Top bar height:** deve ser compacta (aprox. 46px) para não ocupar muito espaço da página
- **Z-index:** a UI precisa ficar acima dos elementos do marketplace
- **Popup width:** 380px fixo

### Dicas de design
- A UI aparece dentro de páginas de e-commerce com fundos geralmente brancos/cinza claro — considere contraste
- O badge dos cards aparece sobre thumbnails de produto — precisa de fundo semitransparente para não cobrir a imagem
- Os filtros no painel precisam ser escaneáveis rapidamente — o usuário analisa dezenas de produtos de uma vez
- O score (0-100) é a métrica mais importante — merece destaque visual especial
- Os marketplaces têm identidades visuais fortes — o tema precisa funcionar bem sem ser agressivo

---

## Após o redesign

Quando você gerar os componentes React/Tailwind, eu vou:
1. Extrair o HTML estrutural + classes de estilo
2. Converter Tailwind utilities → CSS custom properties equivalentes
3. Converter JSX → template strings HTML
4. Reconectar a lógica existente (event listeners, state, etc.)
5. Testar em cada marketplace

O processo de portagem é bem direto para componentes de display (sem estado complexo). Se você mantiver componentes separados por responsabilidade (TopBar, FilterPanel, CardBadge, DetailPanel, Popup), a portagem será mais fácil.
