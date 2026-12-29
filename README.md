# Arqueologia de decisões da Horalis

Reconstrução das decisões arquiteturais da Horalis, um SaaS de agendamento para clínicas, e retrato da arquitetura atual. Tudo parte do código, do histórico do git e dos rastros deixados pelo time. O que as fontes não respondem está marcado como **Needs Input**.

Enunciado original: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Onde está cada parte

Ordem sugerida de leitura:

1. [docs/adrs/README.md](docs/adrs/README.md): linha do tempo, relações entre as decisões e candidatos descartados.
2. [ADR-003](docs/adrs/ADR-003-isolamento-por-schema-por-clinica.md), [ADR-012](docs/adrs/ADR-012-criptografia-de-campos-sensiveis.md) e [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md): a maior mudança de rumo do sistema. As outras ADRs podem ser lidas em qualquer ordem.
3. [docs/HLD.md](docs/HLD.md): o sistema de hoje e os riscos.
4. [docs/c4/](docs/c4/): [C1 contexto](docs/c4/horalis-c1.puml), [C2 containers](docs/c4/horalis-c2.puml) e [C3 componentes](docs/c4/horalis-c3.puml), em PlantUML.

O código e os rastros em [contexto/](contexto/LEIA-ME.md) estão como no repositório base. O [docs/ARQUITETURA.md](docs/ARQUITETURA.md) é um documento de 2019, mantido como fonte; ele não descreve o sistema atual.

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Claude Code, com o modelo Claude Opus 5.6 | Única ferramenta de IA. Leu as fontes, propôs as decisões, redigiu ADRs, HLD, diagramas e este README, e escreveu os scripts de conferência |
| `git` e `gh` | Fork, histórico, diffs e busca de quando cada trecho entrou ou saiu |
| PlantUML | Compilação dos diagramas C4 com `-checkonly` e imagens para conferência visual |
| Mermaid no Chrome sem interface | Renderização dos diagramas do índice e do HLD |
| Scripts em Python, fora do repositório | Conferência de hashes, datas, caminhos, links, relações e citações |

Os plugins de ADR e de diagramas do curso não foram usados: o formato foi escrito direto a partir dos requisitos do enunciado.

## Como o trabalho foi organizado

1. **Rastros primeiro.** `contexto/LEIA-ME.md`, atas, e-mail, Slack, documento de 2019 e postmortem. Deles saíram os motivos e as alternativas.
2. **Código no HEAD.** Leitura da aplicação, das migrations, da configuração e do compose. Dela saiu o retrato atual.
3. **Histórico.** Diffs dos commits ligados a cada candidata, para confirmar datas e achar diferenças entre o combinado e o implementado.
4. **Seleção.** Cada candidata passou pela regra dos 3 Es: 15 viraram ADR e as demais estão na lista de descartadas do índice.
5. **Escrita.** ADRs, depois diagramas C4, índice e HLD. Cada motivo aponta para a fonte.
6. **Conferência.** Scripts para o que é mecânico e releitura para o que é interpretação.
7. **Revisão automática.** `/code-review` sobre a entrega publicada, com correções no HLD.
8. **Revisão crítica das ADRs.** Li as ADRs contra as fontes e escrevi uma lista de discordâncias e pontos a aprofundar. A IA conferiu cada item nas fontes antes de mudar o texto.

Cruzar as fontes revelou pontos que nenhuma delas conta sozinha:

- A unificação do banco é lembrada em 2023 como economia no RDS, mas a ata da decisão diz que esse não foi o motivo ([ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md)).
- O piloto do WhatsApp é anterior ao primeiro commit do canal ([ADR-015](docs/adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md)).
- A confiança no balanceador, configurada em 2021, se perdeu no upgrade para o Laravel 10 (riscos do [HLD](docs/HLD.md)).

## Prompts

O trabalho foi conduzido com os pedidos abaixo, reproduzidos como foram escritos. O primeiro preparou o repositório:

```text
https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes. Faça um fork público e clone o fork completo: o histórico de commits é material de trabalho, não detalhe.
```

O segundo passou o enunciado inteiro como especificação, com requisitos, restrições e critérios de aceite:

```text
esse é o desafio do meu curso, leia essas informacoes e faca o que é preciso

[texto integral do enunciado]
```

O enunciado funcionou como as regras do trabalho: citar evidência em cada ADR, marcar Needs Input no que não tem resposta e não registrar opinião.

Com a primeira versão publicada, vieram a revisão automática e o pedido de correção:

```text
/code-review
```

```text
sim, corrija o HLD e o README
```

O último foi a revisão crítica das ADRs, escrita por mim. Trecho:

```text
1. ADR-007: "o contrato resistiu ao tempo" não bate com o código (o mais grave). A frase se apoia só no Slack de 2023. O histórico mostra duas mudanças na v1 já em produção:
- 5da94bb (2021-10-05): removeu profissional_id e servico_id da resposta e pôs objetos aninhados no lugar. É uma quebra de contrato.
- 1cd87ff (2021-07-13): a lista de agendamentos passou a vir em páginas de 20. Um app antigo que não pagina veria só os 20 primeiros.

Isso contraria a regra da própria decisão. O correto é registrar a divergência; se algum app quebrou, é Needs Input.
```

## Erros da IA e como apareceram

Os três primeiros estavam nos rascunhos e foram pegos na etapa de conferência, antes do primeiro commit. Os demais já estavam publicados: o quarto apareceu no `/code-review`, e os três últimos fui eu que encontrei, na revisão crítica das ADRs.

### 1. Causa inventada na ADR da API

- **O que a IA escreveu:** "Por morar no monólito, a API caiu junto com o painel no deploy de 2022-04-12".
- **O que denunciou:** a releitura do [postmortem](docs/postmortems/2022-04-12-deploy-travado.md). Ele registra erro 500 no painel e no app, mas atribui o problema à coluna que faltava nos schemas não migrados. Em nenhum momento culpa o monólito.
- **Correção:** a [ADR-007](docs/adrs/ADR-007-api-rest-versionada-na-url.md) agora diz só que o erro atingiu os dois ao mesmo tempo.

### 2. Citação alterada na ADR do Sanctum

- **O que a IA escreveu:** entre aspas, "reinventar sessão em cima de jwt".
- **O que denunciou:** um script que procura nas fontes cada trecho entre aspas. A mensagem de Rafael no [Slack](contexto/slack/arquitetura.md), em 2021-02-17, é "aí a gente reinventa sessão em cima de jwt".
- **Correção:** a [ADR-008](docs/adrs/ADR-008-autenticacao-do-app-com-sanctum.md) traz a frase literal.

### 3. Motivo atribuído à DPO sem ela ter dito

- **O que a IA escreveu:** que o CPF devia ser criptografado porque "identifica o paciente", citando o e-mail da DPO.
- **O que denunciou:** a releitura do [e-mail](contexto/emails/2022-05-03-dpo-criptografia.md). Ele justifica as notas clínicas como dado de saúde, mas não dá essa razão para o CPF.
- **Correção:** a [ADR-012](docs/adrs/ADR-012-criptografia-de-campos-sensiveis.md) registra o pedido para os dois campos e a justificativa só onde ela existe.

### 4. Riscos do HLD que não batiam com o código

- **O que a IA escreveu:** que um lembrete com falha nos dois canais parava em `failed_jobs`, que uma queda do Redis só tirava o limite de requisições da API e que só faltava caminho para criar clínicas.
- **O que denunciou:** o comando `/code-review` do Claude Code, rodado sobre a entrega, com cada achado conferido no código em seguida. O `app/Console/Commands/EnfileirarLembretes.php` volta a selecionar todo agendamento sem `lembrete_enviado_em`; o `app/Http/Kernel.php` aplica o limitador a todas as rotas da API; e nenhuma rota cria entradas na lista de espera, profissionais ou serviços.
- **Correção:** os riscos R8, R9 e R12 do [HLD](docs/HLD.md) foram reescritos, e entrou o R15, sobre o login do painel sem limite de tentativas, que faltava.

### 5. Contrato da API dado como estável

- **O que a IA escreveu:** "O contrato resistiu ao tempo", na ADR da API, com base só em uma mensagem do Slack de 2023.
- **O que denunciou:** o histórico. `1cd87ff` paginou a lista de agendamentos e `5da94bb` trocou campos da resposta por objetos aninhados, os dois com a v1 já em produção.
- **Correção:** a [ADR-007](docs/adrs/ADR-007-api-rest-versionada-na-url.md) registra a divergência entre a regra e o código e deixa como Needs Input se algum app quebrou.

### 6. Benefício que nunca foi implementado

- **O que a IA escreveu:** na ADR do Sanctum, a revogação simples como consequência positiva, sem ressalva.
- **O que denunciou:** a busca no histórico. Nenhum commit apaga tokens e a API não tem rota de logout ou bloqueio. O próprio HLD já apontava isso no R5.
- **Correção:** a [ADR-008](docs/adrs/ADR-008-autenticacao-do-app-com-sanctum.md) separa o que o modelo permite do que o código faz.

### 7. Fonte lida pela metade

- **O que a IA escreveu:** na ADR da AWS, que o disco em 85% era sinal de aperto e que a VPS foi desligada.
- **O que denunciou:** as mensagens seguintes do mesmo canal. O disco tinha dumps antigos e caiu para 52% depois da limpeza. Sobre a VPS, há só o plano: "a VPS desliga dia 30".
- **Correção:** a [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-aws.md) descarta o disco como indício e trata o desligamento como plano não confirmado.

A minha revisão também levou a aprofundar as ADRs [010](docs/adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md), [012](docs/adrs/ADR-012-criptografia-de-campos-sensiveis.md), [013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md), [014](docs/adrs/ADR-014-evento-de-mudanca-de-status-do-agendamento.md) e [015](docs/adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md). Ao conferi-la, a IA achou mais um ponto: o aceite do WhatsApp só pode ser marcado na criação do paciente.

## Como conferir

```bash
git merge-base --is-ancestor 683762f main && echo ok
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```
