# Referência: EventBridge

## Os Event Buses

### IS-GlobalEvents-default

**Para que serve:** canal de *saída* da solução. Quando o scheduler executa uma ação (para ou liga uma instância), publica um evento neste bus com o resultado.

**Quem publica:** `schedulingRequestHandlerLambda` e `ResizeRequestHandlerLambda` via `events:PutEvents`

**Quem consome:** qualquer sistema externo que queira reagir a eventos de scheduling (ex: sistema de billing, auditoria, notificações customizadas)

**Por que existe:** desacopla a execução do scheduling da reação aos resultados. A Lambda de scheduling não precisa saber quem quer ser notificado — ela simplesmente publica o evento e qualquer interessado pode assinar.

---

### default-RegistrationEvents

**Para que serve:** canal de *entrada* para registro de recursos. Recebe eventos de tagging que chegam do bus `default` e os distribui para a `ResourceRegistrationLambda`.

**Por que um bus separado:** isola o tráfego de registro do tráfego de scheduling. Em um modelo multi-conta, contas Spoke podem enviar eventos diretamente para este bus via policy cross-account, sem ter acesso ao bus `default` do Hub.

**Quem publica:** a regra `IS-Tagging-default-resource-tagging` no bus `default` encaminha eventos `aws.tag` para este bus usando a `IS-CreateRegionalEventRulesRole`

**Quem consome:** as regras `IS-TaggingEventsToLambda` e `IS-AsgTaggingEventsToLambda` neste bus, que invocam a `ResourceRegistrationLambda`

---

## As Regras EventBridge

### IS-SchedulerEventRule (Schedule)

**Tipo:** Cron-based schedule (`0/5 * * * ? *`)

**Target:** SchedulingOrchestratorLambda com payload `{"scheduled_action": "run_orchestrator"}`

**Por que existe:** é o "coração" da solução. Sem esta regra, o scheduler nunca executaria — as Lambdas existiriam mas nada as chamaria.

**Por que cron de 5 minutos:** o parâmetro `SchedulerFrequency` foi configurado como 5 minutos. Intervalos menores aumentam a responsividade (instâncias são paradas/ligadas mais perto do horário configurado) mas também aumentam o custo de execução Lambda.

**Por que o payload `run_orchestrator`:** a Lambda verifica esse campo para confirmar que foi chamada pelo EventBridge Scheduler (e não por outro trigger). É uma validação defensiva.

---

### IS-MetricsGathererEventRule (Schedule)

**Tipo:** Rate-based schedule (`rate(1 day)`)

**Target:** HeartbeatMetricsReporter

**Por que existe:** coleta métricas operacionais diárias — número de instâncias gerenciadas, configurações ativas. Essas métricas alimentam o CloudWatch Dashboard.

**Por que uma vez por dia:** métricas de tendência (quantas instâncias estão sendo gerenciadas hoje vs ontem) não precisam de granularidade de minutos.

---

### IS-TaggingEventsToLambda (Event Pattern)

**Bus:** default-RegistrationEvents

**Event Pattern:**
```json
{
  "source": ["aws.tag"],
  "detail": {
    "changed-tag-keys": ["Schedule"]
  }
}
```

**Target:** ResourceRegistrationLambda com DLQ na ResourceRegistrationDLQ

**Por que existe:** detecta automaticamente quando qualquer instância recebe ou perde a tag `Schedule`. Sem esta regra, seria necessário registrar manualmente cada instância no ResourceRegistry.

**Por que filtra `changed-tag-keys: ["Schedule"]`:** garante que apenas mudanças na tag relevante disparem a regra. Mudanças em outras tags (ex: `Name`, `Environment`) são ignoradas.

---

### IS-AsgTaggingEventsToLambda (Event Pattern)

**Bus:** default-RegistrationEvents

**Event Pattern:** captura eventos de CloudTrail para operações `CreateOrUpdateTags`, `DeleteTags` e `CreateAutoScalingGroup` em Auto Scaling Groups.

**Por que pattern diferente do anterior:** eventos de tagging de ASG chegam via CloudTrail (`detail-type: "AWS API Call via CloudTrail"`) enquanto eventos de tagging de EC2/RDS chegam como eventos nativos do serviço `aws.tag`. São dois sistemas de eventos distintos na AWS.

---

## A cadeia de roteamento de eventos de tagging

O caminho completo de um evento de tagging:

```
1. Usuário adiciona tag Schedule=stopped na instância EC2
        │
        ▼
2. AWS gera evento no bus default:
   source: "aws.tag"
   detail-type: "Tag Change on Resource"
   detail.changed-tag-keys: ["Schedule"]
        │
        ▼
3. Regra IS-Tagging-default-resource-tagging (bus: default)
   → encaminha para bus default-RegistrationEvents
   → usando IS-CreateRegionalEventRulesRole como RoleArn
        │
        ▼
4. Regra IS-TaggingEventsToLambda (bus: default-RegistrationEvents)
   → invoca ResourceRegistrationLambda
        │
        ▼
5. ResourceRegistrationLambda
   → registra instância no ResourceRegistry (DynamoDB)
        │
        ▼
6. No próximo ciclo de 5 min, SchedulingOrchestratorLambda
   → encontra a instância no ResourceRegistry
   → invoca schedulingRequestHandlerLambda
   → instância é parada
```

Este fluxo de 6 passos é por que há um atraso entre adicionar a tag e a instância ser parada — o registro acontece quase imediatamente, mas a ação de scheduling aguarda o próximo ciclo do EventBridge Scheduler.
