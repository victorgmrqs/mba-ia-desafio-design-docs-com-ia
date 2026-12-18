# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Feature** | Webhooks outbound de mudança de status de pedido |
| **Autor** | Victor |
| **Status** | Rascunho para revisão técnica |
| **Data** | 2026-11-22 |
| **Documentos** | [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/) · [TRACKER](TRACKER.md) |

> **Convenção de leitura.** Itens marcados **[Reunião]** têm origem direta na transcrição (ver [TRACKER](TRACKER.md)). Itens marcados **[Proposta]** são detalhes de implementação **derivados** do código ou necessários para tornar a decisão executável, mas **não decididos explicitamente na reunião**; devem ser confirmados na revisão técnica. Nada aqui altera o código existente: este é um documento de projeto.

## 1. Contexto e motivação técnica

O OMS (`order-management-api`, Node ≥ 20, TypeScript, Express 4, Prisma 5 + MySQL 8, Zod, Pino) não possui eventos, filas nem webhooks. A mudança de status ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de `this.prisma.$transaction(...)`, que valida a transição (`canTransition`), debita/repõe estoque, faz `tx.order.update` e `tx.orderStatusHistory.create`. Três clientes B2B fazem polling em `GET /orders` e exigem notificação em menos de 10 segundos **[Reunião]**. Ver [RFC](RFC.md) para o problema e as alternativas; aqui está o "como construir".

## 2. Objetivos técnicos

1. Registrar o evento de mudança de status **na mesma transação** de `changeStatus` (atomicidade) — [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-007](adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md).
2. Entregar eventos por HTTPS assinado (HMAC-SHA256) com latência de polling ≤ 2s — [ADR-002](adrs/ADR-002-worker-separado-em-polling.md), [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md).
3. Tolerar indisponibilidade do cliente com retry exponencial e DLQ — [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md).
4. Garantir at-least-once com `X-Event-Id` — [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md).
5. Expor API de configuração, rotação de secret, histórico de entregas e replay de DLQ.
6. Não introduzir dependências novas e manter o padrão modular — [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md).

## 3. Escopo e exclusões

**Dentro:** tabelas `webhook_endpoints`, `webhook_outbox`, `webhook_dead_letter`, `webhook_deliveries`; módulo `src/modules/webhooks`; worker `src/worker.ts`; hook em `changeStatus`; endpoints da seção 5; erros `WEBHOOK_*`.

**Fora (explicitamente descartado/adiado na reunião):**
- E-mail de aviso ao cliente quando o webhook falha (próxima fase) — [09:37] Larissa.
- Rate limiting de saída (observar e decidir depois) — [09:39] Larissa.
- Dashboard/painel visual (projeto separado do time de frontend) — [09:40] Larissa.
- Arquivamento de linhas entregues da outbox (~30 dias) — [09:08] Diego.
- Múltiplos workers / ordering global — [09:13] Larissa.
- Webhooks inbound (cliente → plataforma) — [09:02] Marcos.
- Envio de `items` no payload — [09:43] Diego.

## 4. Fluxos detalhados

### 4.1 Modelo de dados **[Proposta de schema; nomes de tabela e colunas de negócio vêm da reunião]**

Todos os ids são UUID (`@default(uuid()) @db.Char(36)`), como em `prisma/schema.prisma` [09:51 Larissa].

