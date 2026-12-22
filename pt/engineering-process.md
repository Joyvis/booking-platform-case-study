# Processo de engenharia

[English](../engineering-process.md) · **Português** · [Voltar ao estudo de caso](README.md)

O produto é construído com agentes de IA trabalhando dentro de um processo de desenvolvimento
guiado por especificação (SDD). Os agentes escrevem a maior parte do código; o processo decide o
que eles constroem, prova que o que foi construído bate com a especificação e mede onde o
próprio processo falha.

## Da ideia à produção

```mermaid
flowchart LR
  I[Ideia] --> D[Documento de domínio<br/>requisitos, modelo,<br/>critérios de aceite]
  D --> Q[Dúvidas<br/>resolvidas como<br/>decisões registradas]
  Q --> B[Quebra em issues<br/>dimensionadas, com dependências]
  B --> W[Agentes implementam em<br/>worktrees paralelas]
  W --> R[Duas revisões<br/>independentes por IA]
  R --> C{CI verde?}
  C -->|sim| M[Merge]
  C -->|não| W
  M --> P[Promoção para produção]
```

Cada etapa é uma skill reutilizável de agente, com entrada e saída definidas:

| Etapa | Skill | O que faz |
|---|---|---|
| 1 | Documento de domínio | Transforma a descrição de uma funcionalidade numa especificação inicial, explora o código atrás dos pontos afetados e leva toda ambiguidade para as Dúvidas |
| 2 | Resolver lacunas | Entrevista o dono do produto, um tema por vez; cada resposta vira uma Decisão numerada |
| 3 | Criar issues | Transforma a quebra em issues dimensionadas no GitHub, com critérios de aceite, dependências e comandos de verificação |
| 4 | Implementar issue | Cria a branch, implementa conforme os critérios de aceite, roda a verificação e abre um PR que liga cada critério ao que o atende |
| 5 | Revisar documento | Registra uma mudança em comportamento já entregue como revisão numerada, nunca como reescrita silenciosa |
| 6 | Implementar funcionalidade | Conduz um marco inteiro: até 3 issues em worktrees paralelas, merge só com checks verdes, e para diante de lacunas na especificação em vez de adivinhar |
| — | Triagem de bug | Confirma o bug no código, classifica (código contraria a especificação, lacuna na especificação, defeito puro) e leva para a especificação antes de qualquer correção |
| — | Iniciativa, roadmap | A camada acima das funcionalidades: ideias que envolvem produto, marketing, jurídico e operação, com sinais de sucesso |

Aqui o fluxo roda em GitHub Issues e Projects; ele se traduz diretamente para Jira e Confluence.

## Requisitos ligados aos testes

Todo requisito funcional termina como critérios de aceite no seu documento de domínio, e todo
teste que prova um deles **o cita pelo id**. Um **espelho da especificação**, gerado
automaticamente, coloca cada critério, citado da especificação, ao lado dos testes que o provam.

```mermaid
flowchart LR
  AC["Critério de aceite<br/>AC3: um agendamento cancelado antes<br/>do horário do lembrete nunca o dispara"] --> T["O teste o cita<br/>it('ignora agendamentos cancelados (AC3)')"]
  T --> SM[Espelho da especificação<br/>página gerada]
  SM --> CK{Todo critério<br/>provado?}
  CK -->|não| F[Hook de commit e CI falham]
```

| Escopo do piloto (atual) | |
|---|---|
| Critérios de aceite e jornadas no escopo | 424 |
| Provados por um teste que os cita | 388 (92%) |
| Documentos de domínio totalmente travados no CI | 4 de 9 |
| Arquivos de teste lidos | 665 |

- Um teste que cita um id inexistente na especificação quebra o build.
- Num documento travado, um critério sem prova quebra o build. Os documentos ainda não travados
  ficam numa lista que só pode diminuir.
- Jornadas end-to-end só contam quando provadas na camada que a especificação declara (jornadas
  de navegador no Playwright, jornadas de API nos testes end-to-end do backend).
- A correção de um bug nomeia o teste que o reproduz, e o PR mostra esse teste vermelho no código
  antigo e verde na correção.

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

Antes de abrir um PR, dois agentes revisores rodando em modelos diferentes revisam o mesmo diff
em paralelo, sem ver o que o outro encontrou. Cada um verifica os critérios de aceite e as regras
do repositório e classifica cada achado como **bloqueante** ou **não bloqueante**. Os achados
bloqueantes são corrigidos e as duas revisões rodam de novo, até 3 vezes antes de escalar para
uma pessoa. Os não bloqueantes ficam registrados no PR e nunca travam o merge.

## Medindo o processo

O processo é medido como o produto. Quatro contagens decidem para onde vai o próximo esforço de
melhoria do processo:

1. **Escapes:** defeitos encontrados depois do merge, cada um ligado ao PR de onde escapou.
2. **Achados bloqueantes por PR.**
3. **Paradas:** trabalho que um agente interrompeu em vez de adivinhar, com o motivo.
4. **Falhas de promoção por causa.**

Cada PR também registra o tamanho da issue que implementa, para que os dados mostrem se issues
maiores trazem mais defeitos antes de um limite de tamanho virar regra.
