# STACK_PADRAO.md — Regras de Ouro de Desenvolvimento

## 1. Arquitetura e Stack Base
- **Tipo de aplicação:** Progressive Web App (PWA) com foco **local-first**.
- **Frontend:** HTML5 semântico, CSS3 moderno (variáveis CSS, Flexbox/Grid) e **Vanilla JavaScript (ES6+)**.
- **Zero frameworks pesados:** Não usar React, Vue, Tailwind via build step ou bundlers complexos, a menos que explicitamente solicitado no projeto.
- **Persistência:**
  - **Etapa 1 (Local):** `localStorage` com estrutura JSON limpa e versionada.
  - **Etapa Nuvem:** **Supabase** (Auth, PostgreSQL, Row Level Security e Sync).
- **Deploy e Versionamento:** GitHub + Vercel (deploy contínuo na branch `main`).
- **PWA:** Sempre incluir `manifest.json`, ícones e `sw.js` (Service Worker) com controle explícito de versão de cache.

## 2. Idiomas e Convenções
- **Interface do Usuário (UI):** Português do Brasil (`pt-BR`).
- **Código (variáveis, funções, classes, arquivos), SQL e Commits:** Inglês.
- **Prompts para o Antigravity:** Inglês, diretos, estruturados por tarefa e com travas explícitas do que NÃO alterar.

## 3. Design e Experiência (UX/UI)
- **Mobile-first obrigatório:** Projetar primeiro para tela de celular (360px–430px) e depois escalar para desktop.
- **Áreas seguras:** Respeitar `env(safe-area-inset-top)` e `env(safe-area-inset-bottom)` para uso instalado como PWA no celular.
- **Feedback visual:** Estados claros de carregamento (loading), vazio (empty state), sucesso e erro.
- **Estilo:** Interface limpa, moderna, alto contraste e navegação simples (ex: bottom navigation no mobile).

## 4. Fluxo de Desenvolvimento Incremental
Todo projeto deve ser quebrado em etapas pequenas e testáveis antes de avançar:
1. **Etapa 1 — Core Local:** Interface completa, fluxo principal funcionando e dados salvos no `localStorage`.
2. **Etapa 2 — Integrações / Lógica Avançada:** APIs externas, cálculos, filtros ou automações.
3. **Etapa 3 — Nuvem (Supabase):** SQL de tabelas, triggers/RLS, autenticação e sincronização sem quebrar o modo local.
4. **Etapa 4 — Polimento e Deploy:** Revisão mobile, atualização do `sw.js`, testes reais no celular e publicação na Vercel.

## 5. Regras de Segurança e Proteção de Código
- Nunca expor chaves privadas (`service_role`) no frontend; usar apenas `anon key` com RLS configurado no Supabase.
- Ao pedir alterações incrementais no Antigravity, sempre preservar intactos os arquivos de configuração, credenciais, logs existentes e lógicas de sincronização já validadas.