```prisma
enum WebhookOutboxStatus { PENDING PROCESSING FAILED DELIVERED }   // pendente, processando, falhou, entregue [09:08]

model WebhookEndpoint {                     // @@map("webhook_endpoints")
  id                      String   @id @default(uuid()) @db.Char(36)
  customerId              String   @db.Char(36)          // relação com Customer
  url                     String   @db.VarChar(2048)     // https obrigatório
  secret                  String   @db.VarChar(128)      // secret vigente, única por endpoint
  previousSecret          String?  @db.VarChar(128)      // secret anterior, válida no grace period
  previousSecretExpiresAt DateTime?                      // rotação + 24h
  events                  Json                           // lista de OrderStatus assinados
  active                  Boolean  @default(true)
  createdAt               DateTime @default(now())
  updatedAt               DateTime @updatedAt
  @@index([customerId, active])
}

model WebhookOutbox {                       // @@map("webhook_outbox")
  id            String   @id @default(uuid()) @db.Char(36)   // = X-Event-Id
  webhookId     String   @db.Char(36)
  orderId       String   @db.Char(36)
  eventType     String   @db.VarChar(64)                     // "order.status_changed"
  payload       Json                                         // snapshot renderizado na inserção
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int      @default(0)
  nextAttemptAt DateTime @default(now())                     // [Proposta] agenda do backoff
  lockedAt      DateTime?                                    // [Proposta] recuperação de PROCESSING órfão
  lastError     String?  @db.VarChar(500)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  @@index([status, createdAt])                               // índices pedidos na reunião [09:08]
  @@index([status, nextAttemptAt])
  @@index([orderId])
}

model WebhookDeadLetter {                   // @@map("webhook_dead_letter") [09:18]
  id            String   @id @default(uuid()) @db.Char(36)
  eventId       String   @db.Char(36)                        // id original da outbox
  webhookId     String   @db.Char(36)
  orderId       String   @db.Char(36)
  payload       Json
  failureReason String   @db.VarChar(500)
  attempts      Int
  failedAt      DateTime @default(now())
  replayedAt    DateTime?
  replayedById  String?  @db.Char(36)                        // auditoria do replay [09:36]
  @@index([webhookId])
}

model WebhookDelivery {                     // @@map("webhook_deliveries") — histórico [09:34]
  id             String   @id @default(uuid()) @db.Char(36)
  eventId        String   @db.Char(36)
  webhookId      String   @db.Char(36)
  attempt        Int
  success        Boolean
  statusCode     Int?
  requestPayload Json
  responseBody   String?  @db.VarChar(2000)                  // truncado
  durationMs     Int
  errorCode      String?  @db.VarChar(64)                    // WEBHOOK_DELIVERY_*
  createdAt      DateTime @default(now())
  @@index([webhookId, createdAt])
}
```

### 4.2 Criação do evento na outbox (dentro de `changeStatus`)

```mermaid
sequenceDiagram
  participant C as OrderController.changeStatus
  participant S as OrderService.changeStatus
  participant DB as MySQL (tx)
  participant P as publishWebhookEvent(tx, …)
  C->>S: changeStatus(id, {toStatus, reason}, userId)
  S->>DB: BEGIN; findUnique(order+items)
  S->>S: canTransition? estoque (debit/replenish)
  S->>DB: order.update; orderStatusHistory.create
  S->>P: publishWebhookEvent(tx, order, from, to)
  P->>DB: SELECT webhook_endpoints WHERE customerId AND active AND events ∋ to
  alt há endpoints interessados
    P->>DB: INSERT webhook_outbox (1 linha por endpoint, status=PENDING, payload=snapshot)
  else nenhum
    P-->>S: no-op (nada inserido) [09:34]
  end
  S->>DB: COMMIT (ou ROLLBACK total se qualquer passo falhar) [09:40]
```

Regras: (a) o `payload` é montado na inserção (snapshot) com os campos do §5.8; (b) um `id` UUID novo por linha, que será o `X-Event-Id`; (c) qualquer exceção propaga e reverte toda a transação; (d) o payload não contém `items`, portanto a verificação de 64KB não é feita aqui (ver §7.3 e matriz de erros) para que um erro de tamanho **nunca** possa reverter uma mudança de status.

### 4.3 Processamento pelo worker

```mermaid
flowchart TD
  A[loop a cada 2s] --> B[recuperar PROCESSING órfãos<br/>lockedAt < now-limite → PENDING]
  B --> C[SELECT status IN PENDING,FAILED<br/>AND nextAttemptAt ≤ now<br/>ORDER BY createdAt LIMIT batch]
  C -->|vazio| A
  C --> D[marcar PROCESSING + lockedAt]
  D --> E[carregar endpoint; ativo?]
  E -->|inativo/removido| X[DLQ com motivo WEBHOOK_NOT_FOUND, ver §4.5]
  E --> F{payload > 64KB?}
  F -->|sim| Y[DLQ direto: WEBHOOK_PAYLOAD_TOO_LARGE]
  F -->|não| G[assinar HMAC-SHA256 + montar headers]
  G --> H[POST HTTPS timeout 10s]
  H -->|2xx| I[DELIVERED + registrar delivery success]
  H -->|erro/timeout/não-2xx| J[registrar delivery failure; attempts++]
  J -->|tentativas restantes| K[FAILED + nextAttemptAt = now + backoff]
  J -->|esgotado| L[INSERT webhook_dead_letter; remover da outbox]
```

- **Polling:** intervalo de 2 segundos entre ciclos [09:09]; ciclos nunca se sobrepõem (aguarda término do lote antes do próximo `sleep`). **[Proposta]** processamento sequencial dentro do lote, por `createdAt`, para preservar a ordem por `order_id` com um único worker [09:12].
- **Batch pequeno** [09:08]: valor inicial **[Proposta]** 10 eventos/ciclo, configurável.
- **Recuperação de órfãos [Proposta]:** se o worker cair com eventos em `PROCESSING`, o ciclo seguinte devolve a `PENDING` os que tiverem `lockedAt` mais antigo que um limite (ex.: 60s, > timeout de 10s); isso reforça o at-least-once (o evento pode ser reenviado, e o cliente deduplica).
- **Shutdown:** `SIGINT`/`SIGTERM` interrompem o loop, aguardam o lote em curso e chamam `prisma.$disconnect()`, espelhando `src/server.ts`.
- **Sucesso:** HTTP `2xx` **[Proposta]** (a reunião não definiu o critério).

