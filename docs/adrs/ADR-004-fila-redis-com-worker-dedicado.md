# ADR-004: Fila em Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Relações:** relates to [ADR-009](ADR-009-migracao-da-vps-para-aws.md); a [ADR-005](ADR-005-interface-de-canal-de-lembrete.md) e a [ADR-011](ADR-011-sessoes-no-redis.md) dependem desta

## Contexto e problema

O comando `lembretes:enviar` rodava pelo cron a cada 10 minutos e enviava os e-mails de forma síncrona. Em 2020-02-10 uma execução levou 14 minutos, a seguinte começou antes do fim e as duas pegaram os mesmos agendamentos. Pacientes receberam o lembrete duas ou três vezes [F1].

## Fatores da decisão

- Eliminar a duplicação e também o tempo de execução, não só um dos dois [F1].
- Não pesar no PostgreSQL, que já ficava "apertado na VPS de tarde" [F1].
- Não abrir conta na AWS só para ter fila [F1].

## Opções consideradas

1. **Só `withoutOverlapping` no agendamento.** Insuficiente sozinha: a execução seguinte é pulada e os lembretes atrasam; "resolve a duplicação, não o tempo". Entrou junto com a fila [F1].
2. **Fila com driver database.** Mais fácil, sem serviço novo. Descartada pelo polling e lock constantes na tabela `jobs` e pela dúvida de em qual schema ela ficaria [F1].
3. **Amazon SQS.** Descartada porque a empresa não estava na AWS; "se um dia a gente for pra lá a gente revê" [F1].
4. **Redis com worker em contêiner separado.**

## Decisão

Redis como driver de fila e um worker dedicado. O comando passa a ser `lembretes:enfileirar`, que só seleciona e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` [F1].

## Consequências

### Positivas

- O comando agendado passou a rodar em 3 segundos [F1].
- No dia seguinte à entrada em produção não havia nova reclamação de duplicidade [F1].
- No incidente de 2022-04-12, os jobs ficaram no Redis e puderam ser reprocessados [F2].

### Negativas

- Dois componentes novos para operar, o Redis e o worker (`e4cf1d5`).
- Foi preciso uma trava em cache por agendamento para não despachar o mesmo lembrete duas vezes se o worker atrasar [F1], implementada em `8142e75`.
- Os limites do job e do worker precisam ser coerentes. Em 2024-03, com job de 120 s e worker de 60 s, houve jobs presos e lembretes repetidos [F1]; os valores foram ajustados em `83763e2`.

## Lacunas

> **Needs Input:** a conversa de 2020 previa rever o SQS se a empresa fosse para a AWS, o que ocorreu em 2021. Nenhuma fonte diz se essa revisão aconteceu nem por que o Redis foi mantido.

## Evidências

- Commits: `e4cf1d5` (2020-02-12, Redis e worker), `2fb26b9` (2020-02-13, job), `d79772d` (2020-02-17, comando), `8142e75` (2020-02-27, trava), `83763e2` (2024-03-12, limites)
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `docker-compose.yml`, `config/queue.php`
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-02-11 a 2020-02-18 e 2024-03-12
- [F2] [Postmortem do deploy de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md), "O que funcionou"
