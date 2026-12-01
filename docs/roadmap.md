# Bookmark Manager — Roadmap Completo

> Stack: **React + Spring Boot + PostgreSQL + JWT**
> Deploy: **Heroku (GitHub Student Pack)**
> Processo: **CI/CD com GitHub Actions + Orquestração multi-agêntica no desenvolvimento**

---

## Visão Geral do Produto

Plataforma web de gerenciamento de bookmarks com captura automática de metadados, coleções colaborativas, anotações, listas de leitura e API pública. O produto compete diretamente com Raindrop.io e Pocket, com diferencial em colaboração e extensibilidade via API.

---

## Arquitetura Técnica

### Visão de Alto Nível

```
┌─────────────────────────────────────────────────────────┐
│                      FRONTEND                           │
│   React + Vite + TanStack Query + Tailwind CSS          │
│   Axios  │  React Router  │  Zustand (estado global)    │
└────────────────────┬────────────────────────────────────┘
                     │ HTTPS / REST
┌────────────────────▼────────────────────────────────────┐
│                      BACKEND                            │
│          Spring Boot 3 + Spring Security 6              │
│                                                         │
│  ┌──────────────┐  ┌───────────────┐  ┌─────────────┐  │
│  │ Auth Module  │  │ Bookmark      │  │ Metadata    │  │
│  │ JWT + Refresh│  │ Module        │  │ Fetcher     │  │
│  │ Token        │  │ CRUD + Search │  │ (OG / Snap) │  │
│  └──────────────┘  └───────────────┘  └─────────────┘  │
│  ┌──────────────┐  ┌───────────────┐  ┌─────────────┐  │
│  │ Collection   │  │ Background    │  │ Webhook     │  │
│  │ & Permission │  │ Jobs          │  │ Module      │  │
│  │ Module       │  │ (Broken links)│  │             │  │
│  └──────────────┘  └───────────────┘  └─────────────┘  │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
┌───────▼──────┐         ┌────────▼───────┐
│  PostgreSQL  │         │  Redis (cache  │
│  (Heroku)    │         │  + rate limit) │
└──────────────┘         └────────────────┘
```

### Módulos do Backend (Spring Boot)

| Pacote | Responsabilidade |
|---|---|
| `auth` | Registro, login, refresh token, logout |
| `user` | Perfil, configurações, plano |
| `bookmark` | CRUD, busca full-text, histórico de versões |
| `metadata` | Fetch de Open Graph, favicon, screenshot |
| `tag` | Gerenciamento e sugestão de tags |
| `collection` | CRUD de coleções, membros e permissões |
| `annotation` | Notas e highlights por bookmark |
| `readinglist` | Listas de leitura com progresso |
| `job` | Background jobs (broken links, digest) |
| `webhook` | Registro e disparo de webhooks |
| `oauth` | OAuth 2.0 para API pública |
| `analytics` | Métricas e dashboard de hábitos |

### Modelo de Dados Principal

```
User
 ├── id, email, password_hash, name, avatar_url
 ├── plan (FREE | PRO), created_at
 └── refresh_tokens[]

Bookmark
 ├── id, url, title, description, favicon_url
 ├── screenshot_url, is_public, is_read
 ├── created_at, read_at, updated_at
 ├── user_id (owner)
 ├── tags[] (M:N)
 ├── collections[] (M:N)
 ├── annotations[]
 └── versions[] (histórico)

Collection
 ├── id, name, description, is_public
 ├── owner_id
 └── members[] → CollectionMember { user_id, role: VIEWER|EDITOR|ADMIN }

Tag
 └── id, name, color, user_id

Annotation
 └── id, content, highlight_text, bookmark_id, user_id

ReadingList
 ├── id, name, user_id
 └── items[] → ReadingListItem { bookmark_id, position, completed_at }

BookmarkVersion
 └── id, bookmark_id, title, description, tags_snapshot, changed_at

WebhookSubscription
 └── id, url, events[], secret, user_id, is_active

BrokenLinkCheck
 └── id, bookmark_id, status_code, checked_at, is_broken
```

### Autenticação e Segurança

