# HLD da Horalis: estado atual

Retrato do sistema no último commit do repositório base (`683762f`), conferido no código. O porquê de cada escolha está nas [ADRs](adrs/README.md) e os diagramas em [docs/c4](c4/).

**De onde vem cada informação.** O repositório contém o código e o ambiente de desenvolvimento. A topologia de produção vem só dos rastros, os mais recentes de 2022 a 2024, e aparece marcada como **[rastro]**. O [ARQUITETURA.md](ARQUITETURA.md) é de julho de 2019 e não descreve o sistema de hoje.

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- dar à equipe da clínica um painel web com agenda, pacientes e anexos, além da consulta a profissionais e à lista de espera;
- dar ao app do paciente uma API estável para ver horários, marcar, reagendar e cancelar;
- lembrar o paciente da consulta com até 24 horas de antecedência;
- atender muitas clínicas na mesma instalação sem que uma veja dados da outra. Eram 900 clínicas ativas em fevereiro de 2025 [rastro: [Slack #geral](../contexto/slack/geral.md)].

## 2. Arquitetura geral

Um monólito em PHP 8.2 com Laravel 10 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). A mesma imagem roda em três papéis: aplicação web, worker e scheduler.

```mermaid
flowchart LR
    equipe[Equipe da clínica] --> nginx
    appm[App do paciente] --> nginx
    nginx -->|FastCGI| app[Aplicação]
    app --> pg[(PostgreSQL)]
    app --> redis[(Redis)]
    app --> s3[(S3)]
    scheduler[Scheduler] --> pg
    scheduler -->|enfileira| redis
    worker[Worker] -->|consome| redis
    worker --> pg
    worker --> wa[WhatsApp Cloud API]
    worker --> tw[Twilio SMS]
```

Diagramas C4: [C1 contexto](c4/horalis-c1.puml), [C2 containers](c4/horalis-c2.puml) e [C3 componentes](c4/horalis-c3.puml).

**Produção [rastro].** AWS, com RDS, ElastiCache e S3 ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md)). Em abril de 2022 eram duas instâncias da aplicação atrás de um balanceador e um contêiner de worker ([postmortem](postmortems/2022-04-12-deploy-travado.md)). O tamanho atual do ambiente não está nas fontes.

## 3. Componentes

### Containers

| Container | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27 | Entrada HTTP, arquivos estáticos e repasse ao PHP-FPM |
| `app` | PHP-FPM 8.2, Laravel 10 | Painel e API |
| `worker` | `queue:work redis` | Consome as filas `notificacoes` e `default` ([ADR-004](adrs/ADR-004-fila-redis-com-worker-dedicado.md)) |
| `scheduler` | `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | PostgreSQL 16 | Dados da aplicação ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)) |
| `redis` | Redis 7.2 | Fila, sessões, cache e travas ([ADR-004](adrs/ADR-004-fila-redis-com-worker-dedicado.md), [ADR-011](adrs/ADR-011-sessoes-no-redis.md)) |
| `s3` | Adobe S3Mock no desenvolvimento, Amazon S3 em produção [rastro] | Anexos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |

### Módulos da aplicação

| Módulo | Onde | Papel |
|---|---|---|
| Painel | `app/Http/Controllers`, `resources/views` | Telas da equipe em Blade |
| API v1 | `app/Http/Controllers/Api/V1` | Endpoints do app ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)) |
| Tenancy | `app/Tenancy`, `app/Http/Middleware/IdentificarTenant.php` | Contexto da clínica e escopo global ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) |
| Agenda | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados |
| Lembretes | `app/Lembretes`, `app/Jobs`, `app/Console/Commands/EnfileirarLembretes.php` | Seleção e envio ([ADR-005](adrs/ADR-005-interface-de-canal-de-lembrete.md), [ADR-006](adrs/ADR-006-sms-via-twilio-para-lembretes.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Gravação no S3 e URL temporária ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia | `app/Criptografia/HashCpf.php` e casts dos models | CPF e notas clínicas ([ADR-012](adrs/ADR-012-criptografia-de-campos-sensiveis.md)) |
| Eventos | `app/Events`, `app/Listeners` | Reação à mudança de status ([ADR-014](adrs/ADR-014-evento-de-mudanca-de-status-do-agendamento.md)) |

### Sistemas externos

- **WhatsApp Cloud API (Meta):** canal principal dos lembretes.
- **Twilio:** SMS de fallback.
- **Sentry:** erros não tratados.
- **App do paciente:** cliente da API; o código não está neste repositório.

## 4. Fluxo de requisição

### Painel

1. O navegador chama o nginx, que repassa ao PHP-FPM.
2. O middleware `auth` valida a sessão, guardada no Redis.
3. `IdentificarTenant` lê o `tenant_id` do usuário e define o `TenantContext`. Sem usuário responde 401; sem clínica, 403.
4. O controller consulta os models, que já saem filtrados pela clínica, e devolve a view.

### API

1. O app faz `POST /api/v1/auth/token` com e-mail, senha e slug da clínica, e recebe um token do Sanctum ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)).
2. Nas demais chamadas, `auth:sanctum` encontra o paciente pelo token, e `IdentificarTenant` usa a clínica dele.
3. Ao marcar, a API abre uma transação, trava a linha do profissional e confere o conflito. Horário ocupado responde 409; fora da agenda, 422.
4. Reagendar é marcar com `reagendar_de`: na mesma transação o novo agendamento é criado e o anterior, cancelado.

### Lembretes

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant P as PostgreSQL
    participant R as Redis
    participant W as Worker
    participant M as WhatsApp Cloud API
    participant T as Twilio
    S->>P: agendamentos das próximas 24h sem lembrete, por clínica
    S->>R: trava por agendamento (1 hora) e job
    R->>W: job na fila notificacoes
    W->>P: relê o agendamento
    alt paciente aceitou WhatsApp
        W->>M: template do lembrete
        opt falha no envio
            W->>T: SMS
        end
    else sem aceite
        W->>T: SMS
    end
    W->>P: grava lembrete_enviado_em
```

