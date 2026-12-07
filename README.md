# Bootstrap 02

A customized Bootstrap carousel template: fixed navbar, three-slide hero carousel, marketing columns, feature stories and a contact form, restyled with a dark olive and yellow theme.

**English** · [Português](#português)

## Overview

This project starts from the classic Bootstrap carousel example and adapts it into a small business-style page. The carousel is the focal point, followed by three marketing cards, three alternating feature sections and a contact area. The design is customized with its own palette, spacing, typography and responsive tweaks.

## What the page contains

- **Fixed navbar** with logo, links to Marketing, About Us and Contact, a search field and a collapsible mobile menu.
- **Three-slide carousel** with headlines, captions, call-to-action buttons, indicators and previous/next controls.
- **Marketing row** with three circular images and short text columns.
- **Three featurette rows** alternating image side and text side, separated by horizontal rules.
- **Contact section** with email, phone and message fields (all `required`) and a submit button.
- **Footer** with a back-to-top image link and a copyright line.

## Features

- Bootstrap 4.6.2 carousel API (`data-ride`, `data-slide`, `carousel-item-left` classes).
- Custom dark theme: page background `#1A1A0F`, yellow navbar `#ffcc00`, olive footer `#4e5d3f` and light text on dark sections.
- Custom spacing, rounded images, large headings and a background image for the marketing block.
- Responsive adjustments at 40em and 62em breakpoints.
- Smooth scrolling enabled globally.

## Tech stack

| Layer | Details |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 + Bootstrap 4.6.2 |
| Behavior | Bootstrap 4 JavaScript (carousel, collapse) + jQuery 3.3.1 slim |
| Helpers | Popper.js and Holder.js (referenced locally) |

## Project structure

```text
bootstrap-02/
├── index.html    # Navbar, carousel, sections, form and footer
└── carousel.css  # Theme, carousel and responsive styles
```

> **Dependency note:** the HTML loads `bootstrap-4.6.2/`, `assets/js/vendor/popper.min.js`, `assets/js/vendor/holder.min.js` and images from `assets/images/`. These folders are not included in this code-only repository, so the page will render unstyled and the carousel will not work until they are restored (or the links are pointed to a CDN).

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/Wendelljca/bootstrap-02.git
   ```

2. Restore the dependencies next to `index.html`:
   - `bootstrap-4.6.2/dist/css/bootstrap.min.css`
   - `bootstrap-4.6.2/dist/js/bootstrap.min.js`
   - `assets/js/vendor/popper.min.js`
   - `assets/images/` (logo, icons, photos and background)

3. Open `index.html` in a browser.

jQuery is loaded from a CDN, so an internet connection is needed for that script.

To preview the layout without the local Bootstrap folder, you can point the Bootstrap and Popper tags to a CDN instead:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
```

The carousel and collapse menu then work, but the custom images still need to be supplied.

## Notes

- Carousel slides use inline 1×1 base64 GIF placeholders; the slide background color shows through until real images are supplied.
- The markup mixes Bootstrap 4 attributes (`data-toggle`, `data-target`, `data-ride`) with a few Bootstrap 5 utility classes (`bg-body-tertiary`, `data-bs-theme`); the Bootstrap 4 JavaScript is what drives the interactions.
- Search and contact forms are static; there is no handler or backend.
- The page copy is in Portuguese, with some English section labels.

## Course context

Course project (November 2025) to practise Bootstrap components and template customization.

---

## Português

### Visão geral

Este projeto parte do exemplo clássico de carrossel do Bootstrap e o adapta para uma página no estilo de pequeno negócio. O carrossel é o destaque, seguido por três cartões de marketing, três seções de recursos alternadas e uma área de contato. O design foi personalizado com paleta, espaçamento, tipografia e ajustes responsivos próprios.

### O que a página contém

- **Navbar fixa** com logo, links para Marketing, About Us e Contact, campo de busca e menu recolhível no mobile.
- **Carrossel de três slides** com manchetes, legendas, botões de chamada, indicadores e controles de anterior/próximo.
- **Linha de marketing** com três imagens circulares e colunas de texto curtas.
- **Três seções de recursos** alternando imagem e texto, separadas por linhas horizontais.
- **Seção de contato** com campos de e-mail, telefone e mensagem (todos `required`) e botão de envio.
- **Rodapé** com link de voltar ao topo por imagem e linha de copyright.

### Funcionalidades

- API de carrossel do Bootstrap 4.6.2 (`data-ride`, `data-slide`, classes `carousel-item-left`).
- Tema escuro próprio: fundo da página `#1A1A0F`, navbar amarela `#ffcc00`, rodapé oliva `#4e5d3f` e texto claro nas seções escuras.
- Espaçamento, imagens arredondadas, títulos grandes e imagem de fundo no bloco de marketing.
- Ajustes responsivos nos breakpoints de 40em e 62em.
- Rolagem suave habilitada globalmente.

### Tecnologias

| Camada | Detalhes |
| --- | --- |
| Marcação | HTML5 |
| Estilos | CSS3 + Bootstrap 4.6.2 |
| Comportamento | JavaScript do Bootstrap 4 (carrossel, collapse) + jQuery 3.3.1 slim |
| Auxiliares | Popper.js e Holder.js (referenciados localmente) |

### Estrutura

```text
bootstrap-02/
├── index.html    # Navbar, carrossel, seções, formulário e rodapé
└── carousel.css  # Tema, carrossel e estilos responsivos
```

> **Observação sobre dependências:** o HTML carrega `bootstrap-4.6.2/`, `assets/js/vendor/popper.min.js`, `assets/js/vendor/holder.min.js` e imagens de `assets/images/`. Essas pastas não estão incluídas neste repositório somente de código, então a página será exibida sem estilo e o carrossel não funcionará até que elas sejam restauradas (ou os links sejam apontados para uma CDN).

### Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/Wendelljca/bootstrap-02.git
   ```

2. Restaure as dependências ao lado de `index.html`:
   - `bootstrap-4.6.2/dist/css/bootstrap.min.css`
   - `bootstrap-4.6.2/dist/js/bootstrap.min.js`
   - `assets/js/vendor/popper.min.js`
   - `assets/images/` (logo, ícones, fotos e fundo)

3. Abra `index.html` no navegador.

O jQuery é carregado de uma CDN, então é necessária conexão com a internet para esse script.

Para visualizar o layout sem a pasta local do Bootstrap, você pode apontar as tags do Bootstrap e do Popper para uma CDN:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
```

O carrossel e o menu recolhível passam a funcionar, mas as imagens próprias ainda precisam ser fornecidas.

### Observações

- Os slides do carrossel usam placeholders inline de um GIF 1×1 em base64; a cor de fundo do slide aparece até imagens reais serem adicionadas.
- A marcação mistura atributos do Bootstrap 4 (`data-toggle`, `data-target`, `data-ride`) com algumas classes utilitárias do Bootstrap 5 (`bg-body-tertiary`, `data-bs-theme`); o JavaScript do Bootstrap 4 é o responsável pelas interações.
- Os formulários de busca e contato são estáticos; não há handler nem backend.
- O texto da página está em português, com alguns rótulos de seção em inglês.

### Contexto do projeto

Projeto de curso (novembro de 2025) para praticar componentes do Bootstrap e personalização de template.
