# Checklist de Tarefas (Task List) - Desafio Frontend Union Developers

## 🚀 Fase 1: Setup & Infraestrutura Inicial
- [x] Inicializar projeto com React 19 + Vite + TypeScript
- [x] Configurar Sass (SCSS) + Tokens Globais (`_variables.scss` e `_mixins.scss`)
- [x] Configurar React Router DOM v7
- [x] Configurar TanStack Query (React Query v5)
- [x] Configurar Motion (Framer Motion)
- [x] Configurar Storybook 8 (`@storybook/react-vite`) com Decorators Globais
- [x] Configurar Vitest + React Testing Library + user-event (nativo do Vite)

## 🧪 Fase 2: TDD & Utilitários Base
- [x] Escrever testes (Red) e implementar (Green) funções de filtro (Nome, Sobrenome, Idade)
- [x] Escrever testes (Red) e implementar (Green) funções de cálculo de paginação (10 por página)
- [x] Escrever testes (Red) e implementar (Green) custom hook `useDebounce`

## 🎨 Fase 3: Componentização & Storybook (SCSS Modules + RTL)
- [x] Componente `Button` (Código + `.module.scss` + Storybook + Testes RTL)
- [x] Componente `Input / SearchBar` (Código + `.module.scss` + Storybook + Testes RTL)
- [x] Componente `UserCard` (Código + `.module.scss` + Storybook + Testes RTL)
- [x] Componente `Pagination` (Código + `.module.scss` + Storybook + Testes RTL)
- [x] Componente `Header / Navbar` (Código + `.module.scss` + Storybook + Testes RTL)

## ⚡ Fase 4: Integração de API & Páginas Sincronizadas
- [x] Criar tipos TypeScript da API `randomuser.me`
- [x] Criar serviço de busca de usuários e integração com TanStack Query
- [x] Conectar filtros e paginação com a URL (`URLSearchParams`)
- [x] Construir página principal de listagem
- [x] Construir página/modal de detalhes do usuário
- [x] Adicionar transições suaves com Motion

## 🔍 Fase 5: Validação Final & Entrega
- [x] Executar suíte completa de testes (`npm test`) e verificar 100% de passagem
- [x] Executar build do Storybook (`npm run build-storybook`)
- [x] Testar responsividade Mobile-First
- [x] Limpeza de código e revisão final

## 🤖 Fase 6: Automação & CI/CD
- [x] Configurar pipeline do GitHub Actions (`.github/workflows/ci.yml`)
- [x] Automatizar checagem de Linting (`eslint`), Testes Unitários (`vitest`) e Build (`vite`)
- [x] Integrar Continuous Deployment com Netlify (Deploy automático na branch `main`)
