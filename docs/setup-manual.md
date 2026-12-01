# Configurações manuais iniciais — Bookmark Manager

> Checklist do que **só você pode fazer** (contas, painéis, segredos e ferramentas da máquina)
> antes do Sprint 1 começar a produzir código.
> Referência: [`roadmap.md`](./roadmap.md).
>
> Legenda: 🔴 bloqueia o Sprint 1 · 🟡 necessário até o Sprint 2 · ⚪ pode esperar a sprint indicada

---

## 0. Pré-requisitos da máquina 🔴

Estado verificado em 01/12/2026:

| Ferramenta | Estado | Ação |
|---|---|---|
| `git` 2.45 | ✅ ok | — |
| `node` 24.19 / `npm` 11.17 | ✅ ok | fixar versão no projeto (`.nvmrc`) |
| `docker` 29.9 | ✅ ok | manter o Docker Desktop rodando (Testcontainers depende dele) |
| `java` 20.0.2 | ⚠️ EOL, não-LTS | **instalar JDK 21 LTS** |
| `mvn` / `gradle` | ❌ | usar Maven Wrapper (`mvnw`) gerado no scaffold |
| `psql` / `redis-cli` | ❌ | não instalar: usar `docker compose exec` |
| `gh` / `heroku` | ❌ | instalar os CLIs (opcional, mas acelera) |

```bash
# JDK 21 LTS (Temurin)
winget install EclipseAdoptium.Temurin.21.JDK
# depois: definir JAVA_HOME para o JDK 21 e conferir
java -version   # deve reportar 21.x

# CLIs opcionais
winget install --id GitHub.cli
# Heroku CLI: instalador em https://devcenter.heroku.com/articles/heroku-cli
```

- [ ] JDK 21 instalado e `JAVA_HOME` apontando para ele
- [ ] Docker Desktop iniciado (`docker info` sem erro)
- [ ] `gh auth login` concluído (se instalou o CLI)

---

## 1. Git local 🔴

```bash
cd "C:/Users/Kauan Sampaio/Workspace/BookMark-Go"
git config core.autocrlf false   # apenas neste repositório
git config core.eol lf
```

O `.gitattributes` da raiz já força `LF` no repositório — sem isso, scripts `.sh` e
`Dockerfile` quebram no runner Linux do GitHub Actions.

- [ ] `core.autocrlf=false` aplicado no repositório
- [ ] `.gitattributes`, `.gitignore` e `.env.example` commitados

---

## 2. GitHub 🔴

### 2.1 Decisão: repositório público ou privado

| | Público | Privado |
|---|---|---|
| SonarCloud | grátis | plano pago |
| Branch protection | grátis | exige GitHub Pro |
| Minutos de Actions | ilimitados | 2.000/mês |

**Recomendação: público** — o roadmap é peça de portfólio e o checklist de recrutadores
exige SonarCloud e pipeline visíveis.

- [ ] Decisão registrada: público / privado

### 2.2 Criar o repositório e as branches

```bash
gh repo create bookmark-go --public --source=. --remote=origin
git push -u origin main
git checkout -b develop && git push -u origin develop
```

- [ ] Repositório criado com `origin` configurado
- [ ] Branches `main` e `develop` publicadas

### 2.3 Proteção de branches (Settings → Rules / Branches)

Para `main` **e** `develop`:

- [ ] Require a pull request before merging
- [ ] Require status checks to pass (marcar `backend-ci`, `frontend-ci`, `sonar` quando existirem)
- [ ] Require branches to be up to date before merging
- [ ] Block force pushes e deletions
- [ ] `develop`: permitir **squash merge** apenas · `main`: permitir **merge commit** apenas

### 2.4 Organização do backlog

- [ ] Labels: `backend`, `frontend`, `devops`, `bug`, `chore`, `docs`
- [ ] Milestones: `Sprint 1` … `Sprint 12`
- [ ] Issues do Sprint 1 criadas a partir do backlog do roadmap

---

## 3. Heroku (GitHub Student Pack) 🟡

> ⚠️ O Heroku não tem mais tier gratuito. O Student Pack dá crédito temporário (~24 meses) e ele
> precisa cobrir **2 apps + 2 Postgres + 2 Redis**. Confira os preços atuais antes de assumir que
> cabe: se não couber, use Heroku só em produção e um Postgres gratuito (Neon/Supabase) em staging.