- **JWT de acesso** com expiração curta (15 minutos)
- **Refresh token** rotativo armazenado em cookie HttpOnly (7 dias)
- **Spring Security** com filtro customizado para extração do JWT
- **Rate limiting** por IP e por usuário (Redis + Bucket4j)
- **CORS** configurado por ambiente (dev / prod)
- **HTTPS** obrigatório em produção (Heroku fornece por padrão)

---

## Estratégia de CI/CD

### Fluxo de Branches

```
main              ← produção (Heroku)
  └── develop     ← integração contínua
        ├── feature/XXX   ← novas funcionalidades
        ├── fix/XXX        ← correções
        └── chore/XXX      ← infra, dependências
```

**Regras:**
- Nenhum push direto em `main` ou `develop`
- PRs exigem aprovação + todos os checks passando
- Squash merge para `develop`; merge commit para `main`

### Pipeline GitHub Actions

#### 1. Pipeline de Pull Request (`.github/workflows/pr.yml`)

Disparado em todo PR para `develop`:

```
PR Aberto / Atualizado
        │
        ▼
┌───────────────────┐
│  Backend CI       │
│  - Compilar       │
│  - Testes unit.   │
│  - Testes integr. │
│  - Cobertura ≥80% │
│  - Checkstyle     │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  Frontend CI      │
│  - npm install    │
│  - Lint (ESLint)  │
│  - Testes (Vitest)│
│  - Build prod.    │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  Análise estática │
│  SonarCloud       │
│  (code smells,    │
│   duplicações,    │
│   vulnerab.)      │
└─────────┬─────────┘
          │
          ▼
       ✅ ou ❌ → bloqueia merge
```

#### 2. Pipeline de Deploy para Staging (`.github/workflows/staging.yml`)

Disparado em merge para `develop`:

```
Merge em develop
        │
        ▼
┌─────────────────────┐
│  Build Docker Images │
│  backend + frontend  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Push para          │
│  GitHub Container   │
│  Registry           │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Deploy Heroku      │
│  (staging app)      │
│  heroku-staging     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Testes E2E         │
│  Playwright         │
│  contra staging     │
└──────────┬──────────┘
           │
           ▼
       ✅ Staging validado
```

#### 3. Pipeline de Release para Produção (`.github/workflows/prod.yml`)

Disparado em merge para `main` (via PR de `develop → main`):

```
Merge em main
        │
        ▼
┌─────────────────────┐
│  Reutiliza imagem   │
│  já validada em     │
│  staging            │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Migrações DB       │
│  Flyway apply       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Deploy Heroku Prod │
│  Zero-downtime      │
│  (Preboot ativado)  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Smoke tests        │
│  (health check,     │
│   endpoints críticos│
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Criar GitHub       │
│  Release + tag      │
│  semântico          │
└──────────┬──────────┘
           │
           ▼
       🚀 Em produção
```

### Ferramentas de Qualidade

| Ferramenta | Finalidade |
|---|---|
| **JUnit 5 + Mockito** | Testes unitários do backend |
| **Testcontainers** | Testes de integração com PostgreSQL real |
| **Rest-Assured** | Testes de API no backend |
| **Vitest** | Testes unitários do frontend |
| **Playwright** | Testes E2E ponta a ponta |
| **SonarCloud** | Análise estática de código |
| **Flyway** | Migrações versionadas do banco de dados |
| **Checkstyle** | Estilo de código Java |
| **ESLint + Prettier** | Estilo de código TypeScript/React |

### Variáveis de Ambiente por Ambiente

```
                DEV         STAGING       PROD
DATABASE_URL    local PG    Heroku PG     Heroku PG
JWT_SECRET      local       GitHub Secret GitHub Secret
REDIS_URL       local       Heroku Redis  Heroku Redis
LOG_LEVEL       DEBUG       INFO          WARN
CORS_ORIGINS    localhost   staging URL   prod URL
```

---

## Backlog por Sprint

> Sprints de **2 semanas**. Total estimado: **12 sprints (~6 meses)**.

---

### Sprint 1 — Fundação e Autenticação

