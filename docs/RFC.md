# RFC-001: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | Victor |
| **Status** | Em revisão (Request for Comments) |
| **Data** | 2026-11-22 |
| **Revisores** | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [TRACKER](TRACKER.md) · ADRs abaixo |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por **webhooks outbound** sempre que o status de um pedido mudar. O evento é gravado numa tabela **outbox no MySQL, dentro da mesma transação** que altera o pedido ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)). Um **worker em processo separado** (novo entry-point `src/worker.ts`, a criar) faz polling a cada 2s e entrega via HTTP assinado com **HMAC-SHA256** e secret por endpoint ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md), [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)). Falhas seguem **retry exponencial (1m/5m/30m/2h/12h)** e, depois, **DLQ** com replay manual por ADMIN ([ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md)). A garantia é **at-least-once** com `X-Event-Id` ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)). Tudo reaproveita os padrões do projeto ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)). Prazo estimado: 3 sprints, incluindo revisão de segurança.

## 2. Contexto e problema

Três clientes (Atlas Comercial, MaxDistribuição, Nova Cargo) consultam `GET /orders` periodicamente para saber se um pedido mudou, o que torna a integração lenta e cara. A Atlas indicou que pode migrar para um concorrente se não houver entrega até o fim do trimestre. Para eles, "tempo real" significa menos de 10 segundos. O OMS atual (Node.js + TypeScript, Express, Prisma, MySQL) não tem eventos, filas ou webhooks; a mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), numa transação que já atualiza `orders`, `order_status_history` e o estoque. O problema técnico central: notificar sem acoplar nem degradar essa transação, e sem jamais haver status alterado sem evento correspondente.

**Escopo**: somente webhooks de saída (a plataforma envia, o cliente recebe).

## 3. Proposta técnica (visão geral)

```mermaid
flowchart LR
  A[PATCH /orders/:id/status] --> B[OrderService.changeStatus]
  B -->|mesma transação| C[(orders + order_status_history)]
  B -->|mesma transação| D[(webhook_outbox)]
  W[Worker\nsrc/worker.ts\npolling 2s] --> D
  W -->|HTTPS + HMAC\ntimeout 10s| E[Endpoint do cliente]
  W -->|5 retentativas esgotadas| F[(webhook_dead_letter)]
  G[ADMIN: POST /admin/webhooks/dead-letter/:id/replay] --> F
  G -->|recoloca como pendente| D
```

Em linhas gerais (o detalhe de implementação está no [FDD](FDD.md)):

