# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Produto** | Order Management System (OMS) |
| **Feature** | Webhooks de notificação de mudança de status de pedido |
| **Autor** | Victor |
| **Status** | Rascunho para validação com Produto |
| **Data** | 2026-11-22 |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [TRACKER](TRACKER.md) |

## 1. Resumo e contexto da feature

O OMS permite criar pedidos e acompanhar seu ciclo de vida (`PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`, com `CANCELLED`). Clientes B2B hoje precisam consultar `GET /orders` repetidamente para saber se um pedido mudou. Esta feature permite que o cliente **cadastre uma URL** e passe a **receber, por HTTPS, uma notificação sempre que o status de um pedido seu mudar**, em menos de 10 segundos, de forma segura e confiável.

## 2. Problema e motivação

- Três clientes B2B formalizaram o pedido na semana anterior à reunião: **Atlas Comercial, MaxDistribuição e Nova Cargo** [09:00 Marcos].
- Sem notificações, eles fazem polling em `GET /orders`, o que "deixa a integração lenta e cara pra eles" [09:00 Marcos].
- **Risco comercial:** a Atlas sinalizou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre; meta de entrega: fim de novembro [09:00, 09:45 Marcos].
- Hoje a aplicação não tem nenhum mecanismo de notificação externa, evento, fila ou webhook (verificado no código: `src/` só contém módulos auth, users, customers, products e orders).

## 3. Público-alvo e cenários de uso

| Persona | Necessidade |
|---|---|
| **Cliente B2B integrador** (Atlas, MaxDistribuição, Nova Cargo) | Receber status dos próprios pedidos sem polling; validar autenticidade; consultar o histórico de entregas |
| **Usuário do OMS que representa o cliente** (autenticado via JWT do sistema) | Cadastrar/editar/remover webhooks e rotacionar secret pela API [09:32 Marcos] |
| **Administrador (role ADMIN)** | Reprocessar eventos que esgotaram as tentativas |
| **Time de Produto/Suporte** | Documentar a integração no portal de desenvolvedores [09:26, 09:40 Marcos] |

**Cenários**
1. A Atlas cadastra `https://…/hooks/oms` para `SHIPPED` e `DELIVERED`; recebe a secret uma única vez; quando um pedido é despachado, recebe o POST assinado em segundos.
2. O sistema da MaxDistribuição fica 2 horas em manutenção; os eventos são reenviados automaticamente depois, sem intervenção.
3. O cliente vê que uma entrega falhou consultando `GET /webhooks/:id/deliveries`.
4. A secret de um cliente vazou em log; ele rotaciona e tem 24h para migrar os sistemas.
5. Um evento esgotou as tentativas; um ADMIN faz o replay depois que o cliente corrigiu o problema.

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta |
|---|---|---|---|
| O1 | Notificação "em tempo real" | Tempo entre a mudança de status e a chamada ao endpoint do cliente (endpoint saudável) | **< 10 s** (pior caso de polling: 2 s) [09:02, 09:10] |
| O2 | Não perder mudanças de status | Mudanças de status commitadas, com webhook ativo interessado, sem evento correspondente na outbox | **0** [09:40–09:41] |
| O3 | Resistir a indisponibilidade do cliente | Janela de retentativas automáticas | **≈ 14h36 (5 intervalos: 1m/5m/30m/2h/12h)** [09:17] |
| O4 | Atender os clientes solicitantes | Clientes B2B com webhook ativo | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo) [09:00] |
| O5 | Cumprir o prazo | Entrega para a Atlas | **Fim de novembro; 3 sprints** [09:45–09:47] |
| O6 | Reduzir polling dos clientes | Chamadas `GET /orders` de polling dos clientes onboarded | Redução observável após adoção (linha de base ainda não medida; **a definir com Marcos**) |

## 5. Escopo

### Incluso
- Cadastro, edição, remoção e listagem de webhooks por customer, com **filtro por status** [09:31–09:33].
- Entrega **outbound** assinada (HMAC-SHA256) com secret por endpoint e **rotação** com grace period de 24h [09:20–09:22].
- Retry com backoff exponencial, **DLQ** e **replay** manual por ADMIN [09:17–09:19].
- **Histórico de entregas** por webhook [09:34].
- Garantia **at-least-once** com `X-Event-Id` [09:24–09:26].