**Objetivo:** Ter um backend funcional com auth completo e frontend com telas de entrada.

#### Backend
- [ ] Configurar projeto Spring Boot com estrutura de pacotes
- [ ] Configurar PostgreSQL local e Flyway com migration inicial
- [ ] Implementar entidade `User` e repositório JPA
- [ ] Implementar endpoint `POST /api/auth/register`
- [ ] Implementar endpoint `POST /api/auth/login` com JWT de acesso
- [ ] Implementar refresh token rotativo (`POST /api/auth/refresh`)
- [ ] Implementar endpoint `POST /api/auth/logout` (invalidar refresh token)
- [ ] Configurar Spring Security com filtro JWT
- [ ] Testes unitários dos serviços de auth (cobertura ≥ 80%)
- [ ] Testes de integração dos endpoints com Testcontainers

#### Frontend
- [ ] Configurar projeto React + Vite + Tailwind + TypeScript
- [ ] Configurar React Router com rotas públicas e protegidas
- [ ] Configurar Axios com interceptor de refresh token automático
- [ ] Tela de registro com validação de formulário
- [ ] Tela de login com tratamento de erros
- [ ] Zustand store para estado de autenticação
- [ ] Redirect automático pós-login

#### DevOps
- [ ] Repositório no GitHub com branch protection em `main` e `develop`
- [ ] Workflow de PR: build + testes backend e frontend
- [ ] Configurar dois apps no Heroku (staging e prod)
- [ ] Configurar GitHub Secrets (JWT_SECRET, DATABASE_URL, etc.)

---

### Sprint 2 — CRUD de Bookmarks e Tags

**Objetivo:** Usuário consegue salvar, editar, excluir e listar seus bookmarks com tags.

#### Backend
- [ ] Entidades `Bookmark` e `Tag` com relacionamento M:N
- [ ] `POST /api/bookmarks` — criar bookmark
- [ ] `GET /api/bookmarks` — listar com paginação e filtro por tag
- [ ] `GET /api/bookmarks/{id}` — detalhe
- [ ] `PUT /api/bookmarks/{id}` — editar
- [ ] `DELETE /api/bookmarks/{id}` — excluir (soft delete)
- [ ] `GET /api/tags` — listar tags do usuário
- [ ] `POST /api/tags`, `PUT /api/tags/{id}`, `DELETE /api/tags/{id}`
- [ ] Validação de propriedade (usuário só acessa seus bookmarks)
- [ ] Testes de integração para todos os endpoints

#### Frontend
- [ ] Tela principal com grid de cards (layout da imagem de referência)
- [ ] Sidebar com lista de tags e contadores
- [ ] Componente `BookmarkCard` com favicon, título, descrição e tags
- [ ] Modal de criação e edição de bookmark
- [ ] Filtro por tag com seleção múltipla
- [ ] Paginação infinita ou por páginas
- [ ] Feedback de loading e erro com estados vazios

#### DevOps
- [ ] Deploy automático para staging em merge no `develop`

---

### Sprint 3 — Captura Automática de Metadados

**Objetivo:** Ao colar uma URL, o sistema preenche título, descrição e favicon automaticamente.

#### Backend
- [ ] Serviço `MetadataFetcherService` que faz fetch da URL
- [ ] Extração de Open Graph tags (og:title, og:description, og:image)
- [ ] Extração de favicon via link tag e fallback para /favicon.ico
- [ ] `GET /api/bookmarks/metadata?url=` — endpoint para prévia antes de salvar
- [ ] Timeout e tratamento de erros para URLs inacessíveis
- [ ] Cache do resultado por URL (Redis, TTL 24h) para evitar refetch
- [ ] Detecção de bookmark duplicado na criação (`409 Conflict`)
- [ ] Testes unitários do MetadataFetcherService com mocks HTTP

#### Frontend
- [ ] Input de URL com preview ao perder foco (debounce 500ms)
- [ ] Card de preview com thumbnail, título e descrição preenchidos
- [ ] Indicador de carregamento durante fetch de metadados
- [ ] Alerta de duplicata com link para o bookmark existente
- [ ] Campo para sobrescrever título e descrição automaticamente preenchidos

