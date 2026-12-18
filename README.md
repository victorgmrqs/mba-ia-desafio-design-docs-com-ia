# Da Reunião ao Documento: Design Docs do Sistema de Webhooks

Pacote de design docs do **Sistema de Webhooks de Notificação de Pedidos** para o OMS (Order Management System), produzido a partir da transcrição de uma reunião técnica e do código existente. Enunciado original do desafio: repositório base [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## 1. Sobre o desafio

A tarefa era transformar `TRANSCRICAO.md` (55 min de reunião entre tech lead, PM, dois engenheiros e segurança) em documentação técnica acionável, sem inventar nada: cada requisito, decisão ou restrição precisa ter origem identificável na transcrição ou no código. O produto final são seis entregas: PRD, RFC, FDD, de 5 a 8 ADRs, um Tracker de rastreabilidade e este README. A entrega é **puramente documental**: `src/`, `prisma/` e `tests/` não foram alterados.

O ponto mais delicado foi **separar o que entra do que não entra**: a reunião descartou (e-mail, dashboard, Redis, exactly-once, secret global) e adiou (rate limiting, arquivamento, múltiplos workers) várias ideias, e distinguir isso de requisito real foi o filtro central do trabalho.

## 2. Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Assistente de IA com acesso ao repositório** | Apoio na leitura do código e da transcrição, na extração e classificação das falas e na revisão cruzada dos documentos |
| **Anotações do curso (pasta `01-introducao` … `06-engineering-guidelines`)** | Referência de formato: seções de PRD/FDD, MADR e prompts de entrevista apresentados pelo professor |
| **Scripts Python auxiliares** | Montagem do Tracker em formato fixo e validação automática (timestamps, falantes e caminhos de arquivo) |

## 3. Workflow adotado

Segui a ordem sugerida no enunciado, com uma etapa a mais de verificação:

1. **Contextualização:** clone do repositório base, leitura integral da transcrição e dos arquivos que a reunião cita (`order.service.ts`, `order.status.ts`, `schema.prisma`, erros, middlewares, `server.ts`, `app.ts`).
2. **Extração dirigida:** prompt separando, linha a linha da transcrição, *decisão fechada*, *requisito*, *restrição*, *descartado*, *adiado* e *detalhe secundário*, com o timestamp de cada item.
3. **ADRs primeiro** (8): seis decisões principais + publicação na transação de `changeStatus` + contrato de payload/headers.
4. **RFC** (resumo, alternativas descartadas, questões em aberto) referenciando os ADRs.
5. **FDD**: modelo de dados, fluxos, contratos, erros `WEBHOOK_*`, resiliência, observabilidade e a seção *Integração com o sistema existente*.
6. **PRD** por último, consolidando o que os documentos técnicos já fixaram.
7. **Tracker** montado a partir dos documentos prontos e **validado por script**.
8. **Revisão final** contra a checklist de critérios de aceite do enunciado.

Convenção que adotei para não registrar nada sem origem: tudo o que **não foi dito literalmente** na reunião, mas foi necessário para tornar a decisão executável (ex.: colunas `nextAttemptAt`/`lockedAt`, `202` no replay, caminho de rotação de secret), recebe a marca **[Proposta]** nos documentos e no Tracker.

## 4. Prompts customizados

**Prompt 1: extração dirigida da transcrição (adaptado do prompt de entrevista do curso)**

```text
Você é um analista de requisitos. Leia TRANSCRICAO.md linha a linha.
Para CADA item técnico ou de produto, classifique em exatamente uma categoria:
DECISAO_FECHADA | REQUISITO_FUNCIONAL | REQUISITO_NAO_FUNCIONAL | RESTRICAO |
DESCARTADO | ADIADO | DETALHE_SECUNDARIO.
Regras:
- Cite sempre [hh:mm] Falante. Sem timestamp, não registre o item.
- Se alguém propôs e outro refutou, é DESCARTADO: registre o motivo e quem refutou.
- Se foi mandado para "fase futura" ou "observar depois", é ADIADO, nunca requisito.
- Quando houver contradição entre falas (ex.: customer_id vir do JWT vs. do body),
  fique com a correção posterior e sinalize a contradição.
- Não invente valores. Se um número ou nome não aparece, marque como "NÃO DEFINIDO".
Saída: tabela markdown (Categoria | Item | Timestamp+Falante | Observação).
```

**Prompt 2: geração de ADR ancorada em código (adaptado do agente gerador de ADRs do curso)**

```text
Gere o ADR-00X no formato MADR com as seções: Status, Contexto, Decisão,
Alternativas Consideradas (tabela com o motivo do descarte), Consequências
(positivas e negativas, trade-off explícito) e Referências.
Entradas obrigatórias: (a) os trechos da transcrição classificados como
DECISAO_FECHADA/DESCARTADO desta decisão, (b) os arquivos reais do código
que ela toca (leia-os antes; cite caminho e símbolo exatos).
Regras: toda afirmação leva [hh:mm] Falante ou caminho de arquivo; o que não
tiver origem vai em "Questões em aberto", não na Decisão; não cite arquivo
que você não abriu.
```

**Prompt 3: auditoria de rastreabilidade (antes do push)**

```text
Audite docs/*.md e docs/adrs/*.md contra TRANSCRICAO.md e src/.
1) Liste afirmações sem origem identificável. 2) Liste qualquer coisa que a
reunião descartou ou adiou mas aparece como requisito. 3) Liste caminhos de
arquivo citados que não existem (distinguindo "a criar" de erro).
4) Verifique se cada linha de TRACKER.md aponta para um [hh:mm] Falante que
existe de fato na transcrição.
```

## 5. Iterações e ajustes

Foram **3 ciclos principais**: (1) primeira versão → revisão crítica → correção; (2) verificação automática de rastreabilidade; (3) revisão item a item contra os critérios de aceite do enunciado. Os ajustes concretos:

1. **Contradição na própria reunião.** Em `[09:31]` o PM diz que o `customer_id` é "implícito do JWT", mas em `[09:32]` Larissa corrige: o JWT é de um usuário operador, e o `customer_id` vai no body/path. Uma leitura ingênua tomaria `[09:31]` como requisito; usei para a versão corrigida (RF-02 no PRD, contrato do FDD).
2. **Validação de 64KB podia reverter o status do pedido.** Na revisão do desenho percebi que checar o tamanho do payload ao inserir na outbox, dentro da transação de `changeStatus`, faria um erro ali desfazer a mudança de status. Movi a checagem para o worker (vai direto à DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`) e registrei o motivo no FDD §7.3.
3. **Lacunas que a reunião não fechou** e que seriam fáceis de "preencher" em silêncio, sem origem: (a) "5 tentativas" vs. 5 intervalos (1 inicial + 5 retentativas = ≈14h36); (b) como o cliente valida duas secrets no grace period de 24h; (c) ordenação quando um evento fica em retry; (d) se `OrderService.create` (histórico `null → PENDING`) gera evento. Em vez de decidir, virei **questões em aberto** no RFC (itens 6–9) e marquei as propostas como **[Proposta]**.
4. **Observabilidade sem origem.** A reunião só menciona o Pino; métricas e tracing não foram discutidos. Em vez de inventar um stack (Prometheus/OpenTelemetry), o FDD propõe somente o que não exige dependência nova e deixa a adoção como questão em aberto.
5. **Ferramental.** A montagem do Tracker (mais de 200 linhas) estourou o limite de tamanho de um comando; dividi o gerador em partes. Depois um script confirmou que **todo `[hh:mm] Falante` do Tracker existe na transcrição** e que **todo caminho `CODIGO` existe no repositório**.
6. **Revisão contra os critérios de aceite (3º ciclo).** A conferência item a item apontou: (a) no FDD, só o `POST /webhooks` mostrava request e response; acrescentei a requisição HTTP e a resposta de todos os endpoints (incluindo o JSON do `PATCH`); (b) o RF-07 e a métrica O2 do PRD diziam "toda mudança de status gera evento", o que contradizia o filtro na inserção [09:34]; reescrevi como "toda mudança com webhook interessado"; (c) `WEBHOOK_SECRET_REQUIRED` descrevia um cenário de API impossível (a secret é sempre gerada pela plataforma) e virou invariante interna do worker; (d) arquivos futuros citados no ADR-006 passaram a ser marcados como "a criar"; (e) o Tracker ganhou as linhas dos critérios de aceitação, do objetivo O6 e da estratégia de testes do PRD.

## 6. Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md): por que e o quê (negócio, escopo, métricas).
2. [`docs/RFC.md`](docs/RFC.md): proposta técnica, alternativas e questões em aberto.
3. [`docs/adrs/`](docs/adrs/README.md): ADR-001 a ADR-008 (cada decisão isolada).
4. [`docs/FDD.md`](docs/FDD.md): como construir (fluxos, contratos, erros, integração com o código).
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada item.

```
.
├── README.md                 (este arquivo)
├── TRANSCRICAO.md            (não alterado)
├── docs/
│   ├── PRD.md  RFC.md  FDD.md  TRACKER.md
│   └── adrs/  README.md  ADR-001 … ADR-008
├── src/  prisma/  tests/     (não alterados)
```
