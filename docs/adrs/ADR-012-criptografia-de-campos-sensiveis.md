# ADR-012: Criptografia de CPF e notas clínicas em nível de campo

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), por orientação de Paula Mendes (DPO externa)
- **Relações:** nenhuma declarada aqui; a [ADR-013](ADR-013-schema-unico-com-tenant-id.md) depende desta

## Contexto e problema

O time avaliava juntar os dados de todas as clínicas na mesma base. A DPO respondeu que a LGPD não proíbe, mas que isso retira a proteção que vinha "de graça" com a separação [F1].

## Fatores da decisão

- A DPO pediu proteção para os dois campos: as notas clínicas, por serem dado de saúde e portanto sensível, e o CPF [F1].
- Quem consulta a tabela diretamente, ou uma consulta mal escrita, não deve ver texto claro [F1].
- A recepção busca paciente por CPF o tempo todo e isso precisa continuar funcionando [F1].

## Opções consideradas

1. **Contar só com a criptografia em repouso do banco gerenciado.** Insuficiente: protege contra roubo de disco ou backup, não contra acesso pela aplicação ou por consultas [F1].
2. **Criptografar durante ou depois da unificação.** Não recomendada pela DPO [F1].
3. **Criptografia por campo na aplicação, antes da unificação, com hash com chave para a busca.**

## Decisão

Gravar `cpf` e `notas_clinicas` criptografados pela aplicação, com o cast `encrypted` do Laravel, e manter ao lado do CPF um HMAC-SHA256 com chave própria (`cpf_hash`) para a busca exata. Rafael confirmou por e-mail em 2022-05-04: "vamos fazer a criptografia [...] antes de qualquer unificação" [F1]. A ata de 2022-05-20 registra o desenho técnico [F2].

## Consequências

### Positivas

- Quem lê a tabela diretamente vê texto cifrado; há teste para as notas clínicas em `tests/Feature/CriptografiaTest.php`.
- A busca por CPF continua possível pela comparação dos hashes [F1].
- Cumpriu a condição para a [ADR-013](ADR-013-schema-unico-com-tenant-id.md) [F2].

### Negativas

- O CPF cifrado não pode ser pesquisado diretamente; só funciona a busca pelo número completo, via hash [F1].
- Mais uma chave secreta para guardar fora do banco [F1].
- Os dados existentes precisaram ser convertidos em todos os schemas [F2].

## Recomendações da DPO além da criptografia

| Recomendação [F1] | O que as fontes mostram |
|---|---|
| Testes automatizados de isolamento entre clínicas | Criados em `f61f605` (2022-06-21); os limites estão na [ADR-013](ADR-013-schema-unico-com-tenant-id.md) |
| Registrar a mudança no relatório de impacto (RIPD) | A ata deixou com Rafael a tarefa de avisar a DPO [F2]; não há registro de que foi feito |
| Restringir e registrar o acesso direto ao banco de produção | Não aparece na ata nem em outra fonte |

> **Needs Input:** falta saber se o RIPD foi atualizado e se o acesso direto ao banco foi restringido e registrado.

## Lacunas

> **Needs Input:** em 2022-05-20 faltava confirmar que a conversão tinha rodado sem pendência em todos os schemas, com prazo para 2022-05-27 [F2]. Nenhuma fonte registra a confirmação; só se sabe que a janela da unificação foi concluída depois.

> **Needs Input:** as fontes não dizem onde as chaves ficam em produção nem se há plano de rotação. O `.env.example` traz valores preenchidos para `CPF_HASH_KEY`, desde `98ff77d`, e para `APP_KEY`, desde `d1d3c8e` (2024-08-20). Um comentário no arquivo diz que a primeira é "chave fixa de desenvolvimento"; sobre a `APP_KEY` não há nota. Falta confirmar que a produção usa outros valores.

## Evidências

- Commits: `1be1d22` (2022-05-10, casts), `98ff77d` (2022-05-12, `cpf_hash` e busca), `1896d92` (2022-05-17, conversão dos dados)
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`
- [F1] [E-mail da DPO e resposta, 2022-05-03 e 2022-05-04](../../contexto/emails/2022-05-03-dpo-criptografia.md)
- [F2] [Ata da reunião de multi-tenancy, 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), "Condição para a migração"