---

### Sprint 4 — Busca e Histórico de Versões

**Objetivo:** Busca full-text funcional e rastreabilidade de edições.

#### Backend
- [ ] Configurar full-text search no PostgreSQL (tsvector + GIN index)
- [ ] `GET /api/bookmarks?q=` com busca em título, descrição e tags
- [ ] Ordenação por relevância e por data
- [ ] Entidade `BookmarkVersion` criada a cada edição
- [ ] `GET /api/bookmarks/{id}/versions` — listar histórico
- [ ] `POST /api/bookmarks/{id}/versions/{versionId}/restore` — reverter
- [ ] Testes de busca com dados realistas

#### Frontend
- [ ] Barra de busca global com resultados em tempo real (debounce)
- [ ] Destaque do termo buscado nos resultados
- [ ] Drawer de histórico de versões do bookmark
- [ ] Comparação visual entre versão atual e anterior
- [ ] Botão de restaurar versão com confirmação

---

### Sprint 5 — Coleções e Permissões

**Objetivo:** Usuário organiza bookmarks em coleções e compartilha com outras pessoas.

#### Backend
- [ ] Entidades `Collection` e `CollectionMember` (roles: VIEWER, EDITOR, ADMIN)
- [ ] CRUD de coleções com validação de propriedade
- [ ] `POST /api/collections/{id}/members` — convidar membro por e-mail
- [ ] `PUT /api/collections/{id}/members/{userId}` — alterar papel
- [ ] `DELETE /api/collections/{id}/members/{userId}` — remover membro
- [ ] Adicionar / remover bookmark de coleção
- [ ] Listar bookmarks de uma coleção com verificação de acesso
- [ ] Testes de integração para todos os cenários de permissão

#### Frontend
- [ ] Sidebar atualizada com seção de Coleções
- [ ] Modal de criação e edição de coleção
- [ ] Drawer de gerenciamento de membros com papéis
- [ ] Fluxo de convite por e-mail com estado de pendente
- [ ] Indicador visual de coleções compartilhadas vs. pessoais
- [ ] Seleção de coleção ao criar/editar bookmark

---

### Sprint 6 — Anotações e Lista de Leitura

**Objetivo:** Usuário enriquece bookmarks com notas e organiza o que quer ler.

#### Backend
- [ ] Entidade `Annotation` com conteúdo e highlight opcional
- [ ] CRUD de anotações por bookmark
- [ ] Entidades `ReadingList` e `ReadingListItem` (posição + conclusão)
- [ ] CRUD de listas de leitura
- [ ] `PUT /api/reading-lists/{id}/items/reorder` — reordenar itens
- [ ] `POST /api/reading-lists/{id}/items/{itemId}/complete` — marcar como lido
- [ ] Cálculo de progresso da lista (% concluído)

#### Frontend
- [ ] Painel lateral de anotações dentro do detalhe do bookmark
- [ ] Editor de texto para anotações (rich text simples)
- [ ] Tela de Listas de Leitura com drag-and-drop para reordenar
- [ ] Barra de progresso por lista
- [ ] Checkbox de conclusão por item
- [ ] Quick action no BookmarkCard para adicionar à lista de leitura

---

### Sprint 7 — Verificação de Links Quebrados

**Objetivo:** Sistema verifica periodicamente se os links ainda funcionam.

#### Backend
- [ ] `BrokenLinkCheckJob` com Spring Scheduler (roda diariamente)
- [ ] Verificação de status HTTP para todos os bookmarks ativos
- [ ] Entidade `BrokenLinkCheck` com resultado e timestamp
- [ ] Marcar bookmark como quebrado após 3 falhas consecutivas
- [ ] `GET /api/bookmarks?broken=true` — filtrar links quebrados
- [ ] `POST /api/bookmarks/{id}/recheck` — verificar manualmente
- [ ] Notificação por e-mail ao detectar link quebrado (async)

#### Frontend
- [ ] Badge de alerta em bookmarks com link quebrado
- [ ] Filtro "Links quebrados" na sidebar
- [ ] Banner de aviso no detalhe do bookmark quebrado
- [ ] Botão de verificar novamente com feedback visual

