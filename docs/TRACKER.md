# Tracker de Rastreabilidade

Mapeia cada item dos documentos do pacote ([PRD](PRD.md), [RFC](RFC.md), [FDD](FDD.md) e [ADRs](adrs/)) à sua origem na transcrição (`TRANSCRICAO.md`) ou no código.

**Como ler**
- `Fonte = TRANSCRICAO` → `Localização` é `[hh:mm] Falante` da fala que origina o item.
- `Fonte = CODIGO` → `Localização` é o caminho real do arquivo no repositório.
- Itens com prefixo **[Proposta]** no resumo são **derivações técnicas** necessárias para tornar a decisão executável; a linha aponta a fala que as motiva, **mas elas não foram decididas literalmente na reunião** e devem ser confirmadas na revisão.
- Itens marcados "lacuna da redação" são pontos levantados na análise do código/transcrição que a reunião não resolveu.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL, gravada na mesma transação da mudança de status | TRANSCRICAO | [09:06] Diego |
| ADR-001-A | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Payload gravado como snapshot na inserção (não renderizado no envio) | TRANSCRICAO | [09:52] Larissa |
| ADR-001-B | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | IDs da outbox em UUID, padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-001-C | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Filtro por status aplicado na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| ADR-001-D | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Falha ao inserir na outbox causa rollback do status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-E | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Arquivamento de linhas entregues (~30 dias) fica fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-001-F | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa | Descartado: disparo HTTP síncrono no service de orders | TRANSCRICAO | [09:04] Bruno |
| ADR-001-G | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa | Descartado: Redis Streams (mais infra, overengineering) | TRANSCRICAO | [09:07] Diego |
| ADR-001-H | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Transação atual de changeStatus (update order, history, estoque) é o ponto de integração | CODIGO | src/modules/orders/order.service.ts |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em polling a cada 2s, batch pequeno | TRANSCRICAO | [09:09] Diego |
| ADR-002-A | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-B | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Novo entry-point src/worker.ts e script npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002-C | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | PrismaClient próprio no worker, mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-D | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Single-worker: ordering por order_id, sem garantia global (limitação conhecida) | TRANSCRICAO | [09:13] Larissa |
| ADR-002-E | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa | Descartado: trigger de banco para notificar o worker (MySQL sem listener nativo) | TRANSCRICAO | [09:09] Diego |
| ADR-002-F | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Latência mínima de até 2s aceita | TRANSCRICAO | [09:10] Larissa |
| ADR-002-G | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Modelo do entry-point e shutdown (SIGINT/SIGTERM, $disconnect) já existe no server | CODIGO | src/server.ts |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | 5 intervalos de backoff 1m/5m/30m/2h/12h, depois DLQ | TRANSCRICAO | [09:17] Larissa |
| ADR-003-A | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | DLQ em tabela separada webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-B | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | Replay manual via POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:18] Diego |
| ADR-003-C | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | Replay exige role ADMIN e loga quem executou | TRANSCRICAO | [09:36] Sofia |
| ADR-003-D | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | Timeout de 10s por chamada; estouro vira falha com retry | TRANSCRICAO | [09:42] Diego |
| ADR-003-E | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Alternativa | Descartado: retry indefinido (evento pendurado) | TRANSCRICAO | [09:15] Diego |
| ADR-003-F | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Alternativa | Descartado: apenas 3 tentativas (curto para indisponibilidades de ~2h) | TRANSCRICAO | [09:16] Diego |
| ADR-003-G | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Restrição | requireRole já existe e é usado com ADMIN em users | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, assinatura em X-Signature | TRANSCRICAO | [09:22] Sofia |
| ADR-004-A | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | Secret única por endpoint, não global | TRANSCRICAO | [09:21] Sofia |
| ADR-004-B | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | Rotação via API com grace period de 24h para a secret antiga | TRANSCRICAO | [09:21] Sofia |
| ADR-004-C | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| ADR-004-D | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Restrição | URL do webhook deve ser https (validação no schema Zod) | TRANSCRICAO | [09:23] Sofia |
| ADR-004-E | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Restrição | Revisão de segurança ≥ 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-004-F | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Alternativa | Descartado: secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-G | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Restrição | Logger Pino com redactPaths a ser ampliado para secret/assinatura | CODIGO | src/shared/logger/index.ts |
| ADR-005 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | Garantia at-least-once | TRANSCRICAO | [09:24] Diego |
| ADR-005-A | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | X-Event-Id (UUID gerado ao entrar na outbox) para dedupe no cliente | TRANSCRICAO | [09:25] Diego |
| ADR-005-B | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Trade-off | Responsabilidade de deduplicar passa ao cliente; documentar no portal | TRANSCRICAO | [09:26] Marcos |
| ADR-005-C | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Alternativa | Descartado: exactly-once (coordenação dos dois lados, mais complexo) | TRANSCRICAO | [09:25] Diego |
| ADR-005-D | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Restrição | Dependência uuid já usada no projeto | CODIGO | src/middlewares/request-logger.middleware.ts |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes (AppError, Pino, error middleware, Zod, módulos) | TRANSCRICAO | [09:30] Larissa |
| ADR-006-A | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Módulo src/modules/webhooks com controller, service, repository, routes e schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-B | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Erros estendem AppError com prefixo WEBHOOK_ | TRANSCRICAO | [09:29] Larissa |
| ADR-006-C | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Logger Pino existente e error middleware sem alteração | TRANSCRICAO | [09:29] Bruno |
| ADR-006-D | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | CRUD com qualquer role autenticada; replay com requireRole ADMIN | TRANSCRICAO | [09:36] Larissa |
| ADR-006-E | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Padrão de módulo controller/service/repository/routes/schemas | CODIGO | src/modules/orders/order.routes.ts |
| ADR-006-F | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Hierarquia AppError e erros de domínio existentes | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-G | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Montagem de controllers e routers a ser estendida | CODIGO | src/app.ts |
| ADR-007 | docs/adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md | Decisão | publishWebhookEvent(tx, order, fromStatus, toStatus) chamada dentro de changeStatus | TRANSCRICAO | [09:41] Bruno |
| ADR-007-A | docs/adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md | Decisão | Função recebendo tx, sem injetar repository inteiro no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-007-B | docs/adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md | Restrição | Evento fora da transação perde a garantia | TRANSCRICAO | [09:41] Diego |
| ADR-007-C | docs/adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md | Decisão | Insere só se algum webhook do customer assina o status | TRANSCRICAO | [09:34] Bruno |
| ADR-007-D | docs/adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md | Restrição | OrderService.changeStatus usa this.prisma.$transaction e tx clients | CODIGO | src/modules/orders/order.service.ts |
| ADR-007-E | docs/adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md | Restrição | OrderService.create grava histórico null→PENDING (evento não discutido) | CODIGO | src/modules/orders/order.service.ts |
| ADR-008 | docs/adrs/ADR-008-contrato-do-payload-e-headers.md | Decisão | Payload JSON enxuto: event_id, event_type, timestamp, order_id, order_number, from/to_status, customer_id, total_cents | TRANSCRICAO | [09:43] Diego |
| ADR-008-A | docs/adrs/ADR-008-contrato-do-payload-e-headers.md | Decisão | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | TRANSCRICAO | [09:44] Diego |
| ADR-008-B | docs/adrs/ADR-008-contrato-do-payload-e-headers.md | Decisão | Header adicional X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| ADR-008-C | docs/adrs/ADR-008-contrato-do-payload-e-headers.md | Restrição | Limite de payload 64KB, erro (sem truncar) | TRANSCRICAO | [09:24] Larissa |
| ADR-008-D | docs/adrs/ADR-008-contrato-do-payload-e-headers.md | Decisão | Sem items no payload; detalhes via GET /orders/:id | TRANSCRICAO | [09:43] Diego |
| ADR-008-E | docs/adrs/ADR-008-contrato-do-payload-e-headers.md | Decisão | Timeout de 10s | TRANSCRICAO | [09:42] Diego |
| PRD-CTX-01 | docs/PRD.md | Contexto | Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pediram notificação de status | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Contexto | Clientes fazem polling em GET /orders, lento e caro | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | docs/PRD.md | Restrição | Atlas pode migrar para concorrente se não entregar até fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-04 | docs/PRD.md | Contexto | Aplicação sem eventos/filas/webhooks; módulos auth, users, customers, products, orders | CODIGO | src/routes/index.ts |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificação em < 10s (tempo real para o cliente) | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Zero mudanças de status sem evento | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Janela de retentativas ≈14h36 (1m/5m/30m/2h/12h) | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Atender 3 de 3 clientes solicitantes | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Entrega até fim de novembro em 3 sprints | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-06 | docs/PRD.md | Objetivo | Reduzir o polling em GET /orders dos clientes onboarded (linha de base a definir) | TRANSCRICAO | [09:00] Marcos |
| PRD-ESC-01 | docs/PRD.md | Fora de escopo | E-mail ao cliente em falhas repetidas (próxima fase) | TRANSCRICAO | [09:37] Larissa |
| PRD-ESC-02 | docs/PRD.md | Fora de escopo | Rate limiting de saída (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-ESC-03 | docs/PRD.md | Fora de escopo | Dashboard visual para o cliente | TRANSCRICAO | [09:40] Larissa |
| PRD-ESC-04 | docs/PRD.md | Fora de escopo | Webhooks inbound (somente saída) | TRANSCRICAO | [09:02] Marcos |
| PRD-ESC-05 | docs/PRD.md | Fora de escopo | Arquivamento de eventos entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| PRD-ESC-06 | docs/PRD.md | Fora de escopo | Ordering global e múltiplos workers | TRANSCRICAO | [09:13] Larissa |
| PRD-ESC-07 | docs/PRD.md | Fora de escopo | Exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com url e status desejados; secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | customerId no body/path, não vem do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Editar webhook (PATCH) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remover webhook (DELETE) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer (GET) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro de status por webhook, aplicado na inserção | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Evento registrado na mesma transação da mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Payload JSON com campos definidos, sem items | TRANSCRICAO | [09:43] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id, Content-Type | TRANSCRICAO | [09:44] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Assinatura HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Rotação de secret com grace period de 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Retry com backoff e DLQ após esgotar tentativas | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Replay de DLQ por ADMIN, com log de quem executou | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Histórico de entregas GET /webhooks/:id/deliveries (últimos 100) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | At-least-once; cliente deduplica por X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| PRD-FR-16 | docs/PRD.md | Requisito Funcional | URLs http recusadas; somente https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência < 10s; polling de 2s | TRANSCRICAO | [09:09] Diego |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Entrega não bloqueia a transação de mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Segurança: secret por endpoint, HMAC-SHA256, TLS | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Payload máximo 64KB | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Timeout de 10s | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Worker em processo separado | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Ordering só por order_id e com worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Seguir padrões do projeto e erros WEBHOOK_* | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-08-A | docs/PRD.md | Requisito Não Funcional | Ids em UUID, padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Auditoria do replay | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de design com Larissa, Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-02 | docs/PRD.md | Dependência | Marcos documenta integração no portal de desenvolvedores | TRANSCRICAO | [09:40] Marcos |
| PRD-RISK-01 | docs/PRD.md | Risco | Atraso no prazo de 3 sprints (Atlas fim de novembro) | TRANSCRICAO | [09:46] Larissa |
| PRD-RISK-02 | docs/PRD.md | Risco | Vazamento de secret de cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Cliente processar duplicatas | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-04 | docs/PRD.md | Risco | Transação de mudança de status mais pesada | TRANSCRICAO | [09:04] Bruno |
| PRD-RISK-05 | docs/PRD.md | Risco | Rajada de chamadas a cliente sem rate limiting | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-06 | docs/PRD.md | Risco | Perda de ordem entre eventos de um pedido | TRANSCRICAO | [09:12] Larissa |
| PRD-TEST-01 | docs/PRD.md | Estratégia de testes | Testes de integração seguem Vitest + Supertest de orders | CODIGO | tests/orders.test.ts |
| PRD-TEST-02 | docs/PRD.md | Estratégia de testes | Testes unitários (HMAC, backoff, filtro, schemas Zod) com a configuração Vitest existente | CODIGO | vitest.config.ts |
| PRD-TEST-03 | docs/PRD.md | Estratégia de testes | Worker testado contra servidor simulando 2xx, 5xx e timeout de 10s | TRANSCRICAO | [09:42] Diego |
| PRD-TEST-04 | docs/PRD.md | Estratégia de testes | Revisão de código de segurança (HMAC e geração de secret) pela Sofia | TRANSCRICAO | [09:46] Sofia |
| PRD-TEST-05 | docs/PRD.md | Estratégia de testes | [Proposta] piloto com a Atlas em homologação antes do go-live | TRANSCRICAO | [09:45] Marcos |
| PRD-ACE-01 | docs/PRD.md | Critério de aceite | Cadastro de webhook https com filtro de status devolve a secret (201) | TRANSCRICAO | [09:31] Marcos |
| PRD-ACE-02 | docs/PRD.md | Critério de aceite | POST entregue em < 10s com os 5 headers e assinatura HMAC-SHA256 válida | TRANSCRICAO | [09:44] Diego |
| PRD-ACE-03 | docs/PRD.md | Critério de aceite | Falha no registro do evento impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-ACE-04 | docs/PRD.md | Critério de aceite | Retentativas em 1m/5m/30m/2h/12h e depois DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-ACE-05 | docs/PRD.md | Critério de aceite | Replay só por ADMIN (OPERATOR recebe 403) e logado | TRANSCRICAO | [09:36] Sofia |
| PRD-ACE-06 | docs/PRD.md | Critério de aceite | URL http rejeitada com WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| PRD-ACE-07 | docs/PRD.md | Critério de aceite | Secret antiga válida por 24h após a rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-ACE-08 | docs/PRD.md | Critério de aceite | Histórico com as últimas 100 entregas (sucesso/falha, payload, resposta, tempo) | TRANSCRICAO | [09:34] Marcos |
| RFC-TLDR | docs/RFC.md | Resumo | Outbox MySQL + worker separado + HMAC + retry/DLQ + at-least-once | TRANSCRICAO | [09:48] Larissa |
| RFC-CTX-01 | docs/RFC.md | Contexto | Clientes pedem notificação; "tempo real" = < 10s | TRANSCRICAO | [09:02] Marcos |
| RFC-ESC-01 | docs/RFC.md | Restrição | Somente webhooks outbound | TRANSCRICAO | [09:03] Sofia |
| RFC-PROP-01 | docs/RFC.md | Decisão | changeStatus chama publishWebhookEvent na mesma transação | TRANSCRICAO | [09:41] Bruno |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker lê em lotes pequenos e envia com headers definidos | TRANSCRICAO | [09:08] Diego |
| RFC-PROP-03 | docs/RFC.md | Decisão | Prazo estimado de 3 sprints incluindo revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa | HTTP síncrono descartado: cliente lento trava a transação | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa | Redis Streams descartado: nova infra para time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa | Trigger MySQL descartada: sem listener nativo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa | Retry indefinido ou só 3 tentativas descartados | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa | Exactly-once descartado em favor de at-least-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa | Secret global descartada | TRANSCRICAO | [09:21] Sofia |
| RFC-Q-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída: observar e decidir depois | TRANSCRICAO | [09:39] Diego |
| RFC-Q-02 | docs/RFC.md | Questão em aberto | E-mail ao cliente: próxima fase | TRANSCRICAO | [09:37] Marcos |
| RFC-Q-03 | docs/RFC.md | Questão em aberto | Escala do worker (particionar por order_id ou lock pessimista) | TRANSCRICAO | [09:13] Diego |
| RFC-Q-04 | docs/RFC.md | Questão em aberto | Arquivamento de linhas entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| RFC-Q-05 | docs/RFC.md | Questão em aberto | Endurecimento futuro da autorização do CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-Q-06 | docs/RFC.md | Questão em aberto | Leitura de "5 tentativas" vs 5 intervalos (lacuna da redação) | TRANSCRICAO | [09:17] Diego |
| RFC-Q-07 | docs/RFC.md | Questão em aberto | Evento na criação do pedido: create() grava histórico null→PENDING (lacuna da redação) | CODIGO | src/modules/orders/order.service.ts |
| RFC-Q-08 | docs/RFC.md | Questão em aberto | Como validar duas secrets durante o grace period (lacuna da redação) | TRANSCRICAO | [09:21] Sofia |
| RFC-Q-09 | docs/RFC.md | Questão em aberto | Ordenação com eventos em retry (lacuna da redação) | TRANSCRICAO | [09:12] Diego |
| RFC-RISK-01 | docs/RFC.md | Risco | Worker único como ponto de falha | TRANSCRICAO | [09:12] Diego |
| RFC-IMP-01 | docs/RFC.md | Impacto | Novo processo worker e novo módulo; alteração localizada em order.service | TRANSCRICAO | [09:11] Diego |
| FDD-ESC-01 | docs/FDD.md | Fora de escopo | E-mail, rate limit, dashboard, arquivamento, multi-worker, inbound | TRANSCRICAO | [09:37] Larissa |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | Status da outbox: pendente, processando, falhou, entregue | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | Índices em status e created_at na outbox | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | Tabela webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | Configuração guarda url, secret, customer_id e estado ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-05 | docs/FDD.md | Modelo de dados | [Proposta] webhook_deliveries para o histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-06 | docs/FDD.md | Modelo de dados | [Proposta] nextAttemptAt e lockedAt para agendar retry e recuperar PROCESSING órfão | TRANSCRICAO | [09:17] Diego |
| FDD-DADOS-07 | docs/FDD.md | Modelo de dados | Ids UUID Char(36) e @@map snake_case nos models Prisma | CODIGO | prisma/schema.prisma |
| FDD-FLX-01 | docs/FDD.md | Fluxo | Criação do evento dentro de changeStatus; sem interessados, nada é inserido | TRANSCRICAO | [09:34] Bruno |
| FDD-FLX-02 | docs/FDD.md | Fluxo | Worker em loop de 2s, lote pequeno, ordem por created_at | TRANSCRICAO | [09:09] Diego |
| FDD-FLX-03 | docs/FDD.md | Fluxo | Retry 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLX-04 | docs/FDD.md | Fluxo | Esgotado: move para DLQ em tabela separada | TRANSCRICAO | [09:18] Diego |
| FDD-FLX-05 | docs/FDD.md | Fluxo | Replay recoloca na outbox como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-FLX-06 | docs/FDD.md | Fluxo | Rotação: secret antiga válida por 24h e depois expira | TRANSCRICAO | [09:21] Sofia |
| FDD-FLX-07 | docs/FDD.md | Fluxo | [Proposta] duas assinaturas em X-Signature durante o grace period | TRANSCRICAO | [09:21] Sofia |
| FDD-FLX-08 | docs/FDD.md | Fluxo | [Proposta] recuperação de eventos PROCESSING órfãos (reforça at-least-once) | TRANSCRICAO | [09:24] Diego |
| FDD-FLX-09 | docs/FDD.md | Fluxo | Shutdown do worker espelha server.ts | TRANSCRICAO | [09:11] Diego |
| FDD-FLX-10 | docs/FDD.md | Fluxo | Shutdown com SIGINT/SIGTERM e $disconnect como no server | CODIGO | src/server.ts |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks cadastra e devolve secret (201) | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /webhooks lista por customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /webhooks/:id edita | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /webhooks/:id remove (204) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | Rotação de secret por endpoint da API (caminho proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries: histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay exige ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Payload de saída e headers (X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id) | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | customerId vem no body/query, não do JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | Prefixo /api/v1 e formato de erro { error: { code, message, details } } | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-11 | docs/FDD.md | Contrato | Listagens usam paginated() com { data, pagination } | CODIGO | src/shared/http/response.ts |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED (código citado na reunião; uso como invariante interna do worker é [Proposta]) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (limite 64KB) | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-05 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT (10s) | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-06 | docs/FDD.md | Erro | [Proposta] WEBHOOK_INVALID_EVENTS para filtro inválido | TRANSCRICAO | [09:33] Marcos |
| FDD-ERR-07 | docs/FDD.md | Erro | [Proposta] WEBHOOK_CUSTOMER_NOT_FOUND | TRANSCRICAO | [09:32] Larissa |
| FDD-ERR-08 | docs/FDD.md | Erro | [Proposta] WEBHOOK_DEAD_LETTER_NOT_FOUND e WEBHOOK_EVENT_ALREADY_QUEUED | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-09 | docs/FDD.md | Erro | [Proposta] WEBHOOK_DELIVERY_HTTP_ERROR e WEBHOOK_DELIVERY_NETWORK_ERROR | TRANSCRICAO | [09:15] Diego |
| FDD-ERR-10 | docs/FDD.md | Erro | Prefixo WEBHOOK_ em todos os códigos do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-11 | docs/FDD.md | Erro | Classes estendem AppError como InsufficientStockError | CODIGO | src/shared/errors/app-error.ts |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10s por chamada | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-RES-03 | docs/FDD.md | Resiliência | Payload > 64KB: erro, sem truncar | TRANSCRICAO | [09:23] Sofia |
| FDD-RES-04 | docs/FDD.md | Resiliência | Falha na outbox causa rollback total do status | TRANSCRICAO | [09:40] Bruno |
| FDD-RES-05 | docs/FDD.md | Resiliência | At-least-once com dedupe por X-Event-Id | TRANSCRICAO | [09:25] Diego |
| FDD-RES-06 | docs/FDD.md | Resiliência | Ordering só por order_id e single-worker | TRANSCRICAO | [09:13] Larissa |
| FDD-RES-07 | docs/FDD.md | Resiliência | Fallback por e-mail fora de escopo | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-08 | docs/FDD.md | Resiliência | Runtime Node >= 20 permite fetch/AbortSignal.timeout sem dependência nova | CODIGO | package.json |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Reuso do logger Pino, sem nada novo | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Log de auditoria do replay com o usuário | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | [Proposta] métrica de idade do pendente mais antigo ligada ao SLA < 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | [Proposta] correlação por eventId/webhookId/orderId (tracing sem OpenTelemetry) | TRANSCRICAO | [09:25] Diego |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Eventos de log em snake_case e requestId já existem | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-06 | docs/FDD.md | Observabilidade | redactPaths do Pino a ser ampliado | CODIGO | src/shared/logger/index.ts |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent dentro da $transaction | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | OrderStatus e transições reaproveitados no filtro de eventos | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Webhook*Error estendem AppError/http-errors | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-04 | docs/FDD.md | Integração | errorMiddleware sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | authenticate e requireRole(ADMIN) nas rotas | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | validate() com schemas Zod | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | buildApiRouter ganha /webhooks e /admin/webhooks | CODIGO | src/routes/index.ts |
| FDD-INT-08 | docs/FDD.md | Integração | buildControllers instancia o módulo webhooks | CODIGO | src/app.ts |
| FDD-INT-09 | docs/FDD.md | Integração | worker usa createPrismaClient próprio | CODIGO | src/config/database.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Novos parâmetros opcionais no envSchema | CODIGO | src/config/env.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Novos models/migration Prisma | CODIGO | prisma/schema.prisma |
| FDD-INT-12 | docs/FDD.md | Integração | Novo script worker em package.json | CODIGO | package.json |
| FDD-INT-13 | docs/FDD.md | Integração | Limpeza de tabelas no beforeEach deve incluir as novas tabelas | CODIGO | tests/setup.ts |
| FDD-ACE-01 | docs/FDD.md | Critério de aceite | Evento em < 10s com endpoint saudável | TRANSCRICAO | [09:10] Larissa |
| FDD-ACE-02 | docs/FDD.md | Critério de aceite | Replay: ADMIN pode, OPERATOR recebe 403 | TRANSCRICAO | [09:36] Sofia |
| FDD-ACE-03 | docs/FDD.md | Critério de aceite | http:// rejeitado com WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-ACE-04 | docs/FDD.md | Critério de aceite | Grace period de 24h da secret antiga | TRANSCRICAO | [09:21] Sofia |
| FDD-DEP-01 | docs/FDD.md | Dependência | Mesmo banco e mesma stack para API e worker | TRANSCRICAO | [09:11] Diego |
| FDD-DEP-02 | docs/FDD.md | Dependência | Revisão de segurança ≥ 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-03 | docs/FDD.md | Dependência | MySQL 8.0 no docker-compose | CODIGO | docker-compose.yml |
| FDD-RISK-01 | docs/FDD.md | Risco | Transação de status mais pesada com a inserção extra | TRANSCRICAO | [09:04] Bruno |
| FDD-RISK-02 | docs/FDD.md | Risco | Vazamento de secret (já houve caso em log de cliente) | TRANSCRICAO | [09:22] Diego |
| FDD-RISK-03 | docs/FDD.md | Risco | Acúmulo da outbox sem arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-04 | docs/FDD.md | Risco | Rajada de chamadas sem rate limiting | TRANSCRICAO | [09:38] Diego |
