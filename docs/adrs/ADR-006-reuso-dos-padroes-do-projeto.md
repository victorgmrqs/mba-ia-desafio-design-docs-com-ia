# ADR-006: Reuso máximo dos padrões existentes (módulo em `src/modules`, `AppError`, Pino, schemas Zod, `requireRole`)

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-007](ADR-007-publicacao-do-evento-na-transacao-de-pedidos.md)

## Contexto

O código segue um padrão claro: cada domínio é um módulo em `src/modules/<dominio>/` com `controller`, `service`, `repository`, `routes` e `schemas` (ex.: `src/modules/orders/*`). Os módulos são montados em `buildControllers` (`src/app.ts`) e em `buildApiRouter` (`src/routes/index.ts`), sob `/api/v1`. Erros de domínio estendem `AppError` (`src/shared/errors/app-error.ts`) e são tratados por `src/middlewares/error.middleware.ts`, que já cobre `AppError`, `ZodError` e erros do Prisma. O log é Pino (`src/shared/logger/index.ts`).

## Decisão

Webhooks seguirá o que já existe, sem introduzir bibliotecas ou convenções novas [09:30 Larissa]:

1. **Módulo `src/modules/webhooks`** com controller, service, repository, routes e schemas [09:27 Bruno]; o processamento do worker em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` (arquivos a criar, ainda inexistentes) no mesmo módulo [09:28 Bruno].
2. **Erros**: classes que estendem `AppError` (como `InsufficientStockError`/`InvalidStatusTransitionError` em `src/shared/errors/http-errors.ts`), com códigos prefixados **`WEBHOOK_`** (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`, …) [09:28–09:29 Bruno, Larissa].
3. **Logger Pino** existente, sem nada novo; o **error middleware** centralizado captura os novos erros sem alteração [09:29 Bruno].
4. **Validação** com schemas Zod via `validate` (`src/middlewares/validate.middleware.ts`) [09:30 Larissa].
5. **Autorização**: CRUD de configuração aceita qualquer role autenticada (`authenticate`); replay de DLQ usa `requireRole('ADMIN')` já existente [09:36–09:37 Larissa, Sofia].
6. **Ids UUID** (padrão de `prisma/schema.prisma`) [09:51 Larissa].

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Serviço/pacote independente com stack própria (outro logger, outro formato de erro) | Fragmenta convenções; a decisão da reunião foi "reuso máximo do que já existe" [09:30 Larissa] |
| Colocar a lógica de webhook dentro do módulo `orders` | Mistura responsabilidades; o padrão do projeto é um módulo por domínio [09:27 Bruno] |

## Consequências

**Positivas**
- Curva de aprendizado e revisão mínimas; consistência de respostas de erro (`{ error: { code, message, details } }`).
- Nenhuma mudança necessária no `errorMiddleware`.

**Negativas / trade-offs**
- O worker, por ser outro processo, não passa por `buildApp`: precisará montar suas dependências manualmente, repetindo parte da composição de `src/app.ts`.
- `requireRole` hoje só distingue `ADMIN` e `OPERATOR` (`AuthUser['role']`); autorização por cliente fica fora (endurecer o CRUD ficou para depois [09:37 Sofia]).

## Referências
- Transcrição: [09:27]–[09:30], [09:36]–[09:37], [09:51]
- Código: `src/app.ts`, `src/routes/index.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/logger/index.ts`