### 4.4 Retry

| Tentativa nº | Quando ocorre | Se falhar | Fonte |
|---|---|---|---|
| 1 (inicial) | no primeiro ciclo de polling após a inserção | agenda a tentativa 2 em +1 min | [09:17] Diego |
| 2 (1ª retentativa) | +1 minuto | agenda +5 min | idem |
| 3 (2ª retentativa) | +5 minutos | agenda +30 min | idem |
| 4 (3ª retentativa) | +30 minutos | agenda +2 h | idem |
| 5 (4ª retentativa) | +2 horas | agenda +12 h | idem |
| 6 (5ª retentativa) | +12 horas | → **DLQ** | [09:17]–[09:18] |

Backoff somado = 14h36 (≈ "quase 15 horas") [09:17]. **Leitura adotada [Proposta]:** 1 tentativa inicial + 5 retentativas (5 intervalos). A frase "5 tentativas" [09:48] admite leitura alternativa (5 envios no total); parametrizar `RETRY_DELAYS_MS = [60_000, 300_000, 1_800_000, 7_200_000, 43_200_000]` num único módulo para trocar sem reescrever (questão em aberto nº 6 do RFC). Cada falha incrementa `attempts`, grava `lastError` e uma linha em `webhook_deliveries`.

### 4.5 DLQ e replay

