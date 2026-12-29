# ADR-015: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO) anunciou; Juliana Prado e Marcos Teixeira participaram
- **Relações:**
  - amends [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md)
  - depends on [ADR-005](ADR-005-interface-de-canal-de-lembrete.md)

## Contexto e problema

O lembrete saía por SMS desde 2020. As clínicas pediam WhatsApp desde aquela época [F1]. Um piloto com 40 clínicas, em julho e agosto de 2023, mostrou as faltas caindo de 18% para 11% [F2].

## Fatores da decisão

- Resultado do piloto [F2].
- O SMS "é caro por mensagem e paciente lê muito menos que whatsapp" [F2].
- Evitar mais um intermediário cobrando por mensagem e guardando dado de paciente [F2].

## Opções consideradas

1. **Ficar só no SMS.** Descartada pelo resultado do piloto, pelo custo e pela leitura menor [F2].
2. **WhatsApp por um BSP (provedor intermediário).** Dois foram avaliados, sem nomes nas fontes. Descartada: cobram em cima do que a Meta já cobra e seriam mais um intermediário com dado de paciente [F2].
3. **WhatsApp direto pela Cloud API da Meta, com fallback para SMS.**

## Decisão

O WhatsApp é o canal principal em todas as clínicas, pela Cloud API da Meta, com template aprovado e uma chamada HTTP por lembrete. Só vai para paciente com `aceita_whatsapp`; sem aceite, ou se o envio falhar, sai SMS [F2]. No código, `CanalComFallback` tenta os canais na ordem de `config/lembretes.php`.

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto [F2].
- Entrou como mais uma implementação de `CanalLembrete`, quase sem mexer no job [F2].

### Negativas

- Exige template aprovado no gerenciador da Meta [F2].
- Exige o aceite do paciente; quem não aceitou continua no SMS, e os dois provedores precisam ser mantidos [F2].
- O fallback só cobre falha na chamada HTTP. A aplicação não tem webhook para receber o status de entrega, então uma mensagem aceita pela Meta e não entregue não gera SMS (`app/Lembretes/CanalComFallback.php`, `routes/api.php`).
- O aceite nasce desmarcado e só pode ser marcado na criação do paciente: não há rota para editar um cadastro existente (`routes/web.php`).

## Situação dos canais anteriores

O SMS da [ADR-006](ADR-006-sms-via-twilio-para-lembretes.md) deixou de ser o canal único e virou fallback. O e-mail deixou de ser selecionável em `16d93d2`, e a classe que restava foi apagada em `5b4aca3` (2023-12-05). Nenhuma fonte comenta o fim do e-mail (**Needs Input**).

## Divergências e lacunas

- **Piloto antes do código.** Rafael situa o piloto em julho e agosto, mas o primeiro commit do canal é `174d1ba`, de 2023-09-05, e o do aceite, `e1dc55f`, de 2023-09-06.

> **Needs Input:** falta saber como o piloto rodou, já que a `main` ainda não tinha o canal.

- **Alcance no lançamento.** O anúncio diz que o WhatsApp é o canal principal "em todas as clínicas" [F2], mas o campo de aceite entrou seis dias antes, com valor padrão falso, e nenhum commit o preenche para quem já era paciente.

> **Needs Input:** falta saber quantos pacientes tinham aceitado e recebiam WhatsApp de fato, e como o aceite dos pacientes antigos foi registrado.

## Evidências

- Commits: `174d1ba` (2023-09-05, canal WhatsApp), `e1dc55f` (2023-09-06, aceite), `16d93d2` (2023-09-12, canal principal com fallback), `0e38e8f` (2023-09-19, testes), `5b4aca3` (2023-12-05, remove o canal de e-mail)
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-03-10
- [F2] [Slack #geral](../../contexto/slack/geral.md), 2023-09-12
