# Semana 2 — React + Next.js: Sistema de Gestão de Tarefas

Primeira versão do projeto incremental do treinamento (frontend puro, dados mockados, sem backend). Esta versão evolui nas semanas 3 a 6.

## Como rodar

```bash
cd semana-2-react-nextjs
npm install
npm run dev
```

Acesse `http://localhost:3000`.

## Estrutura

```
app/
  layout.tsx              → cabeçalho e navegação, compartilhados por todas as páginas
  page.tsx                → rota "/" — lista de projetos
  projects/[id]/page.tsx  → rota dinâmica — tarefas de um projeto específico
components/
  TaskCard.tsx             → card de tarefa reutilizável (Server Component)
  TaskList.tsx             → filtro de status + listagem (Client Component, usa useState)
lib/
  mock-data.ts             → dados mockados e funções de acesso (getProjectById, getTasksByProjectId...)
types/
  index.ts                 → tipos do domínio (Project, Task, TaskStatus)
```

## Decisões de arquitetura

**Server vs Client Components.** `TaskCard`, `ProjectsPage` e `ProjectPage` são Server Components (sem `"use client"`) porque só leem dados e renderizam HTML — não precisam de interatividade. `TaskList` é Client Component porque precisa de `useState` para guardar qual filtro de status está ativo e reagir a cliques em tempo real.

**Dados centralizados em `lib/mock-data.ts`.** Nenhum dado mockado está inline em componentes. Quando o backend entrar (semanas seguintes), a ideia é que apenas este arquivo mude — as funções `getProjectById`, `getTasksByProjectId` etc. podem ser convertidas para `async`/`fetch` sem alterar a assinatura usada pelos componentes.

**Sem `any` em nenhum lugar.** Tipos completos em `types/index.ts`, reaproveitados em todo o projeto.
