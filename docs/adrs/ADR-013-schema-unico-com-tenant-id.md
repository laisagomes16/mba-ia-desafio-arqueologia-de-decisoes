# ADR-013: Schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - amends [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md)
  - depends on [ADR-012](ADR-012-criptografia-de-campos-sensiveis.md)

## Contexto e problema

Em 2022-04-12, uma migration precisou passar por 380 schemas e levou cerca de 5h30. Clínicas ainda não migradas ficaram com erro 500, porque o código novo já estava no ar [F1]. O postmortem pediu a revisão do modelo da [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md).

## Fatores da decisão

- O tempo de migration não pode crescer com o número de clínicas, com previsão de passar de 600 até o fim de 2023 [F2].
- O deploy não pode ter estado misto entre clínicas [F2].
- A proteção dos dados sensíveis precisa ser compensada, conforme a DPO [F2][F3].

## Opções consideradas

1. **(a) Manter um schema por clínica e paralelizar as migrations.** O protótipo estimava 50 minutos. Descartada: só reduz o tempo; o crescimento e o estado misto continuam [F2].
2. **(b) Um banco por clínica.** Descartada: piora a migração e a gestão de conexões [F2].
3. **(c) Schema único com Row Level Security.** Descartada: conflita com o pool de conexões, com risco de herdar a clínica da requisição anterior, e ninguém do time dominava RLS [F2].
4. **(d) Schema único com `tenant_id` e escopo global na aplicação.**

## Decisão

Todas as tabelas de clínica ficam em um schema só, com `tenant_id`. Uma trait nos models (`BelongsToTenant`) filtra as consultas e preenche o campo; um middleware identifica a clínica pelo usuário logado ou, na API, pelo token. A unificação só começa com a [ADR-012](ADR-012-criptografia-de-campos-sensiveis.md) em produção [F2].

## Consequências

### Positivas

- A migration roda uma vez só, qualquer que seja o número de clínicas [F2].
- Deixa de haver clínicas em versões diferentes do banco durante o deploy [F2]. A ressalva sobre a ordem do deploy está abaixo.
- Menos conexões e metadados no banco e, como efeito colateral, a possibilidade de um RDS menor [F2]. Em 2023, Thiago confirmou que a conta "caiu bastante depois disso" [F4].

### Negativas

- A separação física deixa de existir. Uma consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica; a mitigação combinada foram testes de isolamento e revisão obrigatória [F2].
- O escopo global só filtra quando há um `TenantContext` definido. Sem ele, como nos jobs e comandos, a consulta alcança todas as clínicas (`app/Tenancy/TenantScope.php`).
- A reescrita do comando de lembretes introduziu uma comparação de horário em UTC, e lembretes saíram 3 horas adiantados até a correção de 2022-11-08 (`81c9949`) [F4].
- Os tokens do app não foram copiados na unificação (`f60eb60`).

## A volta à alternativa descartada em 2019

Em essência, esta é a opção que a [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) descartou: tabelas compartilhadas com uma coluna que identifica a clínica. O risco apontado em 2019, uma consulta sem o filtro mostrar dados de outra clínica, volta a existir, e a ata de 2022 o reconhece [F2]. A ata não menciona a de 2019; a comparação é desta reconstrução. O que mudou entre as duas:

- **O custo do modelo anterior apareceu.** Com 380 clínicas, a migration por schema parou o sistema por horas [F1].
- **O filtro deixou de depender de cada consulta.** O escopo global o aplica nos models [F2].
- **O impacto de um vazamento diminuiu.** CPF e notas clínicas ficam cifrados, conforme a [ADR-012](ADR-012-criptografia-de-campos-sensiveis.md) [F3].
- **Passou a haver testes de isolamento** [F2].

A opção (c), RLS, não foi fechada: Rafael registrou que ela pode ser revisitada se o time ganhar experiência [F2].

## Divergência sobre o motivo

| Fonte | Motivo alegado |
|---|---|
| Postmortem [F1] e ata [F2], de abril e maio de 2022 | Tempo de migration e estado misto no deploy. A ata diz que a economia no RDS "**não foi motivo da escolha**" |
| Slack #geral [F4], 2023-10-17: Helena, ao montar uma apresentação | "a unificação do banco foi pra economizar no RDS" |

**Fonte adotada:** a ata, apoiada pelo postmortem. Ela foi escrita no dia da decisão, por quem participou, e trata a hipótese do custo explicitamente para descartá-la. A mensagem de Helena é de 17 meses depois, e ela não está entre os participantes da reunião. A resposta de Thiago ("sim, a conta caiu bastante depois disso") confirma o efeito, não o motivo.

## Diferenças entre o combinado e o código

- **Estado misto no deploy.** A ata diz que ele deixa de existir [F2]. Isso vale entre clínicas. Mas o postmortem registra que a pipeline publica o código antes de migrar [F1]. Com um schema só, a janela entre as duas etapas fica curta, "em segundos" nas palavras do postmortem, mas não some, e passa a valer para todas as clínicas ao mesmo tempo. **Needs Input:** nenhuma fonte diz se essa ordem mudou.
- **Testes de isolamento.** A ata pedia que "nenhuma rota, consulta ou job" enxergasse dados de outra clínica [F2]. `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` cobre pacientes, agenda, busca por CPF, status, anexos e cancelamento pelo app; não cobre jobs nem a lista de espera.
- **Payload dos jobs.** A ata previa que os jobs carregassem o `tenant_id` no payload. Em `827b1b7` o job passou a receber só o id do agendamento, e continua assim no HEAD (`app/Jobs/EnviarLembreteAgendamento.php`). Nenhuma fonte explica a mudança (**Needs Input**).
- **Cabeçalho da API.** Depois da unificação a API ainda identificou a clínica pelo cabeçalho `X-Clinica` por duas semanas, até `9356b12` (2022-07-12).

## Evidências

- Commits: `396964c` (2022-06-07, escopo global), `e75b0d0` (2022-06-08, middleware), `08fab1a` (2022-06-09, tabelas com `tenant_id`), `f60eb60` (2022-06-14, cópia dos dados), `f61f605` (2022-06-21, testes de isolamento), `827b1b7` (2022-06-28, remove o modelo antigo), `9356b12` (2022-07-12, clínica pelo dono do token)
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- [F1] [Postmortem do deploy de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md)
- [F2] [Ata da reunião de multi-tenancy, 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md)
- [F3] [E-mail da DPO, 2022-05-03](../../contexto/emails/2022-05-03-dpo-criptografia.md)
- [F4] [Slack #geral](../../contexto/slack/geral.md), 2022-11-08 e 2023-10-17
- Conclusão da janela de migração: [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2022-06-27