O "agora" é calculado no fuso de cada clínica. O job tem 3 tentativas, limite de 30 segundos e espera crescente entre elas.

### Anexos

O upload passa pela aplicação e vai para o S3. No download, a aplicação confere se o anexo é da clínica e redireciona para uma URL pré-assinada válida por 10 minutos.

### Mudança de status

`Agendamento::alterarStatus()` publica `AgendamentoStatusAlterado`. Dois listeners síncronos reagem: um registra em log; o outro, em caso de cancelamento, marca as entradas compatíveis da lista de espera como avisadas.

## 5. Modelo de dados

Um único schema (`public`). As tabelas de clínica têm `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    profissionais ||--o{ disponibilidades : ""
    profissionais |o--o{ bloqueios : "ou a clínica toda"
    pacientes ||--o{ agendamentos : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : ""
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "app"
```

| Tabela | Observações |
|---|---|
| `tenants` | Nome, slug único e fuso horário |
| `users` | Equipe; e-mail único no sistema todo; papel admin, recepção ou profissional |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios` | Configuração da agenda; a duração do serviço define o fim do agendamento |
| `pacientes` | `cpf` cifrado, `cpf_hash` indexado, senha do app e `aceita_whatsapp`; e-mail único por clínica |
| `agendamentos` | Status `agendado`, `confirmado`, `cancelado`, `faltou` ou `realizado`; `notas_clinicas` cifradas; `lembrete_enviado_em` |
| `anexos` | Metadados; o arquivo fica no S3 em `tenants/{tenant}/agendamentos/{agendamento}/` |
| `lista_espera` | Data desejada e `avisado_em` |
| `personal_access_tokens`, `failed_jobs`, `password_resets` | Tabelas do framework, sem `tenant_id` |

Os horários dos agendamentos são gravados no horário local da clínica, sem fuso na coluna. Quem compara com o "agora" precisa calculá-lo no fuso da clínica (`Tenant::agora()`), e não com o relógio do banco.

## 6. Interfaces públicas

### API REST `/api/v1`

| Método e rota | Autenticação | Uso |
|---|---|---|
| `POST /api/v1/auth/token` | Nenhuma | Troca e-mail, senha e slug da clínica por um token |
| `GET /api/v1/horarios` | Bearer | Horários livres por profissional, serviço e data |
| `GET /api/v1/agendamentos` | Bearer | Agendamentos do paciente, 20 por página |
| `POST /api/v1/agendamentos` | Bearer | Marca ou, com `reagendar_de`, reagenda |
| `DELETE /api/v1/agendamentos/{id}` | Bearer | Cancela; responde 204 |

Limite de 60 requisições por minuto, por usuário autenticado ou por IP.

### Painel

Rotas web em `routes/web.php`: login, agenda, agendamentos, anexos, pacientes (com busca por nome e por CPF), profissionais e lista de espera. As telas de profissionais e da lista de espera são só de leitura (ver R12).

### Operação

- `GET /health` responde `{"status":"ok"}`.
- `lembretes:enfileirar`: agendado a cada 10 minutos.
- `relatorios:faltas {clinica} {--mes=}`: taxa de faltas por profissional.
- `pacientes:criptografar`: converte dados gravados antes da criptografia.

## 7. Escalabilidade

- **Aplicação sem estado local.** Sessões no Redis ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e anexos no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) permitem várias instâncias.
- **Trabalho lento fora da requisição.** As chamadas ao WhatsApp e ao Twilio ficam no worker ([ADR-004](adrs/ADR-004-fila-redis-com-worker-dedicado.md)).
- **Custo por clínica.** A migration roda uma vez, qualquer que seja o número de clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)). O `lembretes:enfileirar` ainda faz uma consulta por clínica a cada execução.
- **Índices.** Há índice por `tenant_id` e por profissional e início. A busca por nome usa `ilike '%termo%'`, que não aproveita índice comum.
- **Pontos compartilhados.** PostgreSQL e Redis atendem a todas as clínicas.

## 8. Segurança

- **Isolamento entre clínicas.** Filtro por `tenant_id` na aplicação ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)), coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Autenticação.** Painel por sessão com proteção CSRF; app por token do Sanctum ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)). Senhas com hash.
- **Dados sensíveis.** CPF e notas clínicas cifrados com AES-256-CBC; CPF buscado por HMAC-SHA256 com chave separada ([ADR-012](adrs/ADR-012-criptografia-de-campos-sensiveis.md)).
- **Anexos.** PDF, imagem ou texto de até 10 MB, sempre por URL temporária. Bucket sem acesso público e com criptografia [rastro].
- **Autorização.** Não há regra por papel: o papel do usuário só aparece no cabeçalho do painel (ver riscos).

## 9. Observabilidade

- **Erros.** Exceções não tratadas vão para o Sentry quando há DSN configurado. O rastreamento de desempenho está em zero no `.env.example`.
- **Logs.** Saída em `stderr`. Registram mudanças de status (com clínica e usuário), falhas de canal de lembrete e avisos da lista de espera.
- **Saúde.** O `/health` confirma só que o PHP responde; não testa banco, Redis nem S3.
- **Filas.** Falhas definitivas ficam em `failed_jobs`. Não há no repositório métrica nem alerta de tamanho de fila.

## 10. Riscos

Observações sobre o código atual, sem proposta de correção.

| # | Risco | Evidência |
|---|---|---|
| R1 | **O escopo de clínica falha aberto.** Sem `TenantContext` definido, o filtro não é aplicado e a consulta enxerga todas as clínicas. Jobs e comandos rodam assim e dependem de filtrar por conta própria. Os testes de isolamento não cobrem jobs nem a lista de espera. | `app/Tenancy/TenantScope.php`; `app/Jobs/EnviarLembreteAgendamento.php` |
| R2 | **O banco não garante a clínica.** `tenant_id` aceita nulo nas tabelas migradas em 2022. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| R3 | **Proxy não confiável.** A confiança no balanceador, configurada em `69b2887`, se perdeu no upgrade para o Laravel 10 (`40d1dc9`). Atrás de um balanceador, o IP visto é o dele, e o limite por IP do login da API passa a ser dividido entre todos. O código permite concluir isso; o efeito em produção não foi observado. | `app/Http/Middleware/TrustProxies.php`; `app/Providers/RouteServiceProvider.php` |
| R4 | **Papéis sem efeito.** Qualquer usuário da clínica acessa todas as telas, inclusive notas clínicas. | `app/Models/User.php`; `routes/web.php` |
| R5 | **Tokens do app não expiram** e a API não tem rota para revogar. Cada login cria um token novo, sem remover o anterior do mesmo dispositivo. | `config/sanctum.php`; `app/Http/Controllers/Api/V1/AuthController.php` |
| R6 | **Marcação dupla pelo painel.** A API trava o profissional na transação; o painel só verifica o conflito e depois grava. | `app/Http/Controllers/AgendamentoController.php` |
| R7 | **A lista de espera não avisa ninguém.** O listener grava `avisado_em` e escreve em log, mas não envia mensagem. | `app/Listeners/AvisarListaEspera.php` |
| R8 | **Lembrete repetido ou perdido.** Se o provedor aceitar a mensagem e a resposta falhar, o fallback ou a nova tentativa envia de novo. Se os dois canais falharem em todas as tentativas, o job vai para `failed_jobs`, mas o scheduler enfileira outro quando a trava de 1 hora expira, enquanto `lembrete_enviado_em` estiver vazio. O lembrete só se perde se a consulta começar antes de um envio dar certo; reprocessar `failed_jobs` à mão pode duplicar o envio. | `app/Lembretes/CanalComFallback.php`; `app/Console/Commands/EnfileirarLembretes.php` |
| R9 | **Redis concentra funções.** Uma queda atinge ao mesmo tempo o painel, que guarda a sessão nele, os lembretes e toda a API v1, inclusive o login do app: todas as rotas da API passam pelo limitador de requisições, que usa o cache em Redis. | `.env.example`; `config/session.php`; `config/cache.php`; `app/Http/Kernel.php` |
| R10 | **Chaves sem rotação prevista.** Trocar `APP_KEY` ou `CPF_HASH_KEY` inutiliza dados cifrados ou hashes já gravados. | `config/app.php`; `app/Criptografia/HashCpf.php` |
| R11 | **CPF duplicado possível.** A unicidade por clínica é checada só na aplicação; o índice de `cpf_hash` não é único. | `app/Http/Controllers/PacienteController.php` |
| R12 | **Vários cadastros não têm caminho no código.** Fora do seed, nenhuma rota ou comando cria clínicas, usuários do painel, profissionais, serviços, disponibilidades, bloqueios ou entradas na lista de espera. O comando que criava clínicas saiu com o modelo antigo de isolamento (`827b1b7`). Falta saber como esses dados entram hoje. | `routes/web.php`; `routes/api.php`; `app/Console/Commands` |
| R13 | **Produção não está descrita no repositório.** Não há infraestrutura como código nem pipeline. | Ausência no HEAD |
| R14 | **Documentação antiga induz a erro.** O documento de 2019 descreve um sistema que mudou. | [ARQUITETURA.md](ARQUITETURA.md) |
| R15 | **Login do painel sem limite de tentativas.** `POST /login` não tem limitador, então nada no código freia a tentativa de senhas em série. Como os papéis não restringem acesso (R4), uma senha descoberta abre os dados da clínica, inclusive notas clínicas. | `routes/web.php`; `app/Http/Controllers/Auth/LoginController.php` |
| R16 | **Lembrete aceito e não entregue passa despercebido.** O SMS só sai se a chamada ao WhatsApp falhar. Não há webhook de status de entrega, e o agendamento é marcado como lembrado mesmo assim. | `app/Lembretes/CanalComFallback.php`; `routes/api.php` |
| R17 | **O aceite do WhatsApp não pode ser alterado.** Só é marcado na criação do paciente e nasce falso; não há rota para editar o cadastro nem para retirar o aceite. | `app/Http/Controllers/PacienteController.php`; `routes/web.php` |
| R18 | **Link de anexo vale sem login.** Quem tiver a URL pré-assinada acessa o arquivo por até 10 minutos. | `app/Anexos/ArmazenamentoAnexos.php` |
| R19 | **Janela entre código novo e migration [rastro].** Em 2022 a pipeline publicava o código antes de migrar. Se a ordem não mudou, uma migration demorada afeta todas as clínicas ao mesmo tempo. | [Postmortem](postmortems/2022-04-12-deploy-travado.md) |
| R20 | **O contrato da v1 já mudou em produção.** Não há teste que fixe o formato completo da resposta, e a regra de criar uma v2 não foi seguida em 2021 ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)). | `app/Http/Resources/AgendamentoResource.php` |
