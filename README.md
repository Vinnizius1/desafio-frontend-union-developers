# 🚀 Desafio Técnico Frontend — Union Developers

> Aplicação web moderna desenvolvida como solução para o **[Desafio Técnico Frontend — Union Developers](https://github.com/union-developers-group/teste-frontend)** para listagem, busca instantânea e navegação paginada de usuários consumindo a API `randomuser.me`.  
> Construída com **React 19**, **TypeScript**, **SCSS Modules (Mobile-First)**, **Acessibilidade (a11y)**, **TanStack Query v5**, **Dual View Mode (Cards & Data Table)**, **CI no GitHub Actions** e **57 testes automatizados (Vitest + RTL)**.

---

## 📸 Preview da Aplicação

<div align="center">
  <img src="./src/assets/prints/demo-app.gif" alt="Demonstração da Aplicação" width="100%" style="max-width: 800px; border-radius: 8px;" />
</div>

---

## 🔗 Links do Projeto & Demonstração

* 🎯 **[Repositório do Desafio Original (Union Developers)](https://github.com/union-developers-group/teste-frontend)**
* 🌐 **[Aplicação em Produção (Live App)](https://desafio-frontend-vinnizius.netlify.app/)**
* 📚 **[Design System & Documentação Viva (Storybook)](https://storybook-union-vinnizius.netlify.app/)**

---

## 💡 O que este projeto resolve?

* 🔍 **Busca & Filtragem Instantânea em Memória:** Filtragem em tempo real por primeiro nome, sobrenome e gênero sobre o lote cacheado, apoiada por funções puras desacopladas (`filterUsers`, com suporte também a faixas de idade) e utilitário `useDebounce` testado isoladamente.
* 🔗 **Estado Sincronizado na URL (*URL as Single Source of Truth*):** Página atual, busca, filtro de gênero, modo de visualização (`?view=table`), **Modal de Usuário (`?user=email`)** no Grid e rota dedicada de perfil (`/user/:email`) na Tabela operam com *Deep Linking* e navegação nativa pelo histórico do navegador.
* 📊 **Alternância de Visualização (Dual View Mode):** Escolha entre **Grid de Cards** com transições via Motion ou **Tabela de Dados (Data Table)** semântica padrão WAI-ARIA (`<th scope="col">`) navegável por teclado.
* ⚡ **Cache & Estado de Servidor:** Gerenciamento com **TanStack Query v5** (`staleTime`, `keepPreviousData`), evitando requisições redundantes na troca de páginas/rotas e tratando estados de *Skeleton Loading*, *Error* e *Empty*.
* 🎨 **Design System Fidelizado:** Estilização desenvolvida em **SCSS Modules (BEM)** com **Design Tokens** extraídos diretamente do Figma via MCP.

---

## ⚡ Pontuação de Auditoria — Google Lighthouse (Produção)

| Desempenho | Acessibilidade | Práticas Recomendadas | SEO |
| :---: | :---: | :---: | :---: |
| 🟢 **95** | 🟢 **95** | 🟢 **100** | 🟢 **92** |

---

## 🛠️ Tech Stack & Ferramentas

* **Core:** React 19 + TypeScript + Vite
* **Estilização:** Sass (SCSS Modules) com arquitetura Mobile-First & Design Tokens
* **Gerenciamento de Estado de Servidor:** TanStack Query (React Query v5+)
* **Roteamento:** React Router DOM v7
* **Animações:** Motion (Framer Motion v12+)
* **Documentação de Componentes:** Storybook (v8.6 LTS — CSF 3.0)
* **Testes Automatizados:** Vitest + React Testing Library (RTL) — 57 testes em 17 suítes cobrindo utilitários, cliente HTTP, hooks e componentes
* **Integração Contínua (CI):** GitHub Actions (Node.js 22 — `npm ci`, ESLint, Vitest e Build de produção)
* **API Externa:** RandomUser API (`randomuser.me` com `seed` determinística)

---

## 🏗️ Estrutura do Projeto

```text
teste_frontend/
├── .github/workflows/
│   └── ci.yml               # Pipeline de CI (Node 22): instalação limpa, lint, testes e build
├── .storybook/              # Configuração global do Storybook 8.6 (main.ts, preview.tsx)
├── public/                  # Ativos estáticos públicos
├── src/
│   ├── assets/              # Ícones SVG e demonstrações visuais da aplicação (GIFs)
│   ├── components/          # Componentes isolados (TSX + SCSS Modules + Stories + Testes RTL)
│   │   ├── Button/
│   │   ├── Header/
│   │   ├── Input/
│   │   ├── Pagination/
│   │   ├── UserCard/
│   │   ├── UserModal/
│   │   ├── UserTable/
│   │   ├── UserTabs/
│   │   └── ViewToggle/
│   ├── hooks/               # Custom Hooks (useUsersQuery, useUserParams, useDebounce)
│   ├── pages/               # Páginas de rota: Home ("/") e UserDetails ("/user/:email")
│   ├── services/            # Cliente HTTP agnóstico com fetch nativo (userService.ts)
│   ├── styles/              # Design Tokens e base SCSS (_variables, _mixins, _reset, main.scss)
│   ├── types/               # Contratos TypeScript da API e estados de filtro (user.ts)
│   ├── utils/               # Funções puras desenvolvidas via TDD (filterUsers.ts, pagination.ts)
│   ├── App.tsx              # Providers globais (QueryClientProvider) e roteamento (React Router)
│   ├── main.tsx             # Ponto de entrada da aplicação (React 19 + estilos globais)
│   └── setupTests.ts        # Setup global do ambiente de testes (Vitest + Testing Library)
├── index.html               # Documento HTML raiz servido pelo Vite
├── package.json             # Scripts de automação e dependências do projeto
├── tsconfig.json            # Configuração do compilador TypeScript
└── vite.config.ts           # Configuração unificada do Bundler (Vite 6) e Test Runner (Vitest)
```

---

## 🧪 Qualidade, Testes Automatizados & CI

O desenvolvimento das regras de negócio e componentes aplica **TDD (*Red -> Green -> Refactor*)**, com validação automatizada no **GitHub Actions** a cada *push* ou *Pull Request* na `main`:

1. 🔴 **Red:** Testes unitários escritos previamente para funções puras (`filterUsers.ts`, `pagination.ts`), cliente HTTP (`userService.ts`) e hooks (`useUsersQuery`, `useUserParams`, `useDebounce`).
2. 🟢 **Green:** Implementação enxuta para atender aos contratos de entrada, saída e estados de borda (*loading*, *empty*, *error* e limites de página).
3. 🔵 **Refactor & CI Gate:** Refatoração protegida pelas 17 suítes de testes e pelo pipeline em `.github/workflows/ci.yml` (`npm run lint` -> `npm test` -> `npm run build`).

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
* Node.js (versão 20+ ou superior)
* npm, pnpm ou yarn

### Passo a Passo

```bash
# 1. Clonar o repositório
git clone https://github.com/Vinnizius1/desafio-frontend-union-developers.git

# 2. Entrar na pasta do projeto
cd desafio-frontend-union-developers

# 3. Instalar as dependências
npm install

# 4. Executar o servidor de desenvolvimento
npm run dev

# 5. Executar a suíte de testes automatizados
npm test

# 6. Abrir a documentação visual do Storybook
npm run storybook
```

---

## ✒️ Autor

Desenvolvido com 💜 por **Vinicius**  
🔗 [GitHub](https://github.com/Vinnizius1) | 💼 [LinkedIn](https://www.linkedin.com/in/vinmm/)
