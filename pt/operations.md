# Operação

[English](../operations.md) · **Português** · [Voltar ao estudo de caso](README.md)

Dimensionada para o estágio do negócio: um servidor de produção de tamanho fixo, que não gera
conta-surpresa, com pipeline de entrega, observabilidade e recuperação de um sistema maior.

## Produção

<p align="center"><img src="../diagrams/operations-1-pt.png" alt="Diagrama: Produção" width="760"></p>

- **Tamanho fixo de propósito.** Sem escalonamento automático: ataques de volume param na borda,
  e limites por IP protegem a API, com limites mais rígidos nos endpoints públicos. Um pico de
  tráfego não vira pico de custo.
- **Falha fechada na inicialização.** O backend se recusa a subir sem os segredos de segurança,
  ou com um valor provisório ou um provedor de pagamento de teste configurado em produção.

## Do commit à produção

<p align="center"><img src="../diagrams/operations-2-pt.png" alt="Diagrama: Do commit à produção" width="360"></p>

**Todo pull request** roda lint, o build, os testes afetados pela mudança, a verificação do
contrato da API e o espelho da especificação, entre outras verificações.

**A promoção** pega um par específico de commits do frontend e do backend, sobe o sistema a partir
dessas imagens exatas e roda as suítes do frontend, do backend e da API, além das jornadas no
navegador, antes de qualquer coisa chegar à produção. O deploy é feito pelo SHA do commit, nunca
por "latest".

**Migrações seguras para rollback.** Um rollback volta a imagem anterior e nunca desfaz uma
migração, então toda migração precisa manter a imagem anterior funcionando: adicionar antes de
usar, parar de usar antes de remover, nunca renomear no lugar.

## Observabilidade

- **Backend:** traces e métricas com OpenTelemetry (instrumentação de HTTP, Express e
  PostgreSQL), enviados pelo Grafana Alloy.
- **Frontend:** monitoramento de usuários reais com Grafana Faro e analytics de produto com
  PostHog.
- **Alertas:** poucos e acionáveis — custo acima do orçamento, pico de erros, health check
  falhando.

## Backup e recuperação

- Um dump diário do banco vai direto para o armazenamento de objetos, gravado por uma credencial
  que pode escrever backups, mas não pode ler nem listar. Um snapshot diário do servidor é a
  segunda camada.
- **A restauração é ensaiada**, não suposta: um script restaura um dump num banco descartável e o
  verifica.
- O agendamento do backup vive no repositório; cada deploy o recoloca exatamente como está
  escrito.

## Runbooks

Procedimentos escritos para backup e restauração, deploy do frontend, ensaios de migração e
entrada de um novo negócio, incluindo um modelo de dados validado para importar os serviços, a
equipe e a agenda de um estabelecimento.
