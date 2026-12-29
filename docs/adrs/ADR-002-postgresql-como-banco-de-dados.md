# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** relates to [ADR-009](ADR-009-migracao-da-vps-para-aws.md); a [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) depende desta

## Contexto e problema

O sistema precisava de um banco para agenda, pacientes e clínicas. A ata do kickoff registra o assunto em uma linha: "Banco: Postgres (o Rafael já deixou configurado)" [F1]. O primeiro commit, da véspera, já traz `DB_CONNECTION=pgsql` e o serviço no compose.

## Fatores da decisão

> **Needs Input:** nenhuma fonte diz por que o PostgreSQL foi escolhido. Falta saber de Rafael Lima quais critérios pesaram (experiência prévia, recursos do banco, custo) e se o isolamento por schema, decidido na mesma reunião, influenciou a escolha.

## Opções consideradas

1. **PostgreSQL.**

> **Needs Input:** as fontes não registram nenhuma alternativa. Falta saber se outro banco chegou a ser avaliado.

## Decisão

Usar PostgreSQL como banco relacional único da aplicação [F1]. Continua assim no HEAD (`config/database.php`, `docker-compose.yml`).

## Consequências

### Positivas

- O suporte a vários schemas no mesmo banco, com troca de `search_path`, permitiu o isolamento da [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) [F2].
- Foi mantido na mudança para a AWS, como RDS [F3].

### Negativas

- O código usa recursos próprios do PostgreSQL, como o `ilike` em `app/Http/Controllers/PacienteController.php` e o `ALTER COLUMN ... TYPE` em `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`; trocar de banco exigiria revisá-los (leitura do código).
- O relógio do banco roda em UTC e os horários são gravados no horário local. A diferença apareceu no incidente dos lembretes de 2022-11-08 [F4].

## Evidências

- Commit: `c5c258b` (2019-04-01, projeto inicial, já com PostgreSQL)
- Arquivos: `config/database.php`, `docker-compose.yml`, `.env.example`
- [F1] [Ata do kickoff técnico, 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), "Outros pontos de stack"
- [F2] [docs/ARQUITETURA.md](../ARQUITETURA.md), "Banco de dados e clínicas"
- [F3] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-06-07
- [F4] [Slack #geral](../../contexto/slack/geral.md), 2022-11-08
