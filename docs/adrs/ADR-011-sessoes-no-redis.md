# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - depends on [ADR-004](ADR-004-fila-redis-com-worker-dedicado.md)
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-aws.md)

## Contexto e problema

A sessão do painel ficava em arquivo no servidor. Com a segunda instância atrás do balanceador, quem trocava de instância perdia a sessão, e havia "gente sendo deslogada do nada" [F1].

## Fatores da decisão

- A sessão precisa valer em qualquer instância [F1].
- O Redis já existia no ElastiCache e a conexão estava pronta [F1].

## Opções consideradas

1. **Voltar a uma instância só.** Adotada apenas como contenção [F1].
2. **Sessão no Redis já existente.**

> **Needs Input:** nenhuma outra alternativa aparece nas fontes, como sessão em banco ou afinidade de sessão no balanceador. Falta saber se foi considerada.

## Decisão

Guardar a sessão no Redis, "no mesmo movimento" dos anexos: "é só SESSION_DRIVER=redis, usa a conexão que já existe" [F1]. O mesmo commit também troca o cache de arquivo para Redis; as fontes não comentam essa parte.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18 [F1].
- Nenhum serviço novo: reaproveita a conexão existente [F1].

### Negativas

- O login no painel passa a depender do Redis, que já atendia a fila (leitura de `config/session.php` e `config/queue.php`).

## Evidências

- Commit: `4e96d46` (2021-08-17, sessões no Redis)
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 a 2021-08-18