1. Esgotadas as tentativas (ou erro permanente, ex.: payload > 64KB), uma transação insere em `webhook_dead_letter` (payload, `failureReason`, `attempts`, `failedAt`) e remove a linha da outbox [09:18].
2. `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (role **ADMIN**, `requireRole('ADMIN')`) recoloca o evento na outbox como `PENDING`, com `attempts = 0`, **mantendo o mesmo `id` (= `X-Event-Id`)** **[Proposta]** — assim o cliente consegue deduplicar um replay de algo que já tenha processado.
3. O replay grava `replayedAt`/`replayedById` e emite log Pino `webhook_dlq_replayed` com `userId` e `eventId` (auditoria) [09:36 Sofia].
4. Endpoint removido/inativo: se o webhook foi removido, o evento vai para a DLQ com motivo `WEBHOOK_NOT_FOUND` **[Proposta]**; o replay falha com `WEBHOOK_NOT_FOUND` enquanto o endpoint não existir.

### 4.6 Rotação de secret

1. `POST /api/v1/webhooks/:id/rotate-secret` gera nova secret; a vigente passa a `previousSecret` com `previousSecretExpiresAt = now + 24h`; a nova secret é devolvida **uma única vez** na resposta [09:21–09:22].
2. Após o prazo, `previousSecret` deixa de ser considerada (limpeza lazy no worker/service) — "depois disso, a antiga morre".
3. **Lacuna a fechar [Proposta]:** a reunião não definiu como o cliente valida "as duas ao mesmo tempo". O remetente é a plataforma; por isso, durante o grace period o worker deve enviar **duas assinaturas** (uma por secret) no `X-Signature`, separadas por vírgula, p.ex. `sha256=<hexNova>,sha256=<hexAntiga>`. Registrado como questão em aberto no [RFC](RFC.md) para decisão de Sofia/Diego. Se nova rotação ocorrer dentro do grace period, a anterior é substituída (só uma `previousSecret`).

## 5. Contratos públicos

Todos os endpoints ficam sob o prefixo `/api/v1` (onde `buildApiRouter` monta os módulos, `src/routes/index.ts`), exigem `Authorization: Bearer <JWT>` (`authenticate`) e respondem erros no formato `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`). Os corpos de gestão seguem **camelCase**, como o restante da API; o **payload entregue ao cliente** segue **snake_case**, como definido na reunião [09:43] (diferença intencional, documentar no portal). O `customerId` vem no body/query, **não** do JWT [09:32 Larissa].

### 5.1 `POST /api/v1/webhooks` — cadastrar webhook  **[Reunião: 09:31]**

Roles: ADMIN ou OPERATOR (qualquer autenticada) [09:36–09:37].

Request:
```json
{
  "customerId": "6f0f7a53-3a0c-4a8c-9d0b-1c2a1f4e9b11",
  "url": "https://api.atlascomercial.example/hooks/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```
Response `201 Created` (a **secret é devolvida só aqui**, gerada pela plataforma [09:31]):
```json
{
  "id": "b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10",
  "customerId": "6f0f7a53-3a0c-4a8c-9d0b-1c2a1f4e9b11",
  "url": "https://api.atlascomercial.example/hooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_4f9c1e7a...(gerada)",
  "createdAt": "2026-11-22T12:00:00.000Z"
}
```
Status: `201`; `400` `VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENTS`; `401`; `404` `WEBHOOK_CUSTOMER_NOT_FOUND`.

### 5.2 `GET /api/v1/webhooks?customerId=&page=&pageSize=` — listar **[Reunião: 09:33]**

Request (sem corpo; filtros na query):
```http
GET /api/v1/webhooks?customerId=6f0f7a53-3a0c-4a8c-9d0b-1c2a1f4e9b11&page=1&pageSize=20
Authorization: Bearer <JWT>
```
Response `200 OK` (usa `paginated()` de `src/shared/http/response.ts`; `secret` **não** é retornada **[Proposta]**):
```json
{
  "data": [
    { "id": "b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10", "customerId": "6f0f7a53-3a0c-4a8c-9d0b-1c2a1f4e9b11",
      "url": "https://api.atlascomercial.example/hooks/oms", "events": ["SHIPPED","DELIVERED"], "active": true }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```
Status: `200`; `400` `VALIDATION_ERROR`; `401`.

### 5.3 `PATCH /api/v1/webhooks/:id` — editar **[Reunião: 09:33]**

Request (todos os campos opcionais):
```http
PATCH /api/v1/webhooks/b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10
Authorization: Bearer <JWT>
Content-Type: application/json

{ "url": "https://novo.atlascomercial.example/hooks", "events": ["DELIVERED"], "active": false }
```
Response `200 OK` (recurso atualizado, sem `secret`):
```json
{
  "id": "b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10",
  "customerId": "6f0f7a53-3a0c-4a8c-9d0b-1c2a1f4e9b11",
  "url": "https://novo.atlascomercial.example/hooks",
  "events": ["DELIVERED"],
  "active": false,
  "createdAt": "2026-11-22T12:00:00.000Z",
  "updatedAt": "2026-11-22T15:30:00.000Z"
}
```
Status: `200`; `400` `VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENTS`; `401`; `404` `WEBHOOK_NOT_FOUND`.
Semântica: a edição vale para eventos **futuros**; eventos já na outbox mantêm o snapshot e são enviados à URL vigente no momento da entrega **[Proposta]**.

### 5.4 `DELETE /api/v1/webhooks/:id` — remover **[Reunião: 09:33]**

Request (sem corpo):
```http
DELETE /api/v1/webhooks/b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10
Authorization: Bearer <JWT>
```
Response:
```http
HTTP/1.1 204 No Content
```
Status: `204`; `401`; `404` `WEBHOOK_NOT_FOUND`.
Semântica **[Proposta]**: eventos pendentes desse endpoint vão à DLQ com motivo `WEBHOOK_NOT_FOUND` no próximo ciclo (§4.5).

### 5.5 `POST /api/v1/webhooks/:id/rotate-secret` — rotacionar secret **[Reunião: 09:21; caminho é Proposta]**

Request (sem corpo):
```http
POST /api/v1/webhooks/b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10/rotate-secret
Authorization: Bearer <JWT>
```
Response `200 OK` (nova secret devolvida uma única vez):
```json
{ "id": "b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10", "secret": "whsec_a81d2c...(nova)", "previousSecretExpiresAt": "2026-11-23T12:00:00.000Z" }
```
Status: `200`; `401`; `404` `WEBHOOK_NOT_FOUND`. A secret anterior permanece válida por 24h (§4.6).

### 5.6 `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas **[Reunião: 09:34]**

Retorna as entregas mais recentes (até **100**) com sucesso/falha, payload, resposta e tempo de resposta. Query opcional `page`/`pageSize` (máx. 100, como `listOrdersQuerySchema`).

Request (sem corpo):
```http
GET /api/v1/webhooks/b7c1d4f2-0e6a-4b6f-9c1e-3b5a8d2e7f10/deliveries?page=1&pageSize=100
Authorization: Bearer <JWT>
```
Response `200 OK`:
```json
{
  "data": [
    {
      "id": "0d9e3a2b-5f41-4c7e-8a10-6e2b9c7d1a44",
      "eventId": "e5a1c8f0-7b32-4d9a-a6c4-91f3b2d08e15",
      "attempt": 1,
      "success": false,
      "statusCode": 503,
      "requestPayload": { "event_id": "e5a1c8f0-7b32-4d9a-a6c4-91f3b2d08e15", "event_type": "order.status_changed" },
      "responseBody": "Service Unavailable",
      "durationMs": 412,
      "errorCode": "WEBHOOK_DELIVERY_HTTP_ERROR",
      "createdAt": "2026-11-22T12:03:10.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```
Status: `200`; `400` `VALIDATION_ERROR`; `401`; `404` `WEBHOOK_NOT_FOUND`.

### 5.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — replay de DLQ **[Reunião: 09:18, 09:35–09:36]**

Role **ADMIN obrigatória** (`requireRole('ADMIN')`).

Request (sem corpo; o `id` é o do item em `webhook_dead_letter`):
```http
POST /api/v1/admin/webhooks/dead-letter/5a0b7c1e-9d3f-4e28-b4a6-2c8d1f6e3b90/replay
Authorization: Bearer <JWT de usuário ADMIN>
```
Response `202 Accepted` **[Proposta: o código HTTP não foi discutido]**:
```json
{ "deadLetterId": "5a0b7c1e-9d3f-4e28-b4a6-2c8d1f6e3b90", "eventId": "e5a1c8f0-7b32-4d9a-a6c4-91f3b2d08e15", "status": "PENDING", "replayedBy": "a1b2c3d4-0000-4000-8000-000000000001" }
```
Status: `202`; `401`; `403` `FORBIDDEN` (OPERATOR); `404` `WEBHOOK_DEAD_LETTER_NOT_FOUND` / `WEBHOOK_NOT_FOUND`; `409` `WEBHOOK_EVENT_ALREADY_QUEUED`.

### 5.8 Entrega ao cliente (contrato de saída) **[Reunião: 09:43–09:45]**

`POST <url do cliente>` — `Content-Type: application/json`, timeout 10s [09:42], limite de corpo 64KB [09:24].

| Header | Valor |
|---|---|
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento (= `webhook_outbox.id`) |
| `X-Signature` | `sha256=<hex(HMAC-SHA256(secret, corpoBruto))>` (formato `sha256=` **[Proposta]**) |
| `X-Timestamp` | momento do envio (ISO 8601), permite ao cliente detectar replay |
| `X-Webhook-Id` | id do endpoint cadastrado |

Corpo:
```json
{
  "event_id": "e5a1c8f0-7b32-4d9a-a6c4-91f3b2d08e15",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-22T12:03:07.412Z",
  "order_id": "2f6b0a77-91c4-4a3e-b6d5-8e7c1a9d3f02",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f0f7a53-3a0c-4a8c-9d0b-1c2a1f4e9b11",
  "total_cents": 125990
}
```
Resposta esperada do cliente: qualquer `2xx` = sucesso **[Proposta]**; demais = falha com retry.

## 6. Matriz de erros previstos

Todos estendem `AppError` (`src/shared/errors/app-error.ts`) por meio de classes em `src/modules/webhooks/webhook.errors.ts` (arquivo novo, a criar) **[Proposta de arquivo]**, e são exportados como as demais classes de `src/shared/errors/index.ts` quando fizer sentido. Prefixo `WEBHOOK_` em todos [09:28–09:29].

| Código | HTTP | Quando ocorre | Base | Origem |
|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente (get/patch/delete/rotate/deliveries/replay) | `NotFoundError`-like | [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | URL ausente, mal formada ou `http` (só `https`) | `BadRequestError` | [09:23] Sofia, [09:28] Bruno |
| `WEBHOOK_SECRET_REQUIRED` | — (interno) | Invariante defensiva no worker: endpoint sem secret vigente no momento de assinar. Como a secret é sempre gerada pela plataforma [09:31], o caso só ocorre por dado corrompido; o evento **não é enviado sem assinatura** e vai direto à DLQ | `AppError` | [09:28] Bruno (código citado); uso **[Proposta]** |
| `WEBHOOK_INVALID_EVENTS` | 400 | `events` vazio ou com status que não é `OrderStatus` | `BadRequestError` | [Proposta] a partir de [09:33] |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `customerId` inexistente no cadastro | `NotFoundError`-like | [Proposta] (`customerId` no body, [09:32]) |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item de DLQ inexistente no replay | `NotFoundError`-like | [Proposta] a partir de [09:18] |
| `WEBHOOK_EVENT_ALREADY_QUEUED` | 409 | Replay de evento que já está na outbox | `ConflictError` | [Proposta] |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | — (interno) | Payload > 64KB: **não envia**, vai direto à DLQ | `AppError` | [09:23]–[09:24] |
| `WEBHOOK_DELIVERY_TIMEOUT` | — (interno) | Sem resposta em 10s; conta como falha e agenda retry | `AppError` | [09:42] |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | — (interno) | Resposta não-2xx do cliente | `AppError` | [Proposta] |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | — (interno) | DNS/conexão/TLS recusados | `AppError` | [Proposta] |
| `UNAUTHORIZED` / `FORBIDDEN` / `VALIDATION_ERROR` | 401 / 403 / 400 | Já existentes, reaproveitados | `src/shared/errors/http-errors.ts` | [09:29], [09:36] |

Erros "internos" são gravados em `webhook_deliveries.errorCode`/`webhook_outbox.lastError`, não retornados por HTTP. Erros inesperados continuam caindo no `500 INTERNAL_SERVER_ERROR` do `errorMiddleware`.

## 7. Estratégias de resiliência

### 7.1 Timeouts
- **10 segundos** por chamada HTTP do worker [09:42]. **[Proposta]** `fetch` nativo do Node ≥ 20 com `AbortSignal.timeout(10_000)` (sem nova dependência; `package.json` exige `node >= 20`).

### 7.2 Retries e backoff
- Política da §4.4: `1m / 5m / 30m / 2h / 12h`, depois DLQ [09:17]. Sem jitter (não decidido); candidato a revisão se houver rajadas de retry.

### 7.3 Fallbacks
- **Cliente indisponível:** retry e DLQ; o fluxo de pedidos **nunca** é afetado.
- **Payload > 64KB:** erro, sem truncar [09:23]. A checagem ocorre **no worker** e leva à DLQ (não no `changeStatus`), para que nenhum erro de tamanho possa reverter uma mudança de status **[Proposta]**; na prática o payload enxuto (sem `items`) está muito abaixo do limite.
- **Falha de inserção na outbox:** rollback total da mudança de status [09:40] — escolha deliberada por consistência sobre disponibilidade.
- **Worker caiu:** os eventos permanecem na outbox; ao reiniciar, retoma e recupera `PROCESSING` órfãos (§4.3).
- **Fallback por e-mail:** fora de escopo [09:37].

### 7.4 Idempotência e ordenação
- At-least-once; deduplicação pelo cliente via `X-Event-Id` ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)).
- Ordenação por `order_id` só com um único worker e **sem backoff pendente**: um evento em retry pode ser ultrapassado por um evento posterior do mesmo pedido, porque o retry agenda `nextAttemptAt` no futuro. Isso é uma **limitação conhecida adicional [Proposta]** à limitação declarada em [09:13]; o cliente pode usar `timestamp`/`from_status`→`to_status` para reordenar.