### Fora de escopo (descartado ou adiado na reunião)
- **E-mail** de aviso ao cliente em caso de falhas repetidas — adiado para próxima fase [09:37 Larissa].
- **Rate limiting de saída** — "observar e decidir depois" [09:39 Larissa].
- **Dashboard visual** para o cliente — projeto separado do frontend [09:40 Larissa].
- **Webhooks inbound** (cliente enviando para a plataforma) [09:02 Marcos].
- **Arquivamento** de eventos entregues da outbox (~30 dias) [09:08 Diego].
- **Garantia de ordering global** e **múltiplos workers** [09:13 Larissa].
- **Exactly-once** e envio de `items` no payload [09:25, 09:43 Diego].

## 6. Requisitos funcionais

| ID | Requisito | Origem |
|---|---|---|
| RF-01 | O cliente cadastra um webhook (`POST`) com `url` e lista de status que deseja receber; a **secret é gerada pela plataforma e devolvida na criação** | [09:31] Marcos |
| RF-02 | O `customerId` é informado no body/path (não vem do JWT) | [09:32] Larissa |
| RF-03 | É possível **editar** (`PATCH`) um webhook | [09:33] Bruno |
| RF-04 | É possível **remover** (`DELETE`) um webhook | [09:33] Bruno |
| RF-05 | É possível **listar** (`GET`) os webhooks de um customer | [09:33] Bruno |
| RF-06 | Cada webhook escolhe quais **status** quer ouvir; o filtro é aplicado **na inserção** da outbox | [09:33] Marcos |
| RF-07 | Toda mudança de status para a qual exista ao menos um webhook ativo interessado (RF-06) gera um evento registrado **na mesma transação** da mudança; se o registro falhar, a mudança é revertida | [09:40] Bruno |
| RF-08 | O evento é entregue por **POST HTTPS** com payload JSON (`event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`), sem `items` | [09:43] Diego |
| RF-09 | A requisição leva os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` | [09:44] Diego |
| RF-10 | O corpo é **assinado com HMAC-SHA256** usando a secret **única do endpoint** | [09:22] Sofia |
| RF-11 | A secret pode ser **rotacionada** pela API; a anterior segue válida por **24h** | [09:21] Sofia |
| RF-12 | Falhas disparam **retry** com backoff **1m/5m/30m/2h/12h**; esgotado, o evento vai para a **DLQ** | [09:17] Larissa |
| RF-13 | Um **ADMIN** pode reprocessar um item da DLQ (`POST /admin/webhooks/dead-letter/:id/replay`); o replay é **logado** com quem executou | [09:36] Sofia |
| RF-14 | O cliente consulta o **histórico de entregas** (`GET /webhooks/:id/deliveries`, últimos 100: sucesso/falha, payload, resposta, tempo) | [09:34] Marcos |
| RF-15 | Entrega **at-least-once**; o cliente deduplica por `X-Event-Id` | [09:26] Larissa |
| RF-16 | URLs `http://` são recusadas; só `https` | [09:23] Sofia |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
|---|---|---|
| RNF-01 | **Latência:** notificação em < 10 s; polling do worker de 2 s | [09:02] Marcos / [09:09] Diego |
| RNF-02 | **Desempenho/isolamento:** a entrega não pode bloquear a transação de mudança de status; cliente lento ou offline não afeta outros pedidos | [09:04] Bruno |
| RNF-03 | **Segurança:** secret por endpoint (não global), HMAC-SHA256, TLS obrigatório | [09:21] Sofia |
| RNF-04 | **Tamanho:** payload máx. **64KB**; acima disso, erro (sem truncar) | [09:24] Larissa |
| RNF-05 | **Timeout** de 10 s por chamada ao cliente | [09:42] Diego |
| RNF-06 | **Operação:** worker em **processo separado** da API | [09:11] Diego |
| RNF-07 | **Consistência/ordenação:** ordering apenas por `order_id`, com worker único (limitação conhecida) | [09:13] Larissa |
| RNF-08 | **Padrões do projeto:** módulo `src/modules/webhooks`, `AppError`, Pino, error middleware, Zod, erros `WEBHOOK_*`, ids UUID | [09:30] Larissa / [09:51] Larissa (UUID) |
| RNF-09 | **Auditoria:** replay de DLQ registra quem executou | [09:36] Sofia |
| RNF-10 | **Revisão de segurança** (≥ 2 dias úteis) antes do deploy | [09:46] Sofia |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
|---|---|---|
| Outbox no MySQL | Latência de polling e inserção extra na transação, em troca de atomicidade e zero infra nova | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker separado, polling de 2 s | Até 2 s de latência; worker único limita escala e ordering global | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| 5 intervalos de retry + DLQ + replay manual | Cliente fora > ~15h exige intervenção do ADMIN | [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| HMAC-SHA256 com secret por endpoint e rotação 24h | Complexidade de duas secrets em paralelo | [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md) |
| At-least-once com `X-Event-Id` | Cliente precisa deduplicar | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Worker precisa compor suas dependências fora de `buildApp` | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Evento publicado dentro da transação de pedidos | `OrderService` depende do módulo de webhooks | [ADR-007](adrs/ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md) |
| Payload enxuto, 64KB, 10 s | Cliente consulta `GET /orders/:id` para detalhes | [ADR-008](adrs/ADR-008-contrato-do-payload-e-headers.md) |

## 9. Dependências

- **Técnicas:** MySQL e Prisma existentes; `OrderService.changeStatus`; autenticação JWT e `requireRole`; novo processo worker (`npm run worker`).
- **Pessoas/processos:** **revisão de segurança da Sofia** (≥ 2 dias úteis) e sessão de revisão do design com Larissa, Bruno e Diego antes de codar [09:50]; Marcos para comunicação com clientes e documentação no portal [09:40, 09:49].
- **Clientes:** endpoints HTTPS próprios, capazes de validar HMAC e deduplicar por `X-Event-Id`.

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Atraso no prazo (3 sprints; Atlas quer fim de novembro) | Média | Alto | Escopo enxuto com cortes explícitos (seção 5); revisão de segurança agendada cedo |
| Vazamento de secret de um cliente | Baixa | Alto | Secret por endpoint, rotação com grace period, redação em logs |
| Cliente processar eventos duplicados | Média | Médio | Documentação destacada sobre at-least-once e `X-Event-Id` |
| Transação de mudança de status mais lenta | Média | Médio | Inserir na outbox só quando há webhook interessado; payload enxuto; índices |
| Perda de ordem entre eventos do mesmo pedido (retry/escala) | Média | Baixo | Limitação documentada; cliente usa `timestamp` |
| Rajada de chamadas a um cliente (sem rate limiting) | Média | Médio | Observar e decidir depois [09:39] |

## 11. Critérios de aceitação

1. Um cliente cadastra um webhook `https` com filtro de status e recebe a secret na criação (`201`).
2. Ao mudar o status de um pedido do cliente para um status assinado, o endpoint recebe o POST em < 10 s, com os 5 headers e a assinatura HMAC-SHA256 válida.
3. Se o registro do evento falhar, a mudança de status não é persistida.
4. Cliente indisponível: retentativas em 1m/5m/30m/2h/12h; depois, evento na DLQ.
5. ADMIN reprocessa um item da DLQ; OPERATOR recebe `403`; o replay fica logado.
6. URL `http://` é rejeitada com `WEBHOOK_INVALID_URL`.
7. Rotação de secret mantém a antiga válida por 24h.
8. O histórico de entregas lista as últimas 100 entregas com sucesso/falha, payload, resposta e tempo.
9. O pacote de documentos está consistente e rastreável (ver [TRACKER](TRACKER.md)).

## 12. Estratégia de testes e validação

- **Unitários:** assinatura HMAC (vetores conhecidos); cálculo de backoff; filtro de eventos; validação Zod (https, `events`).
- **Integração (Vitest + Supertest, como `tests/orders.test.ts`):** `changeStatus` insere na outbox e **reverte** se a inserção falhar; filtro por status; CRUD e permissões (ADMIN × OPERATOR); rotação com grace period.
- **Worker:** servidor HTTP de teste simulando 2xx, 5xx e timeout; verificar retry, DLQ, replay e dedupe por `X-Event-Id`.
- **Resiliência:** matar o worker no meio do lote e verificar a retomada.
- **Segurança:** revisão de código da Sofia; verificar ausência de secret em logs.
- **Aceite com clientes:** piloto com a Atlas em ambiente de homologação antes do go-live (**[Proposta]**).
