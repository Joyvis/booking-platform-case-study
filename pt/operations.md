# Operação

[English](../operations.md) · **Português** · [Voltar ao estudo de caso](README.md)

Dimensionada para o estágio do negócio: um servidor de produção de tamanho fixo, que não gera
conta-surpresa, com pipeline de entrega, observabilidade e recuperação de um sistema maior.

## Produção

```mermaid
flowchart LR
  U["&nbsp;&nbsp;Usuários&nbsp;&nbsp;"] --> CF["&nbsp;&nbsp;Cloudflare&nbsp;&nbsp;"]
  CF --> CA["&nbsp;&nbsp;Caddy&nbsp;&nbsp;"]
  subgraph Host["&nbsp;&nbsp;Servidor de tamanho fixo&nbsp;&nbsp;"]
    CA --> FE["&nbsp;&nbsp;Frontend&nbsp;&nbsp;"]
    CA --> BE["&nbsp;&nbsp;API do backend&nbsp;&nbsp;"]
    BE --> DB[(PostgreSQL)]
    AL["&nbsp;&nbsp;Grafana Alloy&nbsp;&nbsp;"]
  end
  BE -.->|telemetria| AL
  AL -.-> GR["&nbsp;&nbsp;Grafana&nbsp;&nbsp;"]
  FE -.->|RUM| GR
  FE -.->|analytics| PH["&nbsp;&nbsp;PostHog&nbsp;&nbsp;"]
  DB -->|dump diário| S3[(Backups)]
```

- **Tamanho fixo de propósito.** Sem escalonamento automático: ataques de volume param na borda,
  e limites por IP protegem a API, com limites mais rígidos nos endpoints públicos. Um pico de
  tráfego não vira pico de custo.
- **Falha fechada na inicialização.** O backend se recusa a subir sem os segredos de segurança,
  ou com um valor provisório ou um provedor de pagamento de teste configurado em produção.

## Do commit à produção

```mermaid
flowchart TB
  PR["&nbsp;&nbsp;Pull request&nbsp;&nbsp;"] --> CI["&nbsp;&nbsp;Verificações de CI&nbsp;&nbsp;"]
  CI --> MG["&nbsp;&nbsp;Merge na main&nbsp;&nbsp;"]
  MG --> IMG["&nbsp;&nbsp;Imagem por commit&nbsp;&nbsp;"]
  IMG --> PRO["&nbsp;&nbsp;Promoção de um par frontend + backend&nbsp;&nbsp;"]
  PRO --> J{"&nbsp;&nbsp;Suítes completas e jornadas no navegador&nbsp;&nbsp;"}
  J -->|verde| DEP["&nbsp;&nbsp;Deploy pelo SHA do commit&nbsp;&nbsp;"]
  J -->|vermelho| EV["&nbsp;&nbsp;Evidências da falha salvas&nbsp;&nbsp;"]
```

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
