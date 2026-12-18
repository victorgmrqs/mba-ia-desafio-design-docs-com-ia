# ADR-007: Publicação do evento via `publishWebhookEvent(tx, …)` dentro de `OrderService.changeStatus`

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Bruno (Pedidos), Diego (Plataforma), Larissa (Tech Lead)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

A única alteração crítica no código existente é em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Hoje a transação (`this.prisma.$transaction(async (tx) => …)`) valida a transição (`canTransition`), debita/repõe estoque, atualiza `orders`, cria `order_status_history` e relê o pedido com relações. O evento precisa entrar nessa mesma transação [09:40 Bruno]. `OrderService` recebe apenas `OrderRepository` e `PrismaClient` no construtor (`src/app.ts`).

## Decisão

1. Criar a função **`publishWebhookEvent(tx, order, fromStatus, toStatus)`**, que recebe o **client transacional (`tx`)** e insere na outbox; `OrderService.changeStatus` a chama dentro da transação atual [09:41 Bruno].
2. É uma **função pura que recebe o `tx`**; não se injeta o repository inteiro do webhook no `OrderService` [09:41 Diego].
3. Falha ao inserir na outbox ⇒ rollback de toda a mudança de status [09:40 Bruno].
4. A função consulta os webhooks ativos do `customerId` do pedido cujo filtro inclui `toStatus` e **só insere se houver interessados** [09:33–09:34 Marcos, Bruno, Diego].
5. O payload é montado como snapshot na inserção (ver ADR-001 e ADR-008).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Injetar `WebhookRepository` no construtor de `OrderService` | Acoplamento maior sem necessidade; uma função recebendo `tx` basta [09:41 Diego] |
| Emitir o evento após o commit (fora da transação) | Perde a garantia: o status pode mudar e o evento não sair [09:41 Diego] |
| Filtrar por status só no envio | Gastaria linhas da outbox com eventos sem interessados [09:34 Bruno] |

## Consequências

**Positivas**
- Mudança mínima e localizada em `order.service.ts`; acoplamento por função utilitária, sem novo construtor.
- Garantia de consistência entre status e evento.

**Negativas / trade-offs**
- `OrderService` passa a depender do módulo de webhooks (import da função).
- Consultas adicionais (webhooks ativos do customer) ampliam a duração da transação, que já é pesada [09:04 Bruno].
- Os testes de integração de `tests/orders.test.ts` e a limpeza em `tests/setup.ts` precisarão considerar as novas tabelas quando a feature for implementada.
- Criação do pedido (`OrderService.create`) já grava histórico `null → PENDING`; se isso deve gerar evento não foi discutido (questão em aberto no RFC).

## Referências
- Transcrição: [09:33]–[09:34], [09:40]–[09:41]
- Código: `src/modules/orders/order.service.ts` (`changeStatus`, `create`), `src/modules/orders/order.status.ts` (`canTransition`), `src/app.ts` (`buildControllers`), `tests/setup.ts`
