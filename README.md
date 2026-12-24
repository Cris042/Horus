# Horus

[![CI](https://github.com/Cris042/Horus/actions/workflows/ci.yml/badge.svg)](https://github.com/Cris042/Horus/actions/workflows/ci.yml)

Plataforma de observabilidade que junta traces, queries e logs de erro de uma mesma requisição e usa IA para explicar o que aconteceu: resumo do estado, leitura de um trace, causa raiz provável e agrupamento de anomalias.

Para ter o que observar, o repositório inclui um sistema de exemplo: um prontuário médico fictício em microsserviços, com pagamento e emissão de nota numa SAGA. É um projeto de estudo e não usa dados reais de pacientes.

<details>
<summary><strong>Ver a tela de uma SAGA compensada</strong></summary>

A emissão da nota falha, e o pagamento é estornado. A tela mostra os spans, o mapa de serviços, o passo que falhou e as queries.

![Waterfall de uma SAGA compensada no Horus](docs/tasks/T-1011/waterfall-saga-compensada.png)

</details>

## O que ele faz

- **Ciclo de vida da requisição:** spans, queries SQL e logs de erro correlacionados pelo `traceId`.
- **Mapa de serviços e SAGA:** passos, compensações e o ponto exato da falha.
- **IA sobre a telemetria:** resumo, explicação de trace, causa raiz e perguntas em linguagem natural.
- **Alertas:** regras sobre métricas e volume de erros, com envio por e-mail.
- **Privacidade:** dados pessoais são mascarados antes de gravar a telemetria e antes de chamar a IA.

A IA é opcional. Sem `ANTHROPIC_API_KEY`, o restante funciona normalmente.

## Arquitetura

```mermaid
flowchart LR
    LT["Carga<br/>FastAPI + Locust"] --> LB["NGINX"]
    LB --> PR["Prontuário"] & PG["Payment"] & IN["Invoice"] & SO["SAGA"]
    SO --> PG & IN
    IN -->|relatórios| MQ[["RabbitMQ"]] --> WK["Worker Rust"]
    PR & PG & IN & SO & WK -.OTLP.-> OC["OpenTelemetry<br/>Collector"]
    OC --> J["Jaeger"] & L["Loki"] & P["Prometheus"]
    J & L & P --> H["Horus<br/>correlação e painel"]
    H <--> AI["Claude"]
```

| Pasta | Conteúdo |
|---|---|
| `horus/` | A plataforma: API, camada de IA e painel (Quarkus, LangChain4j) |
| `services/` | Prontuário, Payment, Invoice e orquestrador da SAGA (Quarkus, um PostgreSQL por serviço) |
| `worker/` | Relatórios e e-mail, em Rust |
| `loadtest/` | API de carga, em Python |
| `deploy/` | Docker Compose, manifests Kubernetes e configuração de telemetria |

Versões em [`lib.md`](lib.md).

## Um problema que ele ajudou a encontrar

A SAGA rodava numa única transação que atravessava as chamadas HTTP. Se o processo caísse no meio, o registro local era desfeito e o pagamento aprovado ficava órfão, sem nada que permitisse recuperá-lo.

Hoje cada transição é gravada na própria transação, o pagamento é registrado antes da aprovação e uma rotina compensa as SAGAs paradas há mais de 5 minutos. O registro está em [`state.md`](state.md), tarefa T-1010.

## Rodar localmente

Pré-requisitos: JDK 25 e Docker com Compose v2. O sistema completo sobe cerca de 20 containers.

```bash
make up-apps    # empacota e sobe infraestrutura, serviços e Horus
make e2e        # executa uma SAGA com sucesso e outra compensada
make down-apps
```

| Endereço | O que é |
|---|---|
| <http://localhost:8080/horus-panel.html> | Painel do Horus |
| <http://localhost:8088> | Entrada do sistema observado |
| <http://localhost:16686> | Jaeger |
| <http://localhost:3000> | Grafana |

Para ligar a IA, exporte `ANTHROPIC_API_KEY` e `HORUS_AI_ENABLED=true` antes do `make up-apps`. As chamadas são cobradas pela Anthropic. Demais portas, credenciais locais e Kubernetes: [`deploy/README.md`](deploy/README.md).

## Estado

As fases 0 a 10 do [roadmap](docs/ROADMAP.md) foram entregues. O CI executa os testes de cada componente e o fluxo completo em Docker Compose e em Kubernetes (kind). Não há instância pública.

## Documentação

- [`docs/PRD.md`](docs/PRD.md): escopo, requisitos e critérios de aceite
- [`docs/adr/`](docs/adr/README.md): decisões de arquitetura
- [`docs/telemetry/CONTRACT.md`](docs/telemetry/CONTRACT.md): convenções de spans, logs e dados pessoais
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md) e [`docs/ROLES.md`](docs/ROLES.md): fluxo de trabalho e papéis
- [`docs/automacoes-ia.md`](docs/automacoes-ia.md): revisão de PR e rotinas diárias com IA