#### DevOps
- [ ] Configurar Heroku Scheduler para disparar o job diário
- [ ] Configurar serviço de e-mail (SendGrid ou Mailgun via add-on)

---

### Sprint 8 — Importação e Exportação

**Objetivo:** Usuário migra bookmarks do browser e faz backup dos seus dados.

#### Backend
- [ ] Parser de arquivo HTML exportado por Chrome/Firefox/Safari
- [ ] Importação em background com progresso acompanhável
- [ ] Deduplicação durante importação
- [ ] `POST /api/bookmarks/import` — upload de arquivo HTML
- [ ] `GET /api/bookmarks/import/{jobId}` — acompanhar progresso
- [ ] `GET /api/bookmarks/export` — exportar no formato HTML padrão
- [ ] `GET /api/bookmarks/export?format=json` — exportar em JSON

#### Frontend
- [ ] Tela de Importação com upload por arrasto de arquivo
- [ ] Barra de progresso da importação com contagem de itens
- [ ] Resumo pós-importação (importados, duplicatas ignoradas, erros)
- [ ] Botões de exportação (HTML e JSON) nas configurações

---

### Sprint 9 — API Pública com OAuth 2.0

**Objetivo:** Terceiros podem integrar com a plataforma em nome do usuário.

#### Backend
- [ ] Implementar servidor OAuth 2.0 com Spring Authorization Server
- [ ] Fluxo Authorization Code com PKCE
- [ ] Escopos: `bookmarks:read`, `bookmarks:write`, `collections:read`
- [ ] `GET /api/v1/bookmarks` — API pública versionada
- [ ] Documentação completa com SpringDoc / Swagger UI
- [ ] Rate limiting por token OAuth (Bucket4j + Redis)
- [ ] Testes de integração do fluxo OAuth

#### Frontend
- [ ] Tela de Developer Settings com criação de OAuth App
- [ ] Tela de autorização de terceiros (consent screen)
- [ ] Listagem de apps autorizados com opção de revogar
- [ ] Documentação integrada da API (SwaggerUI embutido)

---

### Sprint 10 — Webhooks e Notificações

**Objetivo:** Usuário conecta a plataforma a sistemas externos via webhooks.

#### Backend
- [ ] Entidade `WebhookSubscription` com URL, eventos e secret HMAC
- [ ] CRUD de webhooks
- [ ] Dispatcher assíncrono de webhooks (Spring Events + Thread Pool)
- [ ] Assinatura HMAC-SHA256 no header de cada requisição
- [ ] Log de entregas com status e resposta do servidor destino
- [ ] Retry automático com backoff exponencial (3 tentativas)
- [ ] `POST /api/webhooks/{id}/test` — disparo de teste manual

#### Frontend
- [ ] Tela de gerenciamento de webhooks
- [ ] Seleção de eventos por webhook (checkboxes)
- [ ] Log de entregas com status (sucesso / falha) e payload
- [ ] Botão de reenviar entrega falha
- [ ] Instrução de verificação de assinatura HMAC

---

### Sprint 11 — Dashboard de Analytics

**Objetivo:** Usuário visualiza seus hábitos de uso e métricas da plataforma.

#### Backend
- [ ] Endpoints de métricas agregadas por período
- [ ] Bookmarks salvos por semana/mês
- [ ] Domínios mais frequentes
- [ ] Tags com maior crescimento
- [ ] Taxa de leitura (salvos vs. lidos)
- [ ] Tempo médio entre salvar e ler
- [ ] Job semanal que gera e envia digest por e-mail

#### Frontend
- [ ] Tela de Analytics com gráficos (Recharts ou Chart.js)
- [ ] Gráfico de linha: bookmarks salvos ao longo do tempo
- [ ] Gráfico de pizza: distribuição por domínio
- [ ] Tabela de tags mais usadas com sparkline de tendência
- [ ] Card de taxa de leitura com meta configurável
- [ ] Configuração do digest semanal (ativar/desativar, dia e hora)

---

