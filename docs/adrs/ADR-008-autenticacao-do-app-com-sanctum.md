# ADR-008: Autenticação do app com tokens opacos do Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Relações:**
  - amended by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-007](ADR-007-api-rest-versionada-na-url.md)

## Contexto e problema

O paciente precisava se autenticar na nova API. Era necessário poder derrubar o acesso, por exemplo se o paciente perde o celular ou a clínica o bloqueia [F1].

## Fatores da decisão

- Revogação simples [F1].
- Evitar dependência de terceiro: o Sanctum é oficial do Laravel [F1].

## Opções consideradas

1. **JWT com o pacote tymon/jwt-auth.** Proposta de Beatriz, que já o conhecia. Descartada: token stateless é "chato de revogar"; blacklist em cache ou token curto com refresh: "aí a gente reinventa sessão em cima de jwt" [F1].
2. **Laravel Sanctum**, com token opaco guardado no banco.

## Decisão

Sanctum, com um token por dispositivo; "revogar é apagar a linha" [F1]. Em 2021-02-18 ficou combinado que a tabela de tokens ficaria no schema da clínica e que o app mandaria o slug da clínica no login e no cabeçalho `X-Clinica` [F1].

## Consequências

### Positivas

- O modelo permite revogar um token apagando uma linha [F1]. A revogação em si não foi implementada (ver abaixo).
- Uma dependência de terceiro a menos [F1].

### Negativas

- Com os tokens no schema da clínica, era preciso saber a clínica antes de autenticar, daí o cabeçalho `X-Clinica` [F1].
- Na unificação dos schemas os tokens não foram copiados, e o comando avisava que os pacientes teriam de entrar de novo (`f60eb60`).

## Situação atual

Emendada pela [ADR-013](ADR-013-schema-unico-com-tenant-id.md): a tabela de tokens foi para o schema único e, desde `9356b12` (2022-07-12), a clínica vem do dono do token, sem o cabeçalho. O slug continua sendo enviado no login. O uso do Sanctum não mudou.

## Diferenças entre o combinado e o código

- **Revogação.** Poder derrubar o token foi o motivo de preferir o Sanctum ao JWT, mas nenhum commit da `main` apaga tokens e a API não tem rota de logout nem de bloqueio (`routes/api.php`).
- **Um token por dispositivo.** Não é garantido: cada login chama `createToken` e cria mais um, sem remover o anterior do mesmo aparelho (`app/Http/Controllers/Api/V1/AuthController.php`).

> **Needs Input:** nenhuma fonte diz como um acesso é derrubado na prática. Falta saber se alguém apaga a linha direto no banco ou se a necessidade nunca surgiu.

## Lacunas

> **Needs Input:** `config/sanctum.php` define `expiration` como nulo, ou seja, sem expiração. Nenhuma fonte diz se isso foi decidido ou se é só o padrão do pacote.

## Evidências

- Commits: `4381c6b` (2021-03-02, instala o Sanctum), `e75f608` (2021-03-04, login por token e `X-Clinica`), `9356b12` (2022-07-12, clínica pelo dono do token)
- Arquivos: `app/Http/Controllers/Api/V1/AuthController.php`, `config/sanctum.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-02-17 e 2021-02-18