1. **Registro do evento (atômico).** `changeStatus` chama `publishWebhookEvent(tx, …)` ([ADR-007](adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md)); o evento é um snapshot do pedido e só é criado se algum webhook ativo do customer assina aquele status.
2. **Entrega.** O worker (processo à parte, `PrismaClient` próprio) lê em lotes pequenos os eventos pendentes mais antigos e envia o JSON com os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` ([ADR-008](adrs/ADR-008-contrato-do-payload-e-headers.md)).
3. **Resiliência.** Timeout de 10s; falha ⇒ retry com backoff; esgotadas as tentativas ⇒ DLQ em tabela separada, com replay manual restrito à role ADMIN e auditado.
4. **Configuração pela API.** Endpoints para cadastrar, editar, remover e listar webhooks, rotacionar a secret (grace period de 24h) e consultar o histórico de entregas.
5. **Módulo novo** `src/modules/webhooks`, seguindo controller/service/repository/routes/schemas, erros `WEBHOOK_*` sobre `AppError`.

**Garantias e limites assumidos:** at-least-once (cliente deduplica por `X-Event-Id`); ordering apenas por `order_id` e apenas com um único worker; latência esperada < 10s (pior caso de polling: 2s).

## 4. Alternativas consideradas

| # | Alternativa | Trade-off que levou ao descarte | Origem |
|---|---|---|---|
| 1 | **Chamada HTTP síncrona** dentro do `OrderService` | Cliente lento trava a transação de status; cliente offline forçaria rollback. | [09:04] Bruno, [09:06] Diego |
| 2 | **Redis Streams / broker** | Nova infraestrutura para um time pequeno: overengineering diante do outbox no MySQL existente. | [09:07] Larissa, Diego |
| 3 | **Trigger do MySQL** para acordar o worker | Sem listener nativo (como `LISTEN/NOTIFY`); a trigger só executa SQL e exigiria improviso. Polling de 2s já atende. | [09:09] Diego |
| 4 | **Retry indefinido** ou **apenas 3 tentativas** | Indefinido deixa evento pendurado; 3 tentativas não cobrem indisponibilidades de ~2h. | [09:15]–[09:16] Diego |
| 5 | **Exactly-once** | Exige coordenação dos dois lados; at-least-once + `X-Event-Id` resolve ~99% dos casos. | [09:25] Diego |
| 6 | **Secret global** da plataforma | Vazamento de uma expõe todas. | [09:21] Sofia |

## 5. Questões em aberto

1. **Rate limiting de saída** — 50 mudanças em 1 minuto geram 50 chamadas ao cliente? Decisão: *observar e decidir depois* [09:38–09:39 Diego, Larissa].
2. **Notificação por e-mail ao cliente** quando o webhook falha repetidamente — fora desta fase; reavaliar após medir impacto [09:37 Marcos, Larissa].
3. **Escalabilidade do worker** — com múltiplos workers a ordering por `order_id` se perde; alternativas citadas: particionar por `order_id` ou lock pessimista [09:12–09:13 Diego].
4. **Arquivamento de linhas entregues da outbox** (~30 dias) — explicitamente fora do escopo da feature [09:08 Diego].
5. **Endurecimento de autorização do CRUD** de webhooks (hoje qualquer role autenticada) [09:36–09:37 Marcos, Sofia].
6. **Contagem de tentativas** — "5 tentativas" com 5 intervalos implica 1 tentativa inicial + 5 retentativas (≈14h36 de janela); confirmar a leitura [09:17 Diego, 09:48 Larissa]. *Ponto levantado durante a redação deste RFC, não na reunião.*
7. **Evento na criação do pedido** — `OrderService.create` grava histórico `null → PENDING`; a reunião só tratou "mudança de status". Decidir se `PENDING` inicial gera evento. *Ponto levantado na análise do código, não na reunião.*
8. **Validação durante o grace period** — a reunião define que a secret antiga "fica válida por 24h em paralelo" [09:21 Sofia], mas não como o cliente a utiliza, já que a plataforma é quem assina. Proposta no FDD (§4.6): enviar duas assinaturas em `X-Signature` durante o período. Precisa de aprovação de Sofia/Diego. *Lacuna identificada na redação.*
9. **Ordenação com retry** — um evento em backoff pode ser ultrapassado por um evento posterior do mesmo pedido; a reunião só trata a perda de ordering com múltiplos workers [09:12–09:13 Diego]. Ver FDD §7.4. *Lacuna identificada na redação.*

## 6. Impacto e riscos

| Área | Impacto |
|---|---|
| **Código existente** | Alteração localizada em `OrderService.changeStatus`; novas tabelas Prisma (migration); novo módulo, novo entry-point `src/worker.ts` e script `npm run worker`. |
| **Operação** | Um processo adicional (worker) para implantar, monitorar e reiniciar. |
| **Performance** | Inserção extra na transação de status (já considerada pesada). |
| **Segurança** | Secrets por endpoint armazenadas e rotacionadas; revisão da Sofia (≥ 2 dias úteis antes do deploy). |
| **Clientes** | Devem tratar duplicatas e validar HMAC; Marcos documenta no portal. |

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Transação de status mais lenta | Média | Médio | Inserir só se houver webhook interessado; índices; payload enxuto |
| Worker único como ponto de falha | Média | Médio | Processo supervisionado; eventos permanecem na outbox e são retomados |
| Vazamento de secret | Baixa | Alto | Secret por endpoint, rotação com grace period de 24h, redação em logs |
| Cliente ignora duplicidade | Média | Médio | Documentação destacada sobre `X-Event-Id` |

**Prazo:** 3 sprints (outbox/DLQ; worker/retry; CRUD, deliveries, integração, HMAC e revisão de segurança) [09:46 Larissa]; meta de entrega à Atlas: fim de novembro [09:45 Marcos].

## 7. Decisões relacionadas (ADRs)

- [ADR-001 — Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker separado em polling](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003 — Retry com backoff e DLQ](adrs/ADR-003-retry-backoff-e-dlq.md)
- [ADR-004 — HMAC-SHA256 e secret por endpoint](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)
- [ADR-005 — At-least-once com X-Event-Id](adrs/ADR-005-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007 — Publicação do evento na transação de pedidos](adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md)
- [ADR-008 — Contrato do payload e headers](adrs/ADR-008-contrato-do-payload-e-headers.md)
