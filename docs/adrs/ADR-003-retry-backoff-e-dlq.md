# ADR-003: Retry com backoff exponencial, DLQ em tabela separada e replay manual por ADMIN

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Diego (Plataforma), Larissa (Tech Lead), Marcos (PM), Sofia (Segurança)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-005](ADR-005-at-least-once-com-x-event-id.md)

## Contexto

Clientes podem ficar indisponíveis (inclusive por manutenção planejada de duas horas [09:16 Diego]). É preciso uma política que não perca eventos prematuramente, mas que também não deixe evento "pendurado para sempre" se o cliente sumiu [09:15 Diego].

## Decisão

1. **Backoff exponencial com 5 intervalos: 1 min, 5 min, 30 min, 2 h, 12 h** — janela de quase 15 horas entre a primeira falha e a última tentativa [09:17 Diego, Larissa].
2. Esgotadas as tentativas, a falha é considerada permanente e o evento vai para a **DLQ**, em **tabela separada `webhook_dead_letter`**, com payload, motivo da falha e timestamp [09:18 Diego].
3. **Replay manual** via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente [09:18 Diego].
4. O replay exige **role `ADMIN`** (reuso de `requireRole`) e **registra em log quem executou**, para auditoria [09:36 Sofia, Larissa].
5. Timeout do HTTP do worker: **10 segundos**; estouro conta como falha e agenda retry [09:42 Diego].

> Observação de interpretação: a reunião fala em "5 tentativas" [09:17, 09:48 Larissa], mas a soma dos 5 intervalos (≈14h36) só se obtém com a tentativa inicial mais 5 retentativas. Este ponto está registrado como questão em aberto no [RFC](../RFC.md#5-questões-em-aberto).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Retry indefinido com backoff | Evento fica pendurado para sempre se o cliente sumiu [09:15 Diego] |
| Apenas 3 tentativas | Insuficiente: três retentativas em ~30 min mataria o evento numa indisponibilidade de manhã/duas horas [09:16 Diego] |
| Marcar como `failed` na própria outbox (sem DLQ) | Polui a leitura da outbox principal; a tabela separada serve de evidência para debug e reprocessamento [09:17–09:18 Larissa, Diego] |
| Replay automático / aberto a qualquer role | Replay manual por ADMIN: mexer em fila de entrega não é coisa de operador [09:36 Sofia] |

## Consequências

**Positivas**
- Cobre indisponibilidades longas sem retry infinito.
- Outbox permanece enxuta; DLQ preserva evidência.
- Replay auditável.

**Negativas / trade-offs**
- Cliente fora por mais de ~15h perde a entrega automática e depende de ação manual de um ADMIN [09:17 Marcos aceita o risco].
- Mais uma tabela e mais um endpoint a manter.
- Eventos reenviados no replay ou em retry podem chegar duplicados (ver ADR-005).
- Rate limiting de saída não faz parte do retry (ponto em aberto [09:38–09:39]).

## Referências
- Transcrição: [09:14]–[09:19], [09:35]–[09:36], [09:42]
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`, `AuthUser.role`), `src/modules/users/user.routes.ts` (uso atual de `requireRole('ADMIN')`)
