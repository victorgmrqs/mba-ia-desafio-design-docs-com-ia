# ADR-004: Autenticação dos webhooks com HMAC-SHA256, secret por endpoint e rotação com grace period de 24h

- **Status:** Aceito
- **Data:** decisão tomada na reunião técnica de quinta-feira (09:00); registrada em 2026-11-22
- **Decisores:** Sofia (Segurança), Diego (Plataforma), Larissa (Tech Lead)
- **Relacionados:** [ADR-005](ADR-005-at-least-once-com-x-event-id.md), [ADR-008](ADR-008-contrato-do-payload-e-headers.md)

## Contexto

Os eventos carregam dados de pedidos para um endpoint fora da nossa infraestrutura. O cliente precisa validar que a requisição veio da plataforma e que o payload não foi adulterado [09:19 Sofia]. Já houve cliente que vazou secret em log da própria aplicação [09:22 Diego].

## Decisão

1. Assinar o **corpo do request** com **HMAC-SHA256**, enviando a assinatura no header `X-Signature` [09:20 Sofia].
2. **Cada endpoint de webhook tem uma secret única**, não há secret global da plataforma [09:21 Sofia]. A tabela de configuração guarda url, secret, customer_id e estado ativo [09:21 Bruno, Sofia].
3. A secret é **gerada pela plataforma e devolvida na criação** [09:31 Marcos].
4. **Rotação** pela API: o cliente pede nova secret; a anterior continua válida por **24 horas** em paralelo, depois expira [09:21 Sofia, 09:22 Sofia].
5. **TLS obrigatório**: URL deve ser `https`; `http` é recusada com erro de validação no schema Zod (requisito de validação, não decisão arquitetural) [09:23 Sofia].
6. Revisão de segurança da Sofia (HMAC e geração de secret), com pelo menos 2 dias úteis antes do deploy [09:46 Sofia].

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Secret global da plataforma | Se vaza uma, vaza tudo [09:21 Sofia] |
| Rotação com invalidação imediata da secret antiga | Cliente precisa de tempo para migrar seus sistemas; por isso grace period de 24h [09:21 Sofia] |
| Aceitar `http` | Rejeitado por segurança; validação no schema [09:23 Sofia] |
| Sem assinatura (confiar só em TLS) | Não permite ao cliente verificar origem/integridade do payload [09:19–09:20 Sofia] |

## Consequências

**Positivas**
- Cliente verifica origem e integridade com bibliotecas padrão de mercado [09:20 Sofia].
- Vazamento de uma secret afeta um único endpoint.
- Rotação sem janela de indisponibilidade.

**Negativas / trade-offs**
- Durante o grace period existem duas secrets válidas para o mesmo endpoint (superfície maior por até 24h); o armazenamento e a verificação ficam mais complexos.
- A secret precisa ser armazenada de forma recuperável (é necessária para assinar), logo é um dado sensível no banco e deve ser redigido nos logs (o logger Pino já tem lista de `redact` em `src/shared/logger/index.ts`, que precisará incluir os novos campos).
- Responsabilidade de guarda da secret passa ao cliente.

## Referências
- Transcrição: [09:19]–[09:23], [09:31], [09:46]
- Código: `src/shared/logger/index.ts` (`redactPaths`), `src/modules/orders/order.schemas.ts` (padrão de schemas Zod)