## 8. Observabilidade

A reunião decidiu apenas reusar o **Pino** existente, "sem botar nada novo" [09:29 Bruno]. Métricas e tracing **não foram discutidos**; abaixo está o que é possível **sem nova dependência** **[Proposta]**.

### 8.1 Logs (Pino, `src/shared/logger/index.ts`)
Eventos em `snake_case`, como `server_started`/`http_request` no código atual:

| Evento | Nível | Campos |
|---|---|---|
| `webhook_worker_started` / `webhook_worker_stopped` | info | `pollIntervalMs`, `batchSize` |
| `webhook_outbox_enqueued` | info | `eventId`, `webhookId`, `orderId`, `toStatus` |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `attempt`, `statusCode`, `durationMs` |
| `webhook_delivery_failed` | warn | `eventId`, `webhookId`, `attempt`, `errorCode`, `statusCode?`, `nextAttemptAt` |
| `webhook_moved_to_dlq` | error | `eventId`, `webhookId`, `attempts`, `failureReason` |
| `webhook_dlq_replayed` | info | `eventId`, `deadLetterId`, **`userId`** (auditoria [09:36]) |
| `webhook_secret_rotated` | info | `webhookId`, `userId` (nunca a secret) |

Segurança: **nunca** logar `secret`, `previousSecret` nem `X-Signature`; incluir `*.secret`, `*.previousSecret` e `*.signature` em `redactPaths` do logger. Reaproveitar `requestId` (`src/middlewares/request-logger.middleware.ts`) nos logs dos endpoints de gestão.

