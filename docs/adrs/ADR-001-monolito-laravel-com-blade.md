# ADR-001: Monólito Laravel com telas renderizadas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:** nenhuma declarada aqui; a [ADR-007](ADR-007-api-rest-versionada-na-url.md) depende desta

## Contexto e problema

O MVP precisava estar em produção em três meses, para três clínicas parceiras, com prazo "inegociável" [F1]. O time técnico eram duas pessoas. Era preciso escolher a stack e a forma de construir o sistema.

## Fatores da decisão

- O time dominava PHP e Laravel e já tinha entregado projetos assim [F1].
- O prazo não comportava aprender uma stack nova nem manter dois projetos, API e front [F1].
- As telas do MVP eram formulários e listagens, sem interface muito dinâmica [F1].

## Opções consideradas

1. **Monólito em PHP com Laravel e telas em Blade.**
2. **Back-end em Node com SPA em React.** Descartada: ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado [F1].

## Decisão

Um único projeto Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado [F1]. O commit `92b00f0` remove do esqueleto do Laravel o que era de front-end JavaScript.

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo [F2].
- Não há build de JavaScript: cada tela é uma view e o visual vem de um CSS simples [F3], situação que continua no HEAD (`resources/views/layouts/painel.blade.php`, `public/css/painel.css`).

### Negativas

- Sem API: quando o app do paciente foi planejado, em 2021, "tudo" era Blade e a API teve de ser criada [F2].
- A ata já registra que a escolha poderia ser revista "se houver app ou front mais rico" [F1].

## Divergências e lacunas

- **Ordem dos fatos.** Os commits `c5c258b` e `92b00f0` ("vamos de blade puro") são de 2019-04-01, um dia antes da reunião. A ata adotada como data é o primeiro registro com motivos e alternativas; o repositório mostra que a escolha já estava em andamento.

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial em Laravel 5.8), `92b00f0` (2019-04-01, remove o front-end do esqueleto), `5a498bb` (2019-04-04, layout base do painel)
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`
- [F1] [Ata do kickoff técnico, 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seções 1 e 2
- [F2] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2019-07-01 e 2021-02-17
- [F3] [docs/ARQUITETURA.md](../ARQUITETURA.md), "Visão geral" (documento de 2019)
