# ADR-010: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-009](ADR-009-migracao-da-vps-para-aws.md)

## Contexto e problema

Exames e documentos ficavam no disco local do servidor. Quando a segunda instância da aplicação entrou no balanceador, o upload caía numa instância e o download na outra, e a Clínica Movimento reclamou que "o anexo sumiu" [F1].

## Fatores da decisão

- O arquivo precisa estar acessível a partir de qualquer instância [F1].
- O arquivo nunca pode ficar público [F1].

## Opções consideradas

1. **Voltar a uma instância só.** Adotada apenas como contenção, "até resolver" [F1].
2. **S3 com URL pré-assinada.**

> **Needs Input:** as fontes não registram alternativas ao S3, como um disco compartilhado entre as instâncias, nem por que o download é direto do S3 em vez de passar pela aplicação.

## Decisão

Guardar os anexos no S3 e entregar o download por URL pré-assinada (`temporaryUrl`) que expira "em poucos minutos". O bucket tem bloqueio de acesso público e criptografia, e a aplicação usa uma role só com put e get nele [F1]. No código a validade é de 10 minutos (`app/Anexos/ArmazenamentoAnexos.php`).

## Consequências

### Positivas

- Upload e download funcionam alternando de instância, e as duas voltaram ao balanceador em 2021-08-18 [F1].
- O arquivo não é público: o link é temporário [F1].

### Negativas

- Exigiu copiar cerca de 41 mil arquivos com um comando próprio e conferir as contagens antes de apagar o disco local [F1].
- O controle de acesso ao arquivo mudou. Antes, o Laravel conferia o login em cada download [F2]. Agora ele confere ao gerar o link, e quem tiver o link acessa o arquivo por até 10 minutos, sem login (`app/Anexos/ArmazenamentoAnexos.php`).
- O ambiente de desenvolvimento passou a precisar de um serviço compatível com S3 (`72295a3`).

## Evidências

- Commits: `72295a3` (2021-08-10, disco S3), `1eec607` (2021-08-11, upload e URL temporária), `220dd2e` (2021-08-12, comando de cópia)
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (no histórico)
- [F1] [Slack #arquitetura](../../contexto/slack/arquitetura.md), 2021-08-10 a 2021-08-19
- [F2] [docs/ARQUITETURA.md](../ARQUITETURA.md), "Anexos"
