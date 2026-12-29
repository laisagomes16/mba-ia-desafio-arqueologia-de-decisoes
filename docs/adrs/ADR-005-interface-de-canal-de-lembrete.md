# ADR-005: Canais de lembrete atrás da interface CanalLembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO)
- **Relações:** depends on [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md); a [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md) e a [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-sms.md) dependem desta

## Contexto e problema

O job de lembrete enviava e-mail diretamente. Ao decidir pelo SMS, o time já sabia que o WhatsApp viria um dia; Helena pediu: "deixa preparado" [F1].

## Fatores da decisão

- Acrescentar um canal sem mexer no job: "quando vier whatsapp é só mais uma" implementação [F1].

## Opções consideradas

1. **O job chamar o Twilio diretamente.** Descartada por Rafael: "o job não chama o Twilio direto" [F1].
2. **Uma interface de canal, com uma implementação por meio de envio.**

## Decisão

Criar a interface `CanalLembrete`, da qual o e-mail vira só uma implementação e o SMS, outra [F1]. O job depende da interface, e o contêiner de injeção do Laravel resolve o canal configurado.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou como mais uma implementação: "quase não mexemos no job"; "a interface de 2020 se pagou" [F2].
- Permitiu um canal que só escreve em log, para desenvolvimento (`8e6ba6a`).

### Negativas

- O contrato original, com `nome` e `enviar`, não dizia se um canal podia atender o paciente. Foi preciso acrescentar `aceita` às implementações para encadear canais (`16d93d2`).

## Evidências

- Commits: `850b301` (2020-03-10, interface e canal de e-mail), `8e6ba6a` (2020-07-08, canal de log), `16d93d2` (2023-09-12, método `aceita` e cadeia)
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10
- [F2] [Slack #geral](../../contexto/slack/geral.md), 2023-09-12
