# Plataforma de agendamento e vendas para negócios de serviços

[English](../README.md) · **Português**

Estudo de caso de um SaaS multi-tenant para negócios que trabalham com hora marcada (barbearias,
estúdios de beleza, clínicas), desenhado, construído e operado de ponta a ponta por um único
engenheiro trabalhando com agentes de IA. O código-fonte é privado; este repositório mostra o que
foi construído, como e quais resultados trouxe.

## O problema

Pequenos negócios de serviços funcionam no WhatsApp e em planilhas. O dono confirma cada
horário na mão, corre atrás do cliente que esquece e perde receita com faltas. Estoque, pacotes
e assinaturas ficam no caderno, e ninguém sabe ao certo o que o cliente já pagou.

## A solução

Uma plataforma com duas faces:

- **Uma página pública de agendamento por negócio.** O cliente vê serviços, preços e a agenda
  real, e agenda, remarca ou cancela sozinho.
- **Um painel para o dono e a equipe.** Agenda, vendas e checkout, combos, pacotes e
  assinaturas, políticas de pagamento, estoque atualizado pelas vendas concluídas, e confirmações
  e lembretes automáticos pelo WhatsApp.

## Resultados

No piloto com negócios de hora marcada:

| | |
|---|---|
| Faltas | **20% a menos** |
| Tempo do dono com planilhas e WhatsApp | **cerca de 12 horas por semana economizadas** |

## Escala do sistema

| | |
|---|---|
| Contextos delimitados (módulos de domínio) | 13, mais o núcleo compartilhado e 3 em estruturação |
| Endpoints da API HTTP | 129, com contrato gerado a partir do código (OpenAPI) |
| Código do backend | ~49 mil linhas de TypeScript, 66 migrações de banco |
| Testes | 530+ arquivos de teste (unitários, de integração e de componentes), 52 suítes end-to-end |
| Histórico | 1.080+ commits, 930+ issues e pull requests |

## Como é construído

- **Arquitetura:** domain-driven design com contextos delimitados explícitos e um mapa de
  contextos, CQRS, integração entre contextos por eventos e um contrato de API que o frontend
  consome como tipos gerados. → [architecture.md](architecture.md)
- **Processo de engenharia:** desenvolvimento guiado por especificação com agentes de IA. Toda
  funcionalidade começa como um documento de domínio, as dúvidas viram decisões registradas e só
  então ela é dividida em issues que os agentes implementam em paralelo, com merge apenas quando
  os checks passam. Cada critério de aceite é ligado aos testes que o provam (388 de 424 hoje), e
  os requisitos não funcionais são verificados por métricas ou por regras executáveis no CI.
  → [engineering-process.md](engineering-process.md)
- **Dados e métricas:** uma única definição por métrica, para a plataforma e para cada negócio,
  uma métrica principal de agendamentos concluídos por semana, funcionalidades lançadas como
  hipóteses com sinais de sucesso e limites para ajustar ou parar, linha de base antes da mudança
  e revisões semanais, mensais e trimestrais. → [data-and-metrics.md](data-and-metrics.md)
- **Operação:** deploy em containers com CI/CD e promoção entre ambientes, traces e métricas com
  OpenTelemetry no Grafana, analytics de produto e backups com restauração ensaiada.
  → [operations.md](operations.md)

## Stack

TypeScript · NestJS · MikroORM · PostgreSQL · Next.js · React · TanStack Query · Playwright ·
Vitest · Stripe · WhatsApp Business Platform · OpenTelemetry · Grafana · PostHog · Docker ·
Caddy · GitHub Actions

## Sobre

Construído por [Joyvis Santana](https://www.linkedin.com/in/joyvis), engenheiro de software
sênior. Perguntas sobre o desenho são bem-vindas: abra uma issue ou fale comigo pelo LinkedIn.
