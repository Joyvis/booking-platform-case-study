# Dados e métricas

[English](../data-and-metrics.md) · **Português** · [Voltar ao estudo de caso](README.md)

Toda decisão de produto, marketing e investimento é ligada a uma métrica e a uma meta, para que o
humor do momento nunca decida sozinho. Funcionalidades são tratadas como hipóteses: saem com um
sinal de sucesso e um prazo, e os dados decidem se continuam, mudam ou param.

## Uma definição por métrica

Um **dicionário de métricas** é o único lugar onde cada métrica do negócio é definida: id,
fórmula, nível e fonte dos dados. Dashboards, revisões e afirmações da landing page citam a
métrica pelo id e nunca repetem a fórmula. Uma métrica que ainda não consegue gerar dados fica
listada como "entra depois", nunca com uma fórmula vazia.

A maioria das métricas tem duas leituras, a da plataforma sobre os negócios e a de cada negócio
sobre os seus clientes:

| Métrica | Leitura da plataforma | Leitura do negócio |
|---|---|---|
| `active` | Negócios com um agendamento criado ou concluído na semana | Clientes com um agendamento criado ou concluído na semana |
| `retention` | % dos negócios ativos no mês passado que continuam ativos neste mês | % dos clientes que voltam dentro do intervalo natural de retorno de cada serviço |
| `activation` | O primeiro agendamento concluído do negócio com um cliente real | A primeira visita concluída do cliente |

**Métrica principal (north star):** agendamentos concluídos por semana. Ela mede o valor
entregue aos negócios e aos seus clientes, não cadastros ou visitas à página.

## Da ideia ao resultado medido

```mermaid
flowchart TB
  H["&nbsp;&nbsp;Hipótese com métrica e prazo&nbsp;&nbsp;"] --> S["&nbsp;&nbsp;Sinais de sucesso e limites&nbsp;&nbsp;"]
  S --> B["&nbsp;&nbsp;Linha de base antes da mudança&nbsp;&nbsp;"]
  B --> SH["&nbsp;&nbsp;Lançamento&nbsp;&nbsp;"]
  SH --> M["&nbsp;&nbsp;Medição: analytics e banco&nbsp;&nbsp;"]
  M --> R{"&nbsp;&nbsp;Revisão&nbsp;&nbsp;"}
  R -->|na meta| C["&nbsp;&nbsp;Continuar&nbsp;&nbsp;"]
  R -->|em parte| A["&nbsp;&nbsp;Ajustar&nbsp;&nbsp;"]
  R -->|fora da meta| X["&nbsp;&nbsp;Parar&nbsp;&nbsp;"]
```

- **Sinais de sucesso com números.** Cada iniciativa declara seu sinal principal, metas do funil,
  limites de segurança e uma regra para ajustar ou parar. Exemplo do plano de lançamento:
  conclusão de cadastro de pelo menos 80%, ativação de pelo menos 40% em 30 dias, e qualquer
  canal de aquisição com ativação abaixo de 20% é pausado até o funil ser corrigido.
- **Linha de base antes da mudança.** Nos pilotos, a linha de base é registrada antes de o produto
  entrar, para que o antes e depois possa ser provado. É assim que a queda de 20% nas faltas é
  medida.
- **Duas fontes da verdade.** Funis e comportamento vêm do analytics de produto (PostHog, com
  marcação de campanha por canal); verdades do backend, como cadastros, ativações e agendamentos
  concluídos, vêm de contagens no banco.
- **Dado que falta é dito, nunca preenchido.** Uma estimativa nunca aparece como dado; quando uma
  estimativa é útil, ela é identificada como tal, com a sua base.

## Ritmo de operação

| Cadência | Entrega | Pode levar a |
|---|---|---|
| Semanal | Dashboard atualizado: 3 destaques, 1 alerta, 1 recomendação | Pequenas correções de rota |
| Mensal | Relatório de concorrentes e revisão de cada entrega contra a sua hipótese | Continuar, ajustar ou parar; reordenar o roadmap |
| Trimestral | Revisão da estratégia: onde dobrar a aposta, onde parar | Revisão da estratégia |

Toda recomendação tem cinco partes: a decisão proposta, os dados que a sustentam com fonte e data,
as alternativas consideradas, o custo de errar e como reverter, e a métrica de sucesso com o seu
prazo. Decisões tomadas por intuição são permitidas, e registradas como hipóteses que a próxima
revisão verifica.
