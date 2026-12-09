# Diogo Varaschin — Portfolio

Landing page pessoal em formato one-page/SPA, com identidade visual dark editorial em tons de verde militar.

**Site:** [www.diogoww.github.io](https://www.diogoww.github.io)

![React](https://img.shields.io/badge/React-19-222222?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-222222?style=flat-square&logo=typescript&logoColor=3178C6)
![Vite](https://img.shields.io/badge/Vite-222222?style=flat-square&logo=vite&logoColor=B73BFE)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-222222?style=flat-square&logo=tailwindcss&logoColor=38BDF8)

---

## Estrutura

| Caminho                         | Descrição                                                                          |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| `web/`                          | Código-fonte (React + TypeScript + Tailwind). É aqui que o site é editado.         |
| `index.html`, `assets/`, `img/` | Build de produção gerado a partir de `web/`, servido direto pelo GitHub Pages.     |
| `CNAME`                         | Domínio customizado — não mexer.                                                  |

## Como editar

```bash
cd web
npm install
npm run dev
```

Edite os componentes em `web/src/components/`.

## Como publicar

O GitHub Pages serve os arquivos estáticos direto da raiz da branch `main`, sem build automático. Depois de alterar o site:

```bash
cd web
npm run build
cp -r dist/. ..
```

Isso atualiza `index.html`, `assets/` e `img/` na raiz do repositório. Confira as mudanças com `git status` e faça commit normalmente.

## Design

- **Paleta:** dark editorial, tons de verde militar, texto off-white.
- **Tipografia:** [Archivo](https://fonts.google.com/specimen/Archivo) (títulos), [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) (destaques em itálico), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (nav, labels, numeração).

## Stack

- React 19 + TypeScript
- Vite
- Tailwind CSS v4
