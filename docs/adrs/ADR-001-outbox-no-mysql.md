# ADR-001: Padrão Outbox no MySQL com escrita transacional e snapshot do payload

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-007](ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md)

## Contexto

O OMS não possui nenhum mecanismo de notificação externa. Três clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) pedem ser avisados quando o status de um pedido muda, hoje fazem polling em `GET /orders` [09:00 Marcos]. "Tempo real" para eles é qualquer coisa abaixo de 10 segundos [09:02 Marcos].

A mudança de status ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `prisma.$transaction` que já faz: leitura do pedido, débito/reposição de estoque, `update` em `orders` e `create` em `order_status_history`. Chamar HTTP externo nesse ponto travaria a transação por causa de clientes lentos, e um cliente fora do ar não pode causar rollback da mudança de status [09:04 Bruno]. O time é pequeno, e subir infraestrutura nova (broker) foi considerado excessivo [09:07 Diego].

## Decisão

Adotar o **padrão Outbox no MySQL já existente**:

1. Na mesma transação que atualiza `orders` e insere em `order_status_history`, inserir uma linha na tabela `webhook_outbox` (uma por webhook ativo interessado no novo status) [09:06 Diego, 09:40 Bruno].
2. Se a inserção na outbox falhar, a transação inteira sofre rollback; não pode existir status alterado sem evento [09:40 Bruno, 09:41 Diego].
3. A tabela terá índices em `status` (pendente, processando, falhou, entregue) e `created_at` [09:08 Diego].
4. O `id` da linha é UUID, seguindo o padrão do projeto [09:51 Larissa].
5. O payload é gravado **já renderizado (snapshot)** no momento da inserção, para refletir o estado do pedido quando o status mudou [09:52 Larissa, Diego, Bruno].
6. O filtro de eventos por webhook é aplicado **na inserção**: se nenhum webhook do customer quer o status, nada é inserido [09:34 Bruno, Diego].

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Disparo HTTP síncrono dentro do `OrderService` | Cliente lento trava a transação; cliente offline forçaria rollback do status [09:04 Bruno, 09:06 Diego] |
| Redis Streams (ou fila/broker similar) | Exige nova infraestrutura; para um time pequeno é overengineering [09:07 Larissa, Diego] |
| Gravar só `order_id` e renderizar o payload no envio | O evento deixaria de refletir o estado no momento da mudança; "casos esquisitos" [09:52 Larissa] |
| ID auto incremental na outbox | Foge do padrão do projeto, onde todo id é UUID (`@default(uuid()) @db.Char(36)` em `prisma/schema.prisma`) [09:51 Larissa] |

## Consequências

**Positivas**
- Atomicidade: se a transação principal comitou, o evento existe; se deu rollback, o evento some junto [09:06 Diego].
- Nenhuma infraestrutura nova; reutiliza MySQL e Prisma (`src/config/database.ts`).
- Falha do cliente não afeta a mudança de status.

**Negativas / trade-offs**
- Latência mínima introduzida pelo polling (ver ADR-002).
- A tabela cresce; arquivamento de linhas entregues (~30 dias) foi deixado **fora do escopo** [09:08 Diego].
- A inserção da outbox soma trabalho a uma transação já considerada pesada [09:04 Bruno]; é um custo aceito em troca da garantia.
- O snapshot duplica dados do pedido na outbox (aceito para garantir fidelidade do evento).

## Referências
- Transcrição: [09:03]–[09:08], [09:40]–[09:41], [09:51]–[09:52]
- Código: `src/modules/orders/order.service.ts` (`changeStatus`), `prisma/schema.prisma`, `src/config/database.ts`
