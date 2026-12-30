# Arqueologia de decisões da Horalis

Reconstrução das decisões arquiteturais da Horalis, um SaaS de agendamento para clínicas, e retrato da arquitetura atual. Tudo parte do código, do histórico do git e dos rastros deixados pelo time. O que as fontes não respondem está marcado como **Needs Input**.

## Onde está cada parte

Ordem sugerida de leitura:

1. [docs/adrs/README.md](docs/adrs/README.md): linha do tempo, relações entre as decisões e candidatos descartados.
2. [ADR-003](docs/adrs/ADR-003-isolamento-por-schema-por-clinica.md), [ADR-012](docs/adrs/ADR-012-criptografia-de-campos-sensiveis.md) e [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md): a maior mudança de rumo do sistema. As outras ADRs podem ser lidas em qualquer ordem.
3. [docs/HLD.md](docs/HLD.md): o sistema de hoje e os riscos.
4. [docs/c4/](docs/c4/): [C1 contexto](docs/c4/horalis-c1.puml), [C2 containers](docs/c4/horalis-c2.puml) e [C3 componentes](docs/c4/horalis-c3.puml), em PlantUML.

O [docs/ARQUITETURA.md](docs/ARQUITETURA.md) é um documento de 2019, mantido como fonte; ele não descreve o sistema atual.

## Ferramentas de IA

| Ferramenta | Papel |
|---|---|
| Claude Code, com o modelo Claude Opus 5.6 | Leu as fontes, propôs as decisões, redigiu ADRs, índice, HLD, diagramas e README, e escreveu scripts para conferir hashes, datas, caminhos, links e citações |
| `/code-review`, comando do Claude Code | Revisou a entrega e apontou riscos do HLD que não batiam com o código |

## Como o trabalho foi organizado

1. **Rastros.** Atas, e-mail, Slack, documento de 2019 e postmortem, começando pelo `contexto/LEIA-ME.md`. Deles saíram os motivos e as alternativas.
2. **Código atual.** Aplicação, migrations, configuração e compose. Dele saiu o retrato de hoje.
3. **Histórico do git.** Diffs dos commits ligados a cada decisão, para confirmar datas e achar diferenças entre o combinado e o implementado.
4. **Seleção.** Cada candidata passou pela regra dos 3 Es: 15 viraram ADR e as demais estão entre as descartadas do índice.
5. **Escrita.** Primeiro as ADRs, depois os diagramas C4, o índice, o HLD e o README.
6. **Conferência.** Scripts para o que é mecânico, compilação dos diagramas com PlantUML e `/code-review`.
7. **Minha revisão.** Li as ADRs contra as fontes e escrevi do que discordava e o que faltava aprofundar. A IA conferiu cada ponto nas fontes antes de corrigir.
8. **Teste da seleção.** Pedi que a regra dos 3 Es fosse reaplicada às 15 ADRs e decidi o que mudar a partir do resultado.

## Prompts

### Revisar as ADRs contra as fontes

Trechos da revisão que escrevi depois de ler as ADRs:

```text
Do que discordo

1. ADR-007: "o contrato resistiu ao tempo" não bate com o código (o mais grave). A frase se apoia só no Slack de 2023. O histórico mostra duas mudanças na v1 já em produção:
- 5da94bb (2021-10-05): removeu profissional_id e servico_id da resposta e pôs objetos aninhados no lugar. É uma quebra de contrato.
- 1cd87ff (2021-07-13): a lista de agendamentos passou a vir em páginas de 20. Um app antigo que não pagina veria só os 20 primeiros.

Isso contraria a regra da própria decisão. O correto é registrar a divergência; se algum app quebrou, é Needs Input.

[...]

O que aprofundar

ADR-013 (prioridade)
- Volta à opção de 2019: ela adota, em essência, a alternativa que a ADR-003 descartou por risco de vazamento (clinica_id por tabela). Falta dizer isso e explicar o que mudou: criptografia, escopo global e testes.
```

### Testar a seleção das ADRs

```text
aplique a regra dos 3 Es às 15 ADRs, sem alterar nada
```

A IA não reprovou nenhuma, mas pôs três no limite: 005, 011 e 014. A checagem também mostrou uma incoerência no índice: os horários sem fuso tinham sido descartados como "não evidentes", embora o efeito tenha aparecido no incidente de 2022. Com o resultado em mãos, respondi:

```text
mantenha a ADR-014 e corrija a justificativa dos horários sem fuso
```

A nova justificativa está nos candidatos descartados do [índice](docs/adrs/README.md).

## Erros da IA que encontrei

### 1. Contrato da API dado como estável

- **O que a IA escreveu:** "O contrato resistiu ao tempo", na ADR da API, com base só em uma mensagem do Slack de 2023.
- **Evidência:** `1cd87ff` paginou a lista de agendamentos e `5da94bb` trocou campos da resposta por objetos aninhados, os dois com a v1 já em produção.
- **Correção:** a [ADR-007](docs/adrs/ADR-007-api-rest-versionada-na-url.md) registra a divergência entre a regra e o código e deixa como Needs Input se algum app quebrou.

### 2. Benefício que nunca foi implementado

- **O que a IA escreveu:** na ADR do Sanctum, a revogação simples de tokens como consequência positiva, sem ressalva.
- **Evidência:** nenhum commit apaga tokens, e o `routes/api.php` não tem rota de logout nem de bloqueio.
- **Correção:** a [ADR-008](docs/adrs/ADR-008-autenticacao-do-app-com-sanctum.md) separa o que o modelo permite do que o código faz.

### 3. Fonte lida pela metade

- **O que a IA escreveu:** na ADR da AWS, que o disco da VPS em 85% era sinal de aperto e que a VPS foi desligada.
- **Evidência:** as mensagens seguintes no [Slack](contexto/slack/arquitetura.md). O disco tinha dumps antigos e caiu para 52% depois da limpeza. Sobre a VPS, há só o plano: "a VPS desliga dia 30".
- **Correção:** a [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-aws.md) descarta o disco como indício e trata o desligamento como plano não confirmado.
