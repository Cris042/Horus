# Automações e skills de IA

> Conteúdo que antes ficava no README.

## 🧠 Skills adotadas (review e monitoramento)

Instaladas via [`skillfish`](https://www.npmjs.com/package/skillfish) a partir de `affaan-m/everything-claude-code`:

```bash
npx skillfish add affaan-m/everything-claude-code docker-patterns
npx skillfish add affaan-m/everything-claude-code postgres-patterns
npx skillfish add affaan-m/everything-claude-code security-review
npx skillfish add affaan-m/everything-claude-code backend-patterns
npx skillfish add affaan-m/everything-claude-code database-migrations
npx skillfish add affaan-m/everything-claude-code benchmark
```

| Skill | Uso |
|---|---|
| `security-review` | Segurança: injeção, segredos, authz, vazamento de PII |
| `backend-patterns` | Boas práticas de API, camadas, tratamento de erro |
| `postgres-patterns` | Modelagem, índices, queries sargáveis, anti-padrões |
| `jpa-patterns` | **N+1**, fetch join, `@BatchSize`, `EntityGraph` |
| `database-migrations` | Migrações seguras, reversíveis, zero-downtime |
| `docker-patterns` | Imagens, multi-stage, segurança de contêiner |
| `benchmark` | Regressões e custo de desempenho |


## 🤖 CI/CD e automações de IA

Todos os workflows estão em [`.github/workflows/`](../.github/workflows/) e usam **Claude** via `anthropics/claude-code-action`.

### Review automatizado por PR
- **[`code-review.yml`](../.github/workflows/code-review.yml)** — em cada Pull Request, revisa o diff usando as skills, com foco em **boas práticas, segurança e desempenho (N+1 e full table scan)**. Publica achados como comentários por severidade. Rubrica em [`.github/code-review-guidelines.md`](../.github/code-review-guidelines.md).

### Rotinas diárias de monitoramento com IA
Executam 1× por dia (cron) e **pulam automaticamente** se faltarem secrets:

| Rotina | Workflow | O que faz |
|---|---|---|
| **Auditoria de dependências** | [`daily-dependency-audit.yml`](../.github/workflows/daily-dependency-audit.yml) | Mapeia todas as dependências (Trivy), e se houver vulnerabilidade **crítica**, **abre um PR** com a sugestão de correção (bump de versão). |
| **Análise de logs** | [`daily-log-analysis.yml`](../.github/workflows/daily-log-analysis.yml) | Lê os logs de erro das últimas 24h (Loki) e **abre uma issue** com os problemas prováveis no código e causas raiz. |
| **Análise de banco/queries** | [`daily-db-analysis.yml`](../.github/workflows/daily-db-analysis.yml) | Analisa `pg_stat_statements` e full scans, identifica **onde o banco é mais exigido**, N+1 e índices ausentes, e **abre uma issue** com as ações de maior impacto. |

### Secrets necessários (Settings → Secrets and variables → Actions)

| Secret | Usado por | Obrigatório |
|---|---|---|
| `ANTHROPIC_API_KEY` | todos os workflows de IA | **Sim** |
| `LOKI_URL` (e opcional `LOKI_TOKEN`) | análise de logs | Para a rotina de logs |
| `DB_DSNS` (URLs psql separadas por espaço) | análise de banco | Para a rotina de banco |

> Sem `ANTHROPIC_API_KEY`, as rotinas de IA são puladas sem falhar. A rotina de banco requer a extensão `pg_stat_statements` habilitada. Endpoints internos (Loki/DB) podem exigir um **runner self-hosted** com acesso de rede.

