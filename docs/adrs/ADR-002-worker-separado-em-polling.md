# ADR-002: Worker em processo separado, com polling de 2 segundos e single-worker

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Diego (Plataforma), Larissa (Tech Lead), Bruno (Pedidos), Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-e-dlq.md)

## Contexto

Com a outbox em MySQL (ADR-001), alguém precisa ler os eventos pendentes e disparar as chamadas HTTP. O requisito de negócio é entrega abaixo de 10 segundos [09:02 Marcos]. A aplicação atual tem um único entry-point, `src/server.ts`, que sobe o Express e faz shutdown em SIGINT/SIGTERM.

## Decisão

1. O worker lê a outbox em **polling a cada 2 segundos**, buscando os eventos pendentes mais antigos em **batch pequeno**, processando e marcando o resultado [09:08–09:09 Diego].
2. O worker roda como **processo separado da API**; se rodasse no mesmo processo, um restart da API perderia o worker [09:11 Diego].
3. Novo entry-point `src/worker.ts` (arquivo a criar, ainda inexistente) e script `npm run worker`; a lógica de processamento fica no módulo (`src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`, também a criar) [09:11 Larissa, 09:28 Bruno].
4. Mesmo banco e mesma `DATABASE_URL`, mas **`PrismaClient` próprio**, pois é outro processo Node [09:29–09:30 Diego, Bruno].
5. **Single-worker**: a ordem de entrega é por `created_at` da outbox, o que dá ordering implícito **por `order_id`**. Não há garantia de ordering global, e a garantia por pedido só vale com um único worker [09:12–09:13 Diego, Larissa].

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Trigger do banco / notificação reativa | MySQL não tem listener nativo (como `LISTEN/NOTIFY` do Postgres); trigger só executa SQL e não avisa processo externo, exigiria improviso [09:09 Diego] |
| Worker dentro do mesmo processo da API | Restart da API mataria o worker [09:11 Diego] |
| Múltiplos workers desde já | Perde a garantia de ordering; escala (particionar por `order_id` ou lock pessimista) é "problema do futuro" [09:12–09:13 Diego] |

## Consequências

**Positivas**
- Simples de operar; reaproveita stack e banco.
- Falha/restart de um processo não derruba o outro.
- Polling de 2s atende "abaixo de 10s" com folga [09:09 Diego, 09:10 Marcos].

**Negativas / trade-offs**
- Latência de até 2s (pior caso) apenas pelo polling — aceita explicitamente [09:10 Larissa].
- Ponto único de falha no worker e sem escala horizontal; ordering só por `order_id` e só enquanto houver um worker (**limitação conhecida** [09:13 Larissa]).
- Mais um processo para implantar e monitorar (`npm run worker`).

## Referências
- Transcrição: [09:08]–[09:13], [09:28]–[09:30]
- Código: `src/server.ts` (modelo do entry-point e do shutdown), `src/config/database.ts` (`createPrismaClient`), `package.json` (scripts)
