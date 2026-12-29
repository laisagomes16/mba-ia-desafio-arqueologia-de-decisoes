# Decisões arquiteturais da Horalis

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros em [contexto/](../../contexto/LEIA-ME.md), [ARQUITETURA.md](../ARQUITETURA.md) e [postmortems](../postmortems/2022-04-12-deploy-travado.md). O retrato do sistema de hoje está no [HLD](../HLD.md).

**Como ler.** A data é a da decisão, sustentada por um commit ou rastro citado na ADR. Onde as fontes não respondem, a ADR traz **Needs Input** com o que falta saber.

## Linha do tempo

| Nº | Decisão | Status | Data |
|---|---|---|---|
| 001 | [Monólito Laravel com telas em Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 002 | [PostgreSQL como banco de dados](ADR-002-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-02 |
| 003 | [Um schema por clínica](ADR-003-isolamento-por-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 004 | [Fila em Redis com worker dedicado](ADR-004-fila-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 |
| 005 | [Interface CanalLembrete](ADR-005-interface-de-canal-de-lembrete.md) | Accepted | 2020-03-10 |
| 006 | [SMS via Twilio para os lembretes](ADR-006-sms-via-twilio-para-lembretes.md) | Accepted | 2020-03-10 |
| 007 | [API REST versionada na URL](ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Autenticação do app com Sanctum](ADR-008-autenticacao-do-app-com-sanctum.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3 com URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 011 | [Sessões no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia de campos sensíveis](ADR-012-criptografia-de-campos-sensiveis.md) | Accepted | 2022-05-04 |
| 013 | [Schema único com tenant_id](ADR-013-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 |
| 014 | [Evento de mudança de status](ADR-014-evento-de-mudanca-de-status-do-agendamento.md) | Accepted | 2022-10-04 |
| 015 | [WhatsApp com fallback para SMS](ADR-015-whatsapp-cloud-api-com-fallback-sms.md) | Accepted | 2023-09-12 |

## Relações

A seta sai da ADR que declara a relação. A ADR-014 aparece isolada porque as fontes não sustentam relação dela com outra.

```mermaid
flowchart LR
    A001["001 Monólito Laravel + Blade"]
    A002["002 PostgreSQL"]
    A003["003 Schema por clínica"]
    A004["004 Fila Redis + worker"]
    A005["005 Interface CanalLembrete"]
    A006["006 SMS via Twilio"]
    A007["007 API REST /api/v1"]
    A008["008 Sanctum"]
    A009["009 AWS"]
    A010["010 Anexos no S3"]
    A011["011 Sessões no Redis"]
    A012["012 Criptografia de campos"]
    A013["013 Schema único + tenant_id"]
    A014["014 Evento de status"]
    A015["015 WhatsApp + fallback SMS"]

    A013 ==>|supersedes| A003
    A013 -->|amends| A008
    A015 -->|amends| A006
    A003 -.->|depends on| A002
    A005 -.->|depends on| A004
    A006 -.->|depends on| A005
    A007 -.->|depends on| A001
    A008 -.->|depends on| A007
    A010 -.->|depends on| A009
    A011 -.->|depends on| A004
    A011 -.->|depends on| A009
    A013 -.->|depends on| A012
    A015 -.->|depends on| A005
    A009 ---|relates to| A002
    A009 ---|relates to| A004

    classDef substituida fill:#eeeeee,stroke:#999999,color:#555555,stroke-dasharray: 5 5
    class A003 substituida
```

## Candidatos avaliados que não viraram ADR

Pela regra dos 3 Es, uma decisão pede ADR quando é **estrutural** (molda o sistema e custa caro mudar), **evidente** (tem efeito visível para quem trabalha no sistema) e **estável** (feita para durar). Basta falhar em um critério para ficar de fora.

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca de pacientes com Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564`, `c99efbb`; [Slack #geral](../../contexto/slack/geral.md), 2023-05-09 a 2023-06-07 | **Não estável.** Foi um teste de duas semanas combinado como teste, revertido em 2023-06-06. Nada ficou na arquitetura. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; Slack #geral, 2023-01-10 | **Não estrutural.** Muda só a formatação do código; trocar de ferramenta não afeta o sistema. |
| Ajuste de timeout, tentativas e backoff dos jobs | `83763e2`; [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2024-03-12 | **Não estrutural nem estável.** São parâmetros de operação da fila da [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md), feitos para serem recalibrados. |
| Correção dos lembretes 3 horas adiantados | `81c9949`; Slack #geral, 2022-11-08 | **Não estrutural.** É correção de bug: o cálculo do "agora" passou a usar o fuso da clínica. |
| Horários gravados no fuso local, sem fuso na coluna | `9657955` (fuso de São Paulo na configuração), `fb963ec` (colunas `inicio` e `fim`), `3b304c1` (fuso por clínica); ajustes em `a00525b` e `81c9949`; Slack #geral, 2022-11-08 | **Não estável como decisão.** O efeito é estrutural e ficou evidente no incidente de 2022. Mas é uma convenção formada aos poucos, pelo tipo de coluna padrão do Laravel e por configurações feitas em commits separados. Nenhum commit ou rastro mostra alguém escolhendo gravar sem fuso para durar, e o tratamento foi corrigido duas vezes em 2022. A [ADR-014](ADR-014-evento-de-mudanca-de-status-do-agendamento.md) também não tem rastro, mas nela um commit cria o mecanismo de propósito. O comportamento está descrito no [HLD](../HLD.md). |
| Upgrades de Laravel e PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | **Não estrutural.** Manutenção de versão da stack da [ADR-001](ADR-001-monolito-laravel-com-blade.md), sem trocar a escolha. |
| Upgrades de PostgreSQL e Redis | `ea99585`, `3962b4f`, `c83bd4a` | **Não estrutural.** Manutenção de versão; as escolhas continuam as mesmas. |
| Remoção do canal de e-mail | `5b4aca3` | **Não estrutural.** Desde `16d93d2` a fábrica de canais já não oferecia o e-mail; o commit apaga código sem uso. Está anotado na [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-sms.md). |
| Serviço de disponibilidade da agenda | `e3b2252`, `8cd4f7d` | **Não estrutural.** Refatoração interna que junta uma regra repetida, sem mudar contrato, dados ou componentes. |
| Trava ao marcar horário pela API e resposta 409 | `7be0a67` | **Não estrutural.** Correção local em um endpoint. |
| Teleconsulta e lista de espera | `e28ebbc`, `7af58ab` | **Não estrutural.** Funcionalidades de produto: um campo com link e uma tabela com tela. |
| Scheduler em contêiner próprio | `d93c79b` | **Não estrutural por si só.** É parte da saída da VPS e está na [ADR-009](ADR-009-migracao-da-vps-para-aws.md). |
| Sentry para erros | `2bc64ae` | **Não estrutural.** Ligado em um único ponto, o handler de exceções; trocar de ferramenta é local. |
| GraphQL e microsserviço de agenda | [ARQUITETURA.md](../ARQUITETURA.md), "Próximos passos" | **Não evidente nem estável.** Eram planos de 2019 e nunca chegaram ao código. O GraphQL é citado na [ADR-007](ADR-007-api-rest-versionada-na-url.md). |