- [ ] Student Pack ativado (verificação de estudante)
- [ ] App `bookmark-go-staging` criado
- [ ] App `bookmark-go-prod` criado
- [ ] Add-on Heroku Postgres em cada app
- [ ] Add-on Heroku Key-Value Store (Redis) em cada app
- [ ] `heroku stack:set container -a <app>` nos dois apps
- [ ] Preboot ativado em `bookmark-go-prod` (`heroku features:enable preboot -a bookmark-go-prod`)
- [ ] Config Vars definidas por app:

| Variável | staging | prod |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `staging` | `prod` |
| `JWT_SECRET` | segredo próprio | segredo próprio |
| `CORS_ORIGINS` | URL do staging | URL de produção |
| `LOG_LEVEL` | `INFO` | `WARN` |

- [ ] Adiado — Sprint 7: Heroku Scheduler + add-on de e-mail (SendGrid/Mailgun)
- [ ] Adiado — Sprint 12: domínio customizado

---

## 4. GitHub Secrets e Variables 🔴

Settings → Secrets and variables → Actions:

| Nome | Tipo | Como obter |
|---|---|---|
| `HEROKU_API_KEY` | secret | `heroku authorizations:create -d github-actions` |
| `HEROKU_EMAIL` | secret | e-mail da conta Heroku |
| `HEROKU_STAGING_APP` | variable | `bookmark-go-staging` |
| `HEROKU_PROD_APP` | variable | `bookmark-go-prod` |
| `JWT_SECRET` | secret | `openssl rand -base64 64` |
| `SONAR_TOKEN` | secret | SonarCloud → My Account → Security |
| `SONAR_ORGANIZATION` | variable | slug da organização no SonarCloud |
| `SONAR_PROJECT_KEY` | variable | `<org>_bookmark-go` |

`DATABASE_URL` e `REDIS_URL` **não** entram aqui: os add-ons do Heroku injetam em runtime.

- [ ] Todos os secrets/variables acima cadastrados
- [ ] `JWT_SECRET` gerado com entropia real (não usar valor de exemplo)

---

## 5. SonarCloud 🟡

- [ ] Organização criada e vinculada ao GitHub
- [ ] Repositório importado (Project Key anotado)
- [ ] Token gerado e salvo em `SONAR_TOKEN`
- [ ] Quality Gate customizado: cobertura ≥ 80%, 0 bugs, 0 vulnerabilidades
- [ ] "Fail PR check if Quality Gate fails" habilitado

---

## 6. Ambiente local 🔴

```bash
cp .env.example .env      # e preencha POSTGRES_PASSWORD e JWT_SECRET
docker compose up -d
docker compose ps         # postgres e redis devem estar "healthy"
```

Verificação sem instalar clientes:

```bash
docker compose exec postgres psql -U bookmark -d bookmark_go -c "select version();"
docker compose exec redis redis-cli ping    # PONG
```

- [ ] `.env` criado a partir do `.env.example` (e ignorado pelo Git)
- [ ] `docker compose up -d` com os dois serviços `healthy`
- [ ] Conexão ao Postgres e ao Redis validada
- [ ] `.nvmrc` com `24` criado no frontend (Sprint 1)

---

## 7. Segurança da aplicação (configuração, não código) 🔴

- [ ] `JWT_SECRET` distinto por ambiente (local / staging / prod)
- [ ] Access token 15 min · refresh token 7 dias em cookie `HttpOnly; Secure; SameSite=Strict`
- [ ] CORS por perfil — nunca `*` com `allowCredentials=true`
- [ ] `LOG_LEVEL=WARN` em produção (não vazar stack trace)
- [ ] Confirmar que nenhum `.env` real entrou no histórico do Git

---

## 8. Decisões pendentes ⚪

- [ ] `obsidian-vault/` versionado ou no `.gitignore`? (hoje está vazio)
- [ ] Provedor de e-mail do Sprint 7: SendGrid ou Mailgun?
- [ ] Nome/domínio final do produto (afeta CORS, cookies e Sprint 12)

---

## Ordem de execução sugerida

1. JDK 21 + Docker rodando (§0)
2. `git config` local (§1)
3. Repositório + branches + proteção (§2)
4. `.env` + `docker compose up -d` (§6)
5. Secrets do GitHub (§4)
6. Heroku + add-ons + config vars (§3)
7. SonarCloud (§5)

Com os itens 🔴 concluídos, o Sprint 1 pode começar sem bloqueio.
