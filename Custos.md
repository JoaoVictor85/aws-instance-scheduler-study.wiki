# Custos

## Quanto custa manter o próprio scheduler vs quanto ele economiza

---

## Custo da infraestrutura do scheduler

Os custos abaixo são estimados para a configuração deste projeto (us-east-1, namespace default, frequência de 5 minutos, single account).

### AWS Lambda

O EventBridge dispara o `SchedulingOrchestratorLambda` a cada 5 minutos:
- 288 invocações/dia × 30 dias = **8.640 invocações/mês**
- Para cada invocação do Orchestrator, uma invocação do `schedulingRequestHandlerLambda`
- Total: ~17.280 invocações/mês

O primeiro **1 milhão de invocações por mês é gratuito** (free tier permanente). Este projeto fica inteiramente no free tier para invocações.

Para duração: cada execução dura ~700ms a 2.000ms. Considerando 512 MB de memória e 2s de duração média:
- 17.280 × 2s × 0,5 GB = 17.280 GB-segundos/mês
- O free tier cobre 400.000 GB-segundos/mês
- **Custo de duração: ~$0,00** (dentro do free tier)

### KMS

- 1 chave CMK: **$1,00/mês**
- Chamadas de API: $0,03 por 10.000 chamadas. Estimativa de ~50.000 chamadas/mês = **$0,15/mês**

**Total KMS: ~$1,15/mês**

### DynamoDB

Billing PAY_PER_REQUEST. Estimativa para single account:
- ~288 leituras/dia na ConfigTable (1 por ciclo do Orchestrator)
- ~288 leituras/dia na ResourceRegistry
- ~288 escrita/leitura na StateTable (por instância gerenciada)
- O free tier permanente cobre 25 GB de armazenamento e 2,5 milhões de leituras/mês

**Custo DynamoDB: ~$0,00** (dentro do free tier para volumes baixos)

### CloudWatch

- Logs ingeridos: ~1 MB/dia × 30 = 30 MB/mês. Primeiros 5 GB/mês gratuitos. **$0,00**
- Métricas customizadas: 5 métricas × $0,30/mês = **$1,50/mês**
- Dashboard: **$3,00/mês** (1 dashboard × $3,00)

**Total CloudWatch: ~$4,50/mês**

### EventBridge Scheduler

- 288 invocações/dia × 30 = 8.640 schedules executados/mês
- Primeiras 14 milhões de invocações/mês gratuitas
- **Custo: $0,00**

---

## Custo total mensal do scheduler: ~$5,65/mês

---

## Quanto o scheduler economiza

### Exemplo: equipe de desenvolvimento com 5 instâncias t3.medium

**Sem o scheduler:**
- 5 × t3.medium (us-east-1) × $0,0416/hora × 730 horas/mês = **$151,84/mês**

**Com o scheduler** (ligadas seg-sex 8h às 19h = 55h/semana = 238h/mês):
- 5 × $0,0416/hora × 238 horas/mês = **$49,51/mês**

**Economia: $102,33/mês**

**ROI:** o scheduler custa $5,65/mês e economiza $102,33/mês = **ROI de 18x**

---

### Exemplo: ambiente de homologação com 10 instâncias diversas

**Sem o scheduler:**
- Custo mensal estimado: ~$400/mês

**Com o scheduler** (ligadas apenas durante janelas de QA — 20h/semana):
- Redução de ~88% do tempo ligado
- Economia estimada: ~$352/mês

---

## Quando o scheduler não compensa

O scheduler não faz sentido para:

**Instâncias de produção 24/7** — se a instância precisa estar sempre disponível, não há horário ocioso para economizar.

**Instâncias com workloads de longa duração** — se um job demora 20 horas para rodar, parar a instância no meio do trabalho causaria mais prejuízo do que economia.

**Reserved Instances ou Savings Plans** — se você já pagou antecipadamente pela capacidade via RI/SP, parar a instância não reduz o custo — você já pagou independente de usar ou não.

---

## Calculadora rápida

Para estimar sua economia:

```
Horas/mês sem scheduler = 730
Horas/mês com scheduler = dias_uteis_mes × horas_por_dia

Economia_percentual = 1 - (horas_com_scheduler / 730)

Economia_mensal = custo_atual × Economia_percentual - $5,65
```
