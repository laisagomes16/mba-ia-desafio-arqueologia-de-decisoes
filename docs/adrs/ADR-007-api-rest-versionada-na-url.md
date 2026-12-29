# ADR-007: API REST para o app, no monólito e versionada na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
- **Relações:** depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md); a [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md) depende desta

## Contexto e problema

O app do paciente precisava ver horários livres, marcar, listar e cancelar agendamentos, e o sistema só tinha telas em Blade [F1].

## Fatores da decisão

- Não dá para forçar a atualização de um app de loja; haverá pacientes meses com a versão antiga, então o contrato não pode quebrar [F1].
- Facilidade de enxergar a versão no log e de rotear [F1].

## Opções consideradas

1. **REST com a versão na URL (`/api/v1`), dentro do monólito.**
2. **REST com a versão no cabeçalho.** Marcos perguntou se não seria mais "correto"; preterida porque a URL é mais visível no log, mais fácil de rotear e, no app, "é só a base url" [F1].
3. **GraphQL.** Era o plano no documento de 2019 [F2], mas não aparece na conversa de 2021.

> **Needs Input:** nenhuma fonte explica por que o plano de GraphQL foi abandonado. Falta saber se foi reavaliado ou só esquecido.

## Decisão

API REST em `routes/api.php`, no mesmo monólito, com prefixo `/api/v1`. Uma mudança grande vira `/api/v2` e a v1 continua viva até os pacientes atualizarem [F1].

## Consequências

### Positivas

- O contrato resistiu ao tempo: o app 3.0, em 2023, seguiu na v1 sem precisar de v2 [F1].
- A API entrou em produção em 2021-03-24, cerca de cinco semanas depois da decisão [F1].

### Negativas

- Uma eventual v2 obriga a manter as duas versões no ar até os pacientes atualizarem [F1].
- No deploy de 2022-04-12, o erro 500 atingiu o painel e o app do paciente ao mesmo tempo [F3].

## Evidências

- Commits: `e75f608` (2021-03-04, prefixo `v1` e login), `c1f87bc` (2021-03-09, horários), `5d1b376` (2021-03-11, agendamentos), `b267361` (2021-03-17, cancelamento)
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17, 2021-03-24 e 2023-08-01
- [F2] [docs/ARQUITETURA.md](../ARQUITETURA.md), "Próximos passos"
- [F3] [Postmortem do deploy de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md), "Impacto"
