# Observabilidade

## Como saber se o scheduler está funcionando sem olhar instância por instância

A solução oferece 4 camadas de observabilidade. Em ordem de reatividade (mais rápida primeiro):

---

## 1. Alertas SNS — reatividade imediata

**Como funciona:** os Subscription Filters nos log groups monitoram continuamente logs de ERROR e WARNING. Quando detectam um, invocam a `SnsLogForwarder`, que publica no tópico SNS, que envia e-mail imediatamente.

**O que monitorar:** qualquer `AccessDeniedException` indica uma permissão IAM faltando. Qualquer `ImportModuleError` indica problema de arquitetura (`arm64` vs `x86_64`). Qualquer `ResourceNotFoundException` indica um recurso criado com nome diferente do esperado.

**Como configurar:** adicione assinaturas adicionais ao tópico SNS — Slack via Lambda, PagerDuty, Microsoft Teams via webhook. O tópico é o ponto central de notificação.

---

## 2. CloudWatch Dashboard — visão operacional

**Caminho:** CloudWatch → Dashboards → `instance-scheduler-on-aws-default-Operational-Insights-Dashboard`

**O que cada widget mostra:**

**Controlled EC2 Instances:** quantas instâncias EC2 estão sendo gerenciadas pelo scheduler neste momento. Um número zerado quando você espera instâncias gerenciadas indica que o ResourceRegistry está vazio ou que nenhuma instância tem a tag `Schedule`.

**EC2 Hours Saved:** horas totais economizadas multiplicando `StoppedInstances × 5 minutos` ao longo do período selecionado. Essa métrica é o indicador de ROI da solução — converta em dinheiro multiplicando pelo custo horário do tipo de instância.

**Lambda Errors:** erros nas Lambdas de scheduling. Um pico aqui significa que alguma execução falhou — verifique os logs para o motivo.

**Lambda Duration:** tempo de execução das Lambdas. Se a duração do `schedulingRequestHandlerLambda` se aproxima de 300 segundos (timeout), a função está processando muitas instâncias por ciclo — considere aumentar a memória ou reduzir o intervalo de scheduling.

---

## 3. Logs Insights Queries — análise histórica

**Caminho:** CloudWatch → Logs → Log Analytics → Saved queries

### Query 1: Histórico de scheduling decisions

```
fields @timestamp, resource, decision, reason, action_taken, action_info
| filter log_type = 'scheduling_result'
| filter action_taken in ['Started', 'Stopped', 'Hibernated', 'Configured', 'Error', 'None']
| sort @timestamp desc
```

**Quando usar:** para saber exatamente o que o scheduler fez com cada instância. O campo `reason` explica por que a decisão foi tomada (ex: `"State transition from unknown to ScheduleState.RUNNING"`). O campo `action_taken` mostra a ação efetiva (`Started`, `Stopped`, `None`).

### Query 2: Eventos de registro de recursos

```
fields @timestamp, message
| filter context = "registration"
| sort @timestamp desc
```

**Quando usar:** para verificar se instâncias estão sendo detectadas corretamente quando recebem a tag `Schedule`. Se uma instância não está sendo agendada, comece aqui — verifique se ela foi registrada.

### Query 3: Erros e warnings

```
fields @timestamp, message
| filter level in ['WARN', 'ERROR', 'CRITICAL']
| sort @timestamp desc
```

**Quando usar:** diagnóstico geral. Esta query combina ambos os log groups e retorna todos os problemas em ordem cronológica inversa.

---

## 4. Logs estruturados em JSON — debugging profundo

Todos os logs são emitidos em formato JSON graças ao `aws-lambda-powertools`. Isso permite queries muito precisas no Logs Insights.

**Campos disponíveis em todos os logs:**
- `level`: INFO, WARNING, ERROR
- `function_name`: nome da Lambda
- `cold_start`: se foi uma cold start
- `xray_trace_id`: ID para correlacionar com X-Ray

**Campos específicos de scheduling result:**
- `log_type`: `"scheduling_result"` para filtrar apenas decisões de scheduling
- `resource`: ARN da instância avaliada
- `schedule`: nome do schedule aplicado
- `instance_type`: tipo da instância (ex: `t3.micro`)
- `decision`: decisão tomada (`Start`, `Stop`, `None`)
- `reason`: justificativa da decisão
- `action_taken`: ação executada (`Started`, `Stopped`, `None`)
- `action_info`: informações adicionais
- `error_code` e `error_message`: detalhes do erro se houver

**Exemplo de query avançada** — listar apenas instâncias que foram paradas nas últimas 24h:
```
fields @timestamp, resource, instance_type, schedule
| filter log_type = 'scheduling_result'
| filter action_taken = 'Stopped'
| sort @timestamp desc
```
