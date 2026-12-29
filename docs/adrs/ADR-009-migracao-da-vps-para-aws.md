# ADR-009: Migração da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (CTO) anunciou; demais participantes não registrados
- **Relações:**
  - relates to [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - relates to [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md)
  - a [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e a [ADR-011](ADR-011-sessoes-no-redis.md) dependem desta

## Contexto e problema

Desde 2019 a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor [F1]. Em fevereiro de 2020, Rafael disse que o PostgreSQL já ficava "apertado na VPS de tarde" [F2], mas nenhuma fonte liga isso à migração. O alerta de disco em 85%, de maio de 2020, não serve de indício: eram dumps antigos, e o uso caiu para 52% depois da limpeza [F2].

## Fatores da decisão

> **Needs Input:** nenhuma fonte diz por que a empresa saiu da VPS. O canal só registra que a migração terminou. Falta saber de Rafael Lima o motivo (capacidade, disponibilidade, custo, segurança ou outro) e quando a decisão foi tomada.

## Opções consideradas

1. **AWS, com banco e Redis gerenciados.**
2. **Continuar na VPS.** É a situação anterior; as fontes não registram uma avaliação dela.

> **Needs Input:** as fontes não citam outra nuvem nem uma VPS maior. Falta saber se foram avaliadas.

## Decisão

Mover a produção para a AWS: PostgreSQL no RDS, Redis no ElastiCache, aplicação e worker rodando lá. O plano era desligar a VPS no dia 30 de junho de 2021 [F2]; nenhuma fonte confirma o desligamento. No repositório, a mudança aparece na configuração para rodar atrás do balanceador, na remoção dos scripts da VPS e no scheduler em contêiner próprio, no lugar do cron do servidor.

## Consequências

### Positivas

- Banco e Redis gerenciados [F2][F3].
- Em agosto de 2021 a aplicação ganhou uma segunda instância atrás do balanceador [F2].

### Negativas

- Com duas instâncias, o que ficava no disco de uma não existia na outra: anexos davam 404 e usuários eram deslogados [F2]. Isso levou às ADRs [010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [011](ADR-011-sessoes-no-redis.md).
- O limite de conexões do RDS era "uma preocupação" em 2022 [F4].

## Divergências e lacunas

- **Data.** A decisão é anterior ao que as fontes mostram: `69b2887`, de 2021-05-11, já prepara a aplicação para o balanceador. A data adotada, 2021-06-07, é a do único rastro que registra a migração.
- O repositório não tem infraestrutura como código nem a pipeline de deploy; a topologia vem só dos rastros.

## Evidências

- Commits: `69b2887` (2021-05-11, balanceador), `cad4e26` (2021-06-08, remove os scripts da VPS), `d93c79b` (2021-06-15, scheduler em contêiner)
- Arquivos: `docker-compose.yml`, `scripts/deploy.sh` (no histórico), `scripts/crontab` (no histórico)
- [F1] [docs/ARQUITETURA.md](../ARQUITETURA.md), "Infraestrutura"
- [F2] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2020-02-12, 2020-05-06 a 2020-05-11, 2021-06-07 e 2021-08-10
- [F3] [Postmortem do deploy de 2022-04-12](../postmortems/2022-04-12-deploy-travado.md), "Contexto da infraestrutura"
- [F4] [Ata da reunião de multi-tenancy, 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), opção (b)
