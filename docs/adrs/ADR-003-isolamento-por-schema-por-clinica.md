# ADR-003: Isolamento das clínicas com um schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:**
  - superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como sensíveis. O advogado da empresa recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra [F1].

## Fatores da decisão

- Orientação jurídica ligada à LGPD [F1][F2].
- Uma consulta com filtro esquecido não pode mostrar dados de outra clínica [F1][F2].

## Opções consideradas

1. **Um schema PostgreSQL por clínica (`clinica_<slug>`)**, com as mesmas tabelas em cada um.
2. **Banco único com uma coluna `clinica_id` em cada tabela.** Descartada pelo risco de vazamento: basta uma consulta sem o filtro [F1].

## Decisão

Cada clínica tem o próprio schema. A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo em cada requisição [F1]. A implementação trouxe o middleware `app/Http/Middleware/DefinirSchemaTenant.php`, as migrations separadas em `database/migrations/tenant` e os comandos `tenants:migrate` e `tenants:criar`.

## Consequências

### Positivas

- Um filtro esquecido não alcançava os dados de outra clínica [F1][F2].

### Negativas

- Exigiu ferramental próprio para migrar todos os schemas e criar o de cada clínica nova [F1].
- O tempo de migration crescia com o número de clínicas: cerca de 10 minutos com 60 clínicas em 2020 e 5h30 com 380 em 2022 [F3].
- Durante o deploy, schemas migrados e não migrados conviviam. Em 2022-04-12 isso causou erro 500 em todas as 380 clínicas em algum momento [F3].

## Situação atual

Substituída pela [ADR-013](ADR-013-schema-unico-com-tenant-id.md). O código foi removido em `827b1b7` (2022-06-28). O [docs/ARQUITETURA.md](../ARQUITETURA.md), de 2019, ainda descreve este modelo como vigente e está desatualizado nesse ponto.

## Evidências

- Commits: `3b304c1` (2019-05-06, início), `7a4da6a` (2019-05-08, `search_path` no middleware), `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`), `827b1b7` (2022-06-28, remoção)
- Arquivos (no histórico): `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`
- [F1] [Ata do kickoff técnico, 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 3
- [F2] [docs/ARQUITETURA.md](../ARQUITETURA.md), "Banco de dados e clínicas"
- [F3] [Postmortem do deploy de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md)
