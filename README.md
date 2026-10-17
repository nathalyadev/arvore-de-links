# Árvore de Links — Nathálya Dev

> Página de links profissionais da marca Nathálya Dev, com foco em posicionamento, conversão e presença digital.

<!--
  Nathálya Dev
  Front-end Development · UI Engineering · Performance
-->

<p align="left">
  <img src="https://img.shields.io/badge/STATUS-ONLINE-28545A?style=flat-square" alt="Status do projeto" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=github&logoColor=white" alt="GitHub Pages" />
</p>

---

## Sobre o projeto

A **Árvore de Links — Nathálya Dev** é a página de entrada da minha presença digital. Concentra, em um único endereço, perfil, serviços, projetos selecionados, portfólio e redes profissionais.

O objetivo é receber visitantes vindos do Instagram e demais redes, comunicar o posicionamento de Front-end Developer de forma clara e direcionar para contato comercial e portfólio — com hierarquia pensada para conversão.

### Funcionalidades

- **Perfil** com nome, cargo, stack e posicionamento profissional
- **CTA principal** para início de projeto
- **Acesso ao portfólio** como CTA secundário
- **Projetos selecionados** em lista compacta
- **Serviços** — desenvolvimento front-end, e-commerce, UI Engineering e performance
- **Redes profissionais** (GitHub, Behance e Instagram)
- Layout responsivo, tipografia Manrope / DM Serif Display e identidade Editorial Tech Minimal

## Preview

Acesse a versão publicada: [nathalyadev.github.io/arvore-de-links](https://nathalyadev.github.io/arvore-de-links/)

<!-- Adicione um print ou GIF em ./docs/preview.png quando disponível.
![Preview do projeto](./docs/preview.png)
-->

## Tecnologias

As principais tecnologias utilizadas neste projeto são:

- **HTML5** — estrutura semântica e conteúdo
- **CSS3** — layout responsivo, tipografia e identidade visual
- **Google Fonts** — Manrope e DM Serif Display
- **GitHub Pages** — publicação estática

Sem frameworks de UI ou dependências de build.

## Estrutura do projeto

```text
arvore-de-links/
├── index.html          # Página principal
├── styles.css          # Estilos da interface
├── README.md
└── src/
    ├── assets/         # Logo e mídias
    ├── css/
    │   └── reset.css   # Reset e tokens de design
    └── js/
        └── index.js
```

Tokens de cor, tipografia e espaçamento ficam centralizados em `src/css/reset.css`, mantendo a identidade visual consistente e fácil de evoluir.

## Pré-requisitos

Antes de começar, você precisa ter instalado:

- **Navegador** atualizado
- **Git**
- Opcional: **Python** (ou outro servidor estático local) para servir o projeto

## Instalação

**1. Clone o repositório**

```bash
git clone https://github.com/nathalyadev/arvore-de-links.git
```

**2. Acesse a pasta**

```bash
cd arvore-de-links
```

**3. Execute o projeto**

Abra `index.html` no navegador ou sirva o diretório com um servidor estático:

```bash
python -m http.server 5500
```

A página estará disponível em `http://localhost:5500`.

## Decisões técnicas

- **Arquitetura:** HTML estático com CSS modular (reset + estilos da página), sem bundler
- **Identidade visual:** direção Editorial Tech Minimal, com paleta restrita e azul petróleo (`#28545A`) para CTAs e interação
- **Componentização:** seções nomeadas por responsabilidade (`profile-header`, `primary-button`, `project-item`, `service-item`, `social-links`)
- **Responsividade:** mobile-first, com composição editorial em duas colunas a partir de `1024px`
- **Performance:** página leve, sem bibliotecas de interface e com fontes carregadas via Google Fonts
- **Acessibilidade:** landmarks semânticos, `aria-labelledby` nas seções e contraste alinhado à paleta da marca

## Aprendizados e próximos passos

- Uma árvore de links bem estruturada funciona como mini landing de conversão, não apenas como lista de URLs
- Próximos passos possíveis: preview visual no README, LinkedIn nas redes e cases reais nos projetos selecionados

## Demonstração

- **Aplicação:** [nathalyadev.github.io/arvore-de-links](https://nathalyadev.github.io/arvore-de-links/)
- **Repositório:** [github.com/nathalyadev/arvore-de-links](https://github.com/nathalyadev/arvore-de-links)

## Autoria

Desenvolvido por **Nathálya Souza** — Front-end Developer com foco em React, Next.js, TypeScript e UI Engineering.

- **Portfólio:** [nathalyadev.vercel.app](https://nathalyadev.vercel.app/)
- **GitHub:** [@nathalyadev](https://github.com/nathalyadev)
- **LinkedIn:** [nathalya-souza-dev](https://www.linkedin.com/in/nathalya-souza-dev/)

---

<p align="center">
  <sub>Nathálya Dev · Front-end Development & UI Engineering</sub>
</p>
