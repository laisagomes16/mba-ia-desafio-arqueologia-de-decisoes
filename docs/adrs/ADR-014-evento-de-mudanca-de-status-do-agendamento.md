# ADR-014: Evento de domínio para a mudança de status do agendamento

- **Status:** Accepted
- **Data:** 2022-10-04
- **Decisores:** Marcos Teixeira (autor dos commits); demais participantes não registrados
- **Relações:** nenhuma sustentada pelas fontes

## Contexto e problema

Até então, o painel e a API alteravam o status do agendamento direto no model, cada um no próprio controller. Em `8aad4ed` essa alteração passa a ter um ponto único, que também publica um evento. A decisão aparece só no código: nenhum rastro fala dela.

## Fatores da decisão

> **Needs Input:** nenhuma fonte diz por que o evento foi criado. O primeiro uso, dois dias depois, foi registrar a mudança no log (`9c5c3ab`), e o segundo, um ano depois, a lista de espera (`3f24942`). Falta saber de Marcos Teixeira se a motivação era auditoria, desacoplamento ou algum recurso já planejado.

## Opções consideradas

1. **Evento de domínio com listeners do Laravel.**
2. **Alterar o status direto nos controllers.** É a situação anterior, visível no diff de `8aad4ed`.

> **Needs Input:** as fontes não registram alternativas discutidas, como observers do Eloquent.

## Decisão

Toda mudança de status feita por `Agendamento::alterarStatus()` publica `AgendamentoStatusAlterado`, com o agendamento e o status anterior. As reações ficam em listeners registrados em `app/Providers/EventServiceProvider.php`.

## Consequências

Lidas do código, já que não há rastro.

### Positivas

- Painel e API passam pelo mesmo ponto ao mudar o status.
- A reação ao cancelamento para a lista de espera entrou como um listener novo, sem tocar nos controllers (`3f24942`).

### Negativas

- Os listeners não implementam `ShouldQueue`: rodam de forma síncrona, na própria requisição.
- O listener da lista de espera só grava `avisado_em` e escreve no log. Apesar do nome e da mensagem do commit, nenhum aviso é enviado ao paciente ou à clínica (`app/Listeners/AvisarListaEspera.php`).
- O evento só sai por `alterarStatus()`. Quem gravar o status por outro caminho não o dispara.

## Evidências

- Commits: `8aad4ed` (2022-10-04, evento), `9c5c3ab` (2022-10-06, listener de log), `3f24942` (2023-11-14, listener da lista de espera)
- Arquivos: `app/Events/AgendamentoStatusAlterado.php`, `app/Models/Agendamento.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`
- Rastros: nenhum encontrado