### 8.2 Métricas
Sem biblioteca de métricas no projeto (`package.json`). Proposta: (a) emitir contadores como logs estruturados; (b) expor consultas SQL operacionais sobre as tabelas:

| Métrica | Definição |
|---|---|
| `webhook_outbox_pending` | `COUNT(*)` com status `PENDING`/`FAILED` |
| `webhook_outbox_oldest_pending_age_seconds` | idade do mais antigo pendente (alerta se > 10s sustentado: SLA de < 10s [09:02]) |
| `webhook_deliveries_total{result}` | sucesso vs. falha (`webhook_deliveries`) |
| `webhook_delivery_duration_ms` | `durationMs` das entregas |
| `webhook_dead_letter_total` | linhas em `webhook_dead_letter` sem `replayedAt` |
| `webhook_retries_total` | soma de `attempts > 1` |

Adoção de Prometheus/OpenTelemetry fica como questão em aberto, a depender do time de Plataforma.

### 8.3 Tracing
Sem OpenTelemetry. Correlação por identificadores: `eventId` (= `X-Event-Id`, presente na outbox, nos logs, em `webhook_deliveries` e no header enviado ao cliente), `webhookId` (= `X-Webhook-Id`) e `orderId`. Isso permite seguir um evento do `PATCH /orders/:id/status` até a última tentativa de entrega e a DLQ.