### Sprint 12 — Polimento, Testes E2E e Preparação de Portfólio

**Objetivo:** Produto estável, documentado e pronto para ser demonstrado.

#### Qualidade
- [ ] Cobertura de testes E2E com Playwright (fluxos críticos)
  - Registro e login
  - Criar bookmark com metadados automáticos
  - Compartilhar coleção e aceitar convite
  - Verificar link quebrado manualmente
  - Importar arquivo HTML do browser
- [ ] Corrigir todos os issues do SonarCloud
- [ ] Revisão de performance (lazy loading, paginação, índices DB)
- [ ] Revisão de segurança (OWASP Top 10 checklist)

#### Documentação
- [ ] README completo com arquitetura, como rodar local e variáveis de ambiente
- [ ] Documentação de contribuição (CONTRIBUTING.md)
- [ ] Changelog versionado (CHANGELOG.md)
- [ ] Coleção Postman/Insomnia exportada da API
- [ ] Diagrama do banco de dados (DBDiagram ou similar)
- [ ] ADRs (Architecture Decision Records) dos principais decisões

#### Portfólio
- [ ] Deploy em produção com domínio customizado
- [ ] Landing page descrevendo o produto e suas funcionalidades
- [ ] Seed de dados de demonstração para recrutadores visitarem
- [ ] Vídeo de demonstração (2-3 min) para o README

---

## Uso de Orquestração Multi-Agêntica no Desenvolvimento

A ideia é usar agentes para paralelizar o trabalho de desenvolvimento em cada sprint. Exemplo prático:

### Divisão de trabalho por agente em uma sprint típica

```
Sprint Master (você)
│
├── Agente A: Backend - Domínio e Persistência
│   └── Entidades JPA, repositórios, migrações Flyway
│
├── Agente B: Backend - Serviços e Regras de Negócio
│   └── Services, validators, exceptions customizadas
│
├── Agente C: Backend - Controllers e Testes
│   └── REST controllers, DTOs, testes de integração
│
└── Agente D: Frontend - Componentes e Integração
    └── Componentes React, hooks, integração com API
```

### Critérios de divisão eficiente

- Cada agente recebe um contexto independente (sem dependências circulares)
- Contratos de API definidos antes da paralelização (OpenAPI spec primeiro)
- Testes de integração rodam no pipeline e validam que o trabalho dos agentes se integra corretamente
- Revisão no final de cada sprint para garantir coesão

---

## Checklist de Demonstração para Recrutadores

Antes de apresentar o projeto em entrevista:

- [ ] CI/CD pipeline visível no GitHub Actions com histórico de execuções
- [ ] SonarCloud dashboard público com métricas de qualidade
- [ ] README com arquitetura documentada e diagrama
- [ ] Deploy em produção estável com dados de seed
- [ ] Pelo menos 80% de cobertura de testes no backend
- [ ] Testes E2E funcionando no pipeline
- [ ] Histórico de commits organizado por sprint e feature
- [ ] PRs com descrições detalhadas e code review documentado (mesmo que autoreviewed)
- [ ] Issues e milestone do GitHub usados para rastrear o backlog

---

## Estimativas de Esforço

| Sprint | Semanas | Complexidade |
|---|---|---|
| 1 — Fundação e Auth | 2 | Média |
| 2 — CRUD e Tags | 2 | Baixa |
| 3 — Metadados automáticos | 2 | Média |
| 4 — Busca e Versões | 2 | Média-Alta |
| 5 — Coleções e Permissões | 2 | Alta |
| 6 — Anotações e Leitura | 2 | Média |
| 7 — Links Quebrados | 2 | Média |
| 8 — Importação/Exportação | 2 | Média |
| 9 — API Pública OAuth | 2 | Alta |
| 10 — Webhooks | 2 | Alta |
| 11 — Analytics | 2 | Média |
| 12 — Polimento e Portfólio | 2 | Baixa |
| **Total** | **24 semanas** | — |

> **Dica:** Sprints 1 a 6 já formam um MVP sólido para portfólio (3 meses). As demais sprints elevam o projeto para um nível de produto real.
