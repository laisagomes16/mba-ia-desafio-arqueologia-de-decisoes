# ADR-006: SMS via Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira
- **Relações:**
  - amended by [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-sms.md)
  - depends on [ADR-005](ADR-005-interface-de-canal-de-lembrete.md)

## Contexto e problema

O lembrete saía só por e-mail. Seis clínicas disseram a Helena que o paciente não lê e-mail, e a Odonto Vila Mariana mediu 22% de faltas em fevereiro de 2020 [F1].

## Fatores da decisão

- O problema era o canal, não o horário: "o paciente não abre o e-mail" [F1].
- Rapidez para entregar: "sms dá pra fazer rápido" [F1].
- Usar provedor externo; o Twilio tinha "API simples" e "número brasileiro" [F1].

## Opções consideradas

1. **Continuar só no e-mail**, melhorando texto e horário (24h e 2h antes). Descartada: não resolve as faltas [F1].
2. **WhatsApp oficial.** Pedido por muitas clínicas, mas "bem burocrático" naquele momento; ficou para depois [F1].
3. **SMS por provedor externo, com Twilio.**

> **Needs Input:** as fontes não citam outro provedor de SMS. Falta saber se houve comparação além da menção de Rafael ao Twilio.

## Decisão

Enviar os lembretes por SMS pelo Twilio, com um único canal para todas as clínicas, configurado no `.env` [F1]. O SMS começou nas três parceiras em 2020-03-16 [F1], mesmo dia em que `ecca671` o tornou o padrão da configuração.

## Consequências

### Positivas

- O lembrete deixou de depender de o paciente abrir o e-mail, que era o problema relatado [F1].
- O canal continua útil como fallback do WhatsApp [F2].

### Negativas

- Custo por mensagem, depois descrito como "caro" [F1][F2].
- Leitura menor que a do WhatsApp: no piloto de 2023, as faltas caíram de 18%, número que Rafael atribui ao SMS, para 11% [F2].
- Dependência de terceiro: a instabilidade do Twilio em 2024-03-11 contribuiu para jobs presos e lembretes repetidos [F1].

## Situação atual

Emendada pela [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-sms.md): o SMS deixou de ser o canal único e virou o fallback. A escolha do Twilio segue valendo.

## Evidências

- Commits: `8aad430` (2020-03-12, canal de SMS), `ecca671` (2020-03-16, SMS como padrão), `13eb367` (2020-09-09, telefone sem DDD)
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10 a 2020-03-16 e 2024-03-12
- [F2] [Slack #geral](../../contexto/slack/geral.md), 2023-09-12