## 9. Integração com o sistema existente

Caminhos reais do repositório base e como o módulo de webhooks se integra a cada um:

| Arquivo | Integração |
|---|---|
| `src/modules/orders/order.service.ts` | **Ponto crítico.** `changeStatus` passa a chamar `publishWebhookEvent(tx, order, from, to)` **dentro** do callback de `this.prisma.$transaction`, depois de `tx.orderStatusHistory.create` e antes do `tx.order.findUnique` final. O `order` já carregado (com `items`) fornece `id`, `orderNumber`, `customerId` e `totalCents`. Falhas propagam e revertem tudo, como as demais operações da transação ([ADR-007](adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md)). O construtor de `OrderService` **não muda**. `create()` não é alterado nesta feature (ver RFC, questão 7). |
| `src/modules/orders/order.status.ts` | Fonte do enum de status e das transições (`canTransition`, `OrderStatus` do `@prisma/client`). O filtro `events` do webhook é validado contra `OrderStatus` (Zod `z.nativeEnum`, como em `order.schemas.ts`); nenhuma regra de transição é alterada. |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Classes `Webhook*Error` estendem `AppError`/`NotFoundError`/`BadRequestError`/`ConflictError`/`UnprocessableEntityError` (mesmo padrão de `InsufficientStockError` e `InvalidStatusTransitionError`), com códigos `WEBHOOK_*` ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)). |
| `src/middlewares/error.middleware.ts` | **Sem alteração.** Já converte `AppError`, `ZodError` e erros Prisma (`P2002`, `P2025`) no formato `{ error: { code, message, details } }`. |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas; `requireRole('ADMIN')` apenas no replay da DLQ. O `AuthUser.id` alimenta `replayedById` e o log de auditoria. |
| `src/middlewares/validate.middleware.ts` | Todos os endpoints usam `validate({ body, params, query })` com schemas Zod em `webhook.schemas.ts`, como `order.routes.ts`. |
| `src/routes/index.ts` | `buildApiRouter` ganha `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e o roteador administrativo em `/admin/webhooks`; o tipo `Controllers` ganha `webhooks`. |
| `src/app.ts` | `buildControllers` instancia `WebhookRepository`/`WebhookService`/`WebhookController` (padrão dos demais módulos) e `Controllers` passa a retornar `webhooks`. |
| `src/server.ts` | Referência para o novo `src/worker.ts`: mesmo padrão de `bootstrap()`, `logger`, `SIGINT`/`SIGTERM` e `$disconnect`. O processo da API **não** executa o worker [09:11]. |
| `src/config/database.ts` | O worker usa `createPrismaClient()` para ter **seu próprio `PrismaClient`** (mesma `DATABASE_URL`) [09:30]; não reutiliza a instância `prisma` exportada pelo processo da API. |
| `src/config/env.ts` | **[Proposta]** parâmetros opcionais com default (intervalo de polling 2000ms, batch 10, timeout 10000ms), validados em Zod, mantendo o padrão `envSchema`. |
| `src/shared/logger/index.ts` | Logger único do worker e do módulo; `redactPaths` ampliado para campos de secret/assinatura (§8.1). |
| `src/shared/http/response.ts` | `paginated()` reaproveitado nas listagens (`GET /webhooks`, `GET /webhooks/:id/deliveries`). |
| `prisma/schema.prisma` | Novos models/enums da §4.1 e relação `Customer`↔`WebhookEndpoint`; nova migration em `prisma/migrations/` (**nesta etapa documental, sem alterar nada**). |
| `package.json` | Novo script `"worker": "tsx --env-file=.env src/worker.ts"` (espelhando `dev`) e, para produção, `node --env-file=.env dist/worker.js`, já coberto por `tsconfig.build.json` [09:11]. |
| `tests/setup.ts` e `tests/orders.test.ts` | O `beforeEach` limpa tabelas em ordem; as novas tabelas devem entrar na limpeza e os testes de `changeStatus` devem verificar a linha de outbox (§11). |

**Estrutura nova de arquivos** (todos **a criar**; ainda não existem no repositório; os existentes só mudam como descrito acima):
```
src/worker.ts
src/modules/webhooks/
  webhook.controller.ts   webhook.service.ts   webhook.repository.ts
  webhook.routes.ts       webhook.schemas.ts   webhook.errors.ts
  webhook.publisher.ts    # publishWebhookEvent(tx, order, from, to)
  webhook.processor.ts    # lógica do worker (ou webhook.worker.ts) [09:28]
  webhook.signer.ts       # HMAC-SHA256 (node:crypto)
