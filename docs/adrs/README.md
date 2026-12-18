# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) da feature **Sistema de Webhooks de Notificação de Pedidos**, no formato MADR simplificado (Status, Contexto, Decisão, Alternativas Consideradas, Consequências, Referências), nomeados `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão | Status |
|---|---|---|
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, transacional, com snapshot do payload | Aceito |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Worker em processo separado, polling de 2s, single-worker | Aceito |
| [ADR-003](ADR-003-retry-backoff-e-dlq.md) | Retry com backoff exponencial, DLQ em tabela separada e replay por ADMIN | Aceito |
| [ADR-004](ADR-004-hmac-sha256-secret-por-endpoint.md) | HMAC-SHA256, secret por endpoint, rotação com grace de 24h | Aceito |
| [ADR-005](ADR-005-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto | Aceito |
| [ADR-007](ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md) | `publishWebhookEvent(tx, …)` dentro de `changeStatus` | Aceito |
| [ADR-008](ADR-008-contrato-do-payload-e-headers.md) | Payload enxuto, headers, timeout de 10s e limite de 64KB | Aceito |
