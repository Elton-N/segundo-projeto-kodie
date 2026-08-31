# PetCare — Segundo Projeto do Curso de Desenvolvedor de Soluções Digitais da Kodie

Bem-vindo ao repositório do **PetCare**, um projeto desenvolvido como o **segundo projeto prático** do curso de **Desenvolvedor de Soluções Digitais da Kodie**.

Este projeto tem como objetivo consolidar os fundamentos do desenvolvimento web estático, aplicando boas práticas de **HTML Semântico**, **CSS Responsivo (Mobile-First / Flexbox / CSS Grid)** e regras essenciais de **UI/UX**.

---

## 📋 Sobre o Projeto

O **PetCare** é um portal educativo focado na conscientização sobre cuidados essenciais com cães e gatos, combinando orientações de saúde animal com explicações práticas sobre desenvolvimento web.

---

## 🚀 Tecnologias Utilizadas

- **HTML5 Semântico**: Estruturação clara utilizando elementos semânticos (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<figcaption>`, `<footer>`).
- **CSS3 Responsivo**:
  - **Flexbox**: Utilizado na barra de navegação e nos cards da seção *Cuidados Essenciais*.
  - **CSS Grid**: Utilizado na *Galeria de Pets* (`repeat(auto-fit, minmax(250px, 1fr))`) para ajuste fluido de colunas.
  - **Media Queries / Breakpoints**: Adaptações estratégicas para **Mobile (até 600px)**, **Tablet (601px a 900px)** e **Desktop (a partir de 901px)**.
  - **Variáveis CSS (`:root`)**: Padronização da paleta de cores e sombras para garantir consistência e bom contraste visual.
- **GitHub Pages**: Hospedagem e *deploy* contínuo da aplicação estática.

---

## 🎯 Requisitos e Funcionalidades Implementadas

1. **Estrutura 100% Semântica**:
   - Cabeçalho (`<header>`) com título, descrição e menu de navegação (`<nav>`).
   - Seção de Apresentação com imagem explicativa e legenda (`<figure>` e `<figcaption>`).
   - Seção *Cuidados Essenciais* com cards independentes (`<article>`).
   - Seção Educativa abordando **HTML Semântico**, **CSS** e **Design Responsivo**.
   - Galeria responsiva com imagens externas de fontes públicas (Unsplash).
   - Seção *Dicas Rápidas* estruturada com listas semânticas.
   - Rodapé (`<footer>`) contendo nome do projeto, aviso educacional e links de contato.

2. **Responsividade & UX/UI**:
   - Adaptação completa para celulares, tablets e monitores desktop sem quebra de layout ou rolagem horizontal desnecessária.
   - Navegação otimizada para telas de toque em dispositivos móveis.
   - Alto contraste de cores e tipografia legível (`Poppins` e `Open Sans`).

3. **Boas Práticas de Código**:
   - Código devidamente organizado, indentado e documentado com **comentários HTML e CSS**.
   - Ausência total de JavaScript ou estilização inline.

---

## 📂 Estrutura de Arquivos

```text
segundo-projeto-kodie/
├── index.html     # Estrutura HTML semântica da aplicação
├── style.css      # Estilização responsiva e variáveis CSS
└── README.md      # Documentação oficial do projeto