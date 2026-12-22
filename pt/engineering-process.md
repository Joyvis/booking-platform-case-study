# Processo de engenharia

[English](../engineering-process.md) · **Português** · [Voltar ao estudo de caso](README.md)

O produto é construído com agentes de IA trabalhando dentro de um processo de desenvolvimento
guiado por especificação (SDD). Os agentes escrevem a maior parte do código; o processo decide o
que eles constroem, prova que o que foi construído bate com a especificação e mede onde o
próprio processo falha.

## Da ideia à produção

```mermaid
flowchart TB
  I["&nbsp;&nbsp;Ideia&nbsp;&nbsp;"] --> D["&nbsp;&nbsp;Documento de domínio&nbsp;&nbsp;"]
  D --> Q["&nbsp;&nbsp;Dúvidas viram decisões&nbsp;&nbsp;"]
  Q --> B["&nbsp;&nbsp;Issues dimensionadas&nbsp;&nbsp;"]
  B --> W["&nbsp;&nbsp;Agentes implementam&nbsp;&nbsp;"]
  W --> R["&nbsp;&nbsp;Duas revisões por IA&nbsp;&nbsp;"]
  R --> C{"&nbsp;&nbsp;CI verde?&nbsp;&nbsp;"}
  C -->|sim| M["&nbsp;&nbsp;Merge&nbsp;&nbsp;"]
  C -->|não| W
  M --> P["&nbsp;&nbsp;Promoção para produção&nbsp;&nbsp;"]
```

Cada etapa tem entrada e saída definidas. Uma funcionalidade começa como documento de domínio,
toda ambiguidade vira uma pergunta respondida pelo dono do produto e registrada como decisão, e só
então o trabalho é quebrado em issues dimensionadas com critérios de aceite. Os agentes
implementam essas issues e, quando a especificação tem uma lacuna, param e perguntam em vez de
adivinhar. Bugs voltam para a especificação antes de serem corrigidos, e mudanças em comportamento
já entregue são registradas como revisões, nunca como reescritas silenciosas. Acima das
funcionalidades, iniciativas e um roadmap conectam produto, marketing, jurídico e operação.

Aqui o fluxo roda em GitHub Issues e Projects; ele se traduz diretamente para Jira e Confluence.

## Requisitos ligados aos testes

Todo requisito funcional termina como critérios de aceite no seu documento de domínio, e todo
teste que prova um deles **o cita pelo id**. Um **espelho da especificação**, gerado
automaticamente, coloca cada critério, citado da especificação, ao lado dos testes que o provam.

```mermaid
flowchart LR
  AC["&nbsp;&nbsp;Critério AC3 na especificação&nbsp;&nbsp;"] --> T["&nbsp;&nbsp;Título do teste cita AC3&nbsp;&nbsp;"]
  T --> SM["&nbsp;&nbsp;Espelho da especificação&nbsp;&nbsp;"]
  SM --> CK{"&nbsp;&nbsp;Tudo provado?&nbsp;&nbsp;"}
  CK -->|não| F["&nbsp;&nbsp;CI falha&nbsp;&nbsp;"]
```

| Escopo do piloto (atual) | |
|---|---|
| Critérios de aceite e jornadas no escopo | 424 |
| Provados por um teste que os cita | 388 (92%) |
| Documentos de domínio totalmente travados no CI | 4 de 9 |
| Arquivos de teste lidos | 665 |

O build quebra quando um critério fica sem prova, e a parte da especificação sob essa regra só
cresce. A correção de um bug vem com o teste que o reproduz.

## Requisitos não funcionais com número

Requisitos não funcionais são escritos como **cenários de atributo de qualidade**, ligados ao
requisito funcional que qualificam: *quando [estímulo] ocorre, sob [condição], o sistema deve
[resposta] dentro de [medida]*. Todo número tem fonte (uma linha de base medida, uma expectativa
de lançamento ou uma meta confirmada); um número sem fonte continua como dúvida em aberto.

Eles são de dois tipos, cada um com seu verificador:

| Tipo | Exemplos | Verificado por |
|---|---|---|
| De execução | Latência, disponibilidade, escala durante uma campanha | Uma métrica e um alerta |
| De desenvolvimento | Fronteiras entre módulos, dono único de cada regra, troca de fornecedor | Uma regra executável no CI (regras de fronteira no lint, testes de arquitetura) |

Exemplo: *quando for preciso trocar o provedor de cobrança, a troca mexe num único módulo
adaptador e em nenhum consumidor*, verificado por uma regra de lint na fronteira de cobrança.
Como a regra e a decisão andam juntas, mudar o requisito obriga a mudar a regra no mesmo PR.

## Revisão por agentes independentes

Antes de abrir um PR, dois agentes revisores independentes verificam a mesma mudança contra os
critérios de aceite e as regras do repositório, sem ver o que o outro encontrou. Achados
bloqueantes são corrigidos antes do merge; o que os agentes não resolvem vai para uma pessoa.

## Medindo o processo

O processo é medido como o produto. Quatro contagens decidem para onde vai o próximo esforço de
melhoria do processo:

1. **Escapes:** defeitos encontrados depois do merge, cada um ligado ao PR de onde escapou.
2. **Achados bloqueantes por PR.**
3. **Paradas:** trabalho que um agente interrompeu em vez de adivinhar, com o motivo.
4. **Falhas de promoção por causa.**

Cada PR também registra o tamanho da issue que implementa, para que os dados mostrem se issues
maiores trazem mais defeitos antes de um limite de tamanho virar regra.