```

## 10. Dependências e compatibilidade

- **Runtime:** Node ≥ 20 (`engines` em `package.json`); `fetch`/`AbortSignal.timeout` e `node:crypto` nativos — **nenhuma dependência nova** [09:29].
- **Banco:** MySQL 8.0 (`docker-compose.yml`); `JSON` e índices compostos suportados; migration via Prisma 5.22 (`prisma migrate`). Mesmo banco/`DATABASE_URL` para API e worker [09:11].
- **Compatibilidade retroativa:** nenhuma rota ou contrato existente muda; clientes sem webhook cadastrado não geram linhas na outbox [09:34].
- **Implantação:** dois processos (API e `npm run worker`); o worker precisa do mesmo `.env`.
- **Limite de transação do Prisma:** `$transaction` interativa tem timeout padrão de 5s no Prisma 5; a consulta + inserção extras devem permanecer curtas (índice `[customerId, active]`).
- **Segurança:** revisão de código de HMAC e geração de secret pela Sofia, ≥ 2 dias úteis antes do deploy [09:46].

## 11. Critérios de aceite técnicos

1. Mudar o status via `PATCH /api/v1/orders/:id/status` para um status assinado cria **exatamente uma** linha em `webhook_outbox` por webhook interessado, na mesma transação; se a inserção falha, o status **não** muda.
2. Webhook que não assina o status destino **não** gera linha.
3. O evento é entregue em **< 10s** com endpoint saudável (pior caso: 2s de polling + chamada).
4. O corpo é assinado com HMAC-SHA256 e o cliente consegue validar `X-Signature` com a secret do endpoint; headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` presentes.
5. Resposta não-2xx ou timeout de 10s agenda retry com os intervalos 1m/5m/30m/2h/12h; esgotadas as tentativas o evento vai para `webhook_dead_letter`.
6. Replay: `ADMIN` consegue; `OPERATOR` recebe `403`; o log `webhook_dlq_replayed` registra o `userId`.
7. Cadastro com `http://…` retorna `400` com `WEBHOOK_INVALID_URL`.
8. Rotação: após `rotate-secret`, a secret antiga permanece válida por 24h e depois deixa de ser aceita.
9. Payload > 64KB não é enviado e termina na DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`.
10. O worker roda como processo separado (`npm run worker`) e reinicia sem perder eventos pendentes.
11. Nenhum arquivo existente de `src/`, `prisma/` ou `tests/` é alterado **neste desafio** (somente documentação).
12. Logs não contêm secret nem assinatura.

## 12. Riscos e mitigação

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Inserção na outbox alonga a transação de `changeStatus` (já pesada [09:04]) | Média | Médio | Insert só se houver interessado; índice `[customerId, active]`; payload enxuto |
| Evento em `PROCESSING` órfão após crash do worker | Média | Médio | `lockedAt` + recuperação no ciclo; at-least-once e dedupe no cliente |
| Ordem de eventos de um mesmo pedido invertida por causa de retry | Média | Baixo/Médio | Documentar limitação; cliente ordena por `timestamp`; evolução futura (particionar por `order_id`) [09:13] |
| Vazamento de secret (em log do cliente ou da plataforma) | Baixa | Alto | Secret por endpoint, rotação com grace de 24h, `redactPaths`, revisão de Sofia |
| Secret armazenada em texto no banco | Média | Alto | Revisão de segurança antes do deploy; avaliar criptografia em repouso (a secret precisa ser recuperável para assinar) |
| Cliente processa duplicatas por não deduplicar | Média | Médio | Documentação destacada no portal [09:26] |
| Acúmulo da outbox (sem arquivamento) | Baixa (no curto prazo) | Médio | Índices em `status`/`created_at`; arquivamento planejado para outra fase [09:08] |
| Cliente com muitos pedidos recebe rajada de chamadas | Média | Médio | Sem rate limiting nesta fase; observar e decidir depois [09:39] |
| Worker único como ponto de falha | Média | Médio | Supervisão do processo; eventos preservados na outbox |
| Prazo (3 sprints, entrega até fim de novembro) | Média | Alto | Escopo enxuto; cortes explícitos (§3); revisão de segurança agendada com antecedência |
