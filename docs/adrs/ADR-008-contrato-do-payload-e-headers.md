# ADR-008: Contrato de entrega: payload enxuto, headers padronizados, timeout de 10s e limite de 64KB

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Diego (Plataforma), Sofia (Segurança), Larissa (Tech Lead), Marcos (PM)
- **Relacionados:** [ADR-004](ADR-004-hmac-sha256-secret-por-endpoint.md), [ADR-005](ADR-005-at-least-once-com-x-event-id.md)

## Contexto

Os clientes consomem o webhook via HTTP e precisam de um contrato estável. Decisões secundárias foram tomadas ao longo da reunião e merecem registro conjunto.

## Decisão

1. **Payload JSON** com: `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`. **Não inclui `items`**; detalhes via `GET /orders/:id` [09:43 Diego, Bruno].
2. **Headers**: `X-Event-Id` (UUID), `X-Signature` (HMAC), `X-Timestamp` (momento do envio, permite ao cliente detectar replay), `X-Webhook-Id` (id do endpoint) e `Content-Type: application/json` [09:44–09:45 Diego, Sofia].
3. **Timeout** de **10 segundos** por chamada; estouro = falha, vai para retry [09:42 Diego].
4. **Limite de payload de 64KB**: acima disso, **erro** (não trunca) [09:23 Sofia, 09:24 Diego, Larissa].

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Incluir `items` no payload | Infla o payload; o cliente pode consultar `GET /orders/:id` [09:43 Diego] |
| Truncar payload acima do limite | Sofia defende erro: se chegou a esse tamanho, algo está errado [09:23 Sofia] |
| Limite maior (ex.: 500KB) | 64KB já é um teto generoso; nenhum evento chegará perto [09:24 Diego] |
| Omitir `X-Webhook-Id` | Cliente com vários cadastros não saberia qual caiu [09:44 Sofia] |

## Consequências

**Positivas**
- Contrato pequeno, estável e fácil de documentar no portal [09:40 Marcos].
- `X-Timestamp` permite defesa contra replay no cliente.

**Negativas / trade-offs**
- Cliente que precisa de itens faz uma chamada extra a `GET /orders/:id`.
- Timeout de 10s mantém conexões abertas por até 10s por evento, relevante com worker único.
- O `X-Timestamp` não está coberto pela assinatura, segundo o que foi decidido (assinatura sobre o corpo, [09:22 Sofia]); detecção de replay depende do cliente.

## Referências
- Transcrição: [09:23]–[09:24], [09:42]–[09:45]
- Código: `prisma/schema.prisma` (campos `orderNumber`, `totalCents`, `customerId`), `src/modules/orders/order.routes.ts` (`GET /orders/:id`)
