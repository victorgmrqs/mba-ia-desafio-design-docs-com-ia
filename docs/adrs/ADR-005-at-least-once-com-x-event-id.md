# ADR-005: Garantia de entrega at-least-once com X-Event-Id para deduplicação no cliente

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Diego (Plataforma), Larissa (Tech Lead), Sofia (Segurança), Marcos (PM)
- **Relacionados:** [ADR-003](ADR-003-retry-backoff-e-dlq.md), [ADR-008](ADR-008-contrato-do-payload-e-headers.md)

## Contexto

Com retry e replay (ADR-003), o mesmo evento pode ser entregue mais de uma vez, por exemplo se o cliente processou mas a resposta expirou no timeout de 10s. Era preciso definir a semântica de entrega e como o cliente distingue duplicatas [09:24–09:25].

## Decisão

1. Garantia **at-least-once**: o cliente pode receber o mesmo evento duas vezes e deve estar preparado [09:24 Diego].
2. Cada evento recebe um **UUID gerado quando entra na outbox**, enviado no header **`X-Event-Id`**; o cliente deduplica por esse valor [09:25 Diego].
3. A responsabilidade de deduplicação é do cliente, e isso será destacado na documentação do portal de desenvolvedores [09:25 Sofia, 09:26 Marcos].
4. Ordering: só por `order_id` e apenas com worker único (ADR-002); não há garantia global, e os clientes nunca pediram isso [09:13 Larissa, 09:14 Marcos].

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Exactly-once | Exige coordenação dos dois lados e é muito mais complexo; at-least-once com event_id resolve ~99% dos casos [09:25 Diego] |
| At-most-once (sem retry) | Incompatível com a política de retry/DLQ e com a expectativa de não perder eventos (ADR-003) |

## Consequências

**Positivas**
- Modelo simples e alinhado ao mercado (Stripe, GitHub, citados por Diego [09:25]).
- Nenhum evento é perdido silenciosamente enquanto houver tentativas.

**Negativas / trade-offs**
- Transfere responsabilidade ao cliente ("joga responsabilidade pro cliente" [09:25 Sofia]).
- Risco de integrações mal feitas processarem duplicatas; mitigação por documentação em destaque [09:26 Marcos].

## Referências
- Transcrição: [09:24]–[09:26], [09:13]–[09:14]
- Código: `package.json` (dependência `uuid` já presente, usada em `src/middlewares/request-logger.middleware.ts`)
