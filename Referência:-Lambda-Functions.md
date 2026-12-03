# Referência: Lambda Functions

Todas as 12 funções Lambda usam **Python 3.12**, arquitetura **x86_64** e são carregadas do mesmo pacote `.zip` hospedado pela AWS em:
```
s3://solutions-us-east-1/instance-scheduler-on-aws/v3.2.15/c250a3e6...zip
```

As variáveis de ambiente comuns a todas:
- `POWERTOOLS_SERVICE_NAME = instance-scheduler`
- `POWERTOOLS_LOG_LEVEL = INFO`
- `USER_AGENT_EXTRA = AwsSolution/SO0030/v3.2.15`

---

## Grupo 1 — Suporte e Métricas

### MetricsUuidGenerator

**O que faz:** gera um UUID único para identificar esta instalação do scheduler. Esse UUID é armazenado no SSM Parameter Store e usado pelas outras Lambdas para enviar métricas anônimas à AWS (opt-in para melhoria do produto).

**Por que existe:** sem um identificador único, a AWS não consegue diferenciar deployments distintos da solução nas métricas de uso.

**Quando executa:** uma única vez, durante a inicialização (Etapa 13).

**Handler:** `instance_scheduler.handler.metrics_uuid_custom_resource.lambda_handler`

**Role:** `IS-MetricsGeneratorRole`

**Por que essa role:** precisa apenas de permissão para escrever no SSM Parameter Store e no log group administrativo. Nada de DynamoDB, nada de EC2 — mínimo privilégio absoluto.

**Variáveis específicas:**
- `UUID_KEY`: caminho no SSM onde o UUID é armazenado (`/Solutions/instance-scheduler-on-aws/UUID/`)
- `STACK_ID`: identificador da stack para compor o ID do recurso físico no CloudFormation

---

### SnsLogForwarder

**O que faz:** recebe eventos do CloudWatch Logs (via Subscription Filter) e encaminha ao tópico SNS. Funciona como um "tradutor" — o CloudWatch Logs não publica diretamente no SNS, então esta Lambda faz a ponte.

**Por que existe:** separa a lógica de *detecção* de erros (CloudWatch Logs) da lógica de *notificação* (SNS). Se o destino das notificações mudar (ex: de SNS para Slack), apenas esta Lambda precisa ser alterada.

**Quando executa:** sempre que um log de ERROR ou WARNING é gerado em qualquer uma das Lambdas da solução.

**Handler:** `instance_scheduler.handler.log_forwarding.handle_log_event`

**Role:** `IS-SnsLogForwarderRole`

**Por que essa role:** precisa de `sns:Publish` no tópico de notificação, `kms:Decrypt` para descriptografar o tópico SNS criptografado, e permissão de logs para escrever seus próprios logs de execução.

**Variável específica:**
- `SNS_NOTIFICATION_TOPIC`: ARN do tópico SNS destino

---

### HeartbeatMetricsReporter

**O que faz:** coleta métricas operacionais diárias — número de instâncias gerenciadas, configurações ativas, status do scheduler — e as publica no CloudWatch e envia métricas anônimas à AWS.

**Por que existe:** fornece visibilidade de longo prazo sobre o uso da solução. Os widgets do dashboard de observabilidade dependem das métricas que esta Lambda publica no namespace `instance-scheduler-on-aws:InstanceScheduler`.

**Quando executa:** uma vez por dia, disparada pela regra EventBridge `IS-MetricsGathererEventRule`.

**Handler:** `instance_scheduler.handler.heartbeat_metrics_reporter.report_heartbeat_metric`

**Role:** `IS-MetricsGeneratorRole` (mesma do MetricsUuidGenerator — ambas são funções de métricas com permissões similares)

**Por que a mesma role:** ambas precisam das mesmas permissões básicas (logs, SSM, DynamoDB somente leitura, KMS). Reutilizar roles idênticas reduz a superfície de gerenciamento sem comprometer o princípio do mínimo privilégio.

**Variáveis específicas:**
- `CONFIG_TABLE`: lê schedules e configurações
- `REGISTRY_TABLE`: conta instâncias registradas
- `OPS_DASHBOARD_ENABLED`: controla se publica métricas no namespace customizado

---

## Grupo 2 — Registro de Recursos

### SpokeRegistrationHandler

**O que faz:** registra e desregistra contas Spoke no Hub. Quando uma conta Spoke é adicionada à solução, esta Lambda atualiza a ConfigTable e o ResourceRegistry para incluir os recursos dessa conta.

**Por que existe:** em um modelo Hub-and-Spoke, o Hub precisa saber quais contas gerenciar. Esta Lambda é o ponto de entrada para esse registro.

**Quando executa:** durante a inicialização e quando uma conta Spoke é adicionada ou removida.

**Handler:** `instance_scheduler.handler.spoke_registration.lambda_handler`

**Role:** `default-SpokeRegistrationHandler-Role`

**Por que essa role:** precisa de `sts:AssumeRole` para verificar que a conta Spoke confia no Hub, acesso de leitura/escrita no DynamoDB (Config + Registry), SSM para armazenar parâmetros de configuração e EventBridge para publicar eventos de registro.

---

### ResourceRegistrationCreateRegionalEventRulesLambda

**O que faz:** cria as regras EventBridge regionais que capturam eventos de tagging de instâncias. Para cada região configurada, cria uma regra no bus `default` que encaminha eventos `aws.tag` para o bus `default-RegistrationEvents`.

**Por que existe:** o EventBridge não permite criar regras em múltiplas regiões em um único comando. Esta Lambda automatiza a criação dessas regras em cada região configurada, garantindo que instâncias tagueadas em qualquer região sejam detectadas.

**Quando executa:** uma única vez, durante a inicialização (Etapa 13).

**Handler:** `instance_scheduler.handler.create_region_event_rules_handler.lambda_handler`

**Role:** `IS-CreateRegionalEventRulesRole`

**Por que essa role tem `events.amazonaws.com` na Trust Policy:** esta role é usada de duas formas. A Lambda a usa para criar/deletar regras EventBridge. E o EventBridge a usa como `RoleArn` para encaminhar eventos de um bus para outro — o que requer que o serviço `events.amazonaws.com` possa assumir a role.

**Variáveis específicas:**
- `TAGGING_EVENT_BUS_ARN`: ARN do bus `default-RegistrationEvents` para onde os eventos serão encaminhados
- `TAGGING_EVENT_RULE_ROLE_ARN`: ARN desta própria role (usado ao criar as regras)
- `EVENT_RULE_PREFIX`: prefixo dos nomes das regras criadas (`IS-Tagging-default`)

---

### ResourceRegistrationLambda

**O que faz:** processa eventos de tagging de instâncias. Quando uma instância EC2, RDS ou ASG recebe a tag `Schedule`, esta Lambda registra essa instância no ResourceRegistry. Quando a tag é removida, desregistra.

**Por que existe:** é o mecanismo que descobre automaticamente quais instâncias devem ser gerenciadas. Sem ela, seria necessário registrar manualmente cada instância no DynamoDB.

**Quando executa:** sempre que a tag `Schedule` é adicionada, modificada ou removida de qualquer instância na conta.

**Handler:** `instance_scheduler.handler.resource_registration_handler.lambda_handler`

**Role:** `default-ResourceRegistrationHandler-Role`

**Por que essa role precisa de `sts:AssumeRole`:** antes de registrar uma instância, a Lambda verifica na conta Spoke se a instância existe e obtém seus metadados. Para isso, precisa assumir a `default-Scheduler-Role` na conta destino.

**Por que concorrência 1 no template original:** evita race conditions ao escrever no DynamoDB. Se dois eventos de tagging chegarem simultaneamente para a mesma instância, execuções paralelas poderiam sobrescrever uma a outra. Com concorrência 1, as execuções são serializadas.

---

### RegionRegistrationCustomResourceLambda e RegionRegistrationWaitLambda

**O que fazem:** par de Lambdas que implementam o padrão onEvent/isComplete do CDK Custom Resources Provider. A primeira inicia o registro de uma região; a segunda verifica se o registro foi concluído.

**Por que existem:** o registro de regiões é assíncrono e pode levar vários minutos. A State Machine (Step Functions) faz polling da `RegionRegistrationWaitLambda` a cada 30 segundos até receber confirmação de conclusão.

**Handlers:**
- `instance_scheduler.handler.region_registration_events_handler.lambda_handler`
- `instance_scheduler.handler.region_registration_events_iscomplete_handler.lambda_handler`

---

## Grupo 3 — Agendamento

### MainLambda

**O que faz:** função multipropósito que serve como CLI da solução e como handler de CloudFormation Custom Resources. No contexto deste projeto, foi usada para popular a ConfigTable com os schedules padrão durante a inicialização.

**Handler:** `instance_scheduler.main.lambda_handler`

**Role:** `IS-MainLambdaRole`

**Por que essa role precisa de `sns:Publish`:** em caso de erro durante o setup inicial, a MainLambda notifica via SNS Topic.

---

### ResizeRequestHandlerLambda

**O que faz:** processa requisições de resize de EC2 da fila SQS. Quando uma instância não consegue iniciar por falta de capacidade do tipo solicitado (ICE — Insufficient Capacity Error), a `schedulingRequestHandlerLambda` coloca um pedido nessa fila. Esta Lambda tenta tipos alternativos de instância.

**Handler:** `instance_scheduler.handler.resize_handler.lambda_handler`

**Role:** `default-Ec2ResizeRequestHandler-Role`

**Por que essa role precisa de SQS:** é a única Lambda que consome a fila `Ec2ResizeRequestQueue`. As permissões SQS (ReceiveMessage, DeleteMessage, GetQueueAttributes) são necessárias para o Event Source Mapping funcionar.

---

### schedulingRequestHandlerLambda

**O que faz:** é o motor principal do agendamento. Para cada combinação de conta × região × serviço registrada no ResourceRegistry, esta Lambda:
1. Assume a `default-Scheduler-Role` na conta destino via STS
2. Lista instâncias com a tag `Schedule`
3. Consulta o schedule na ConfigTable
4. Verifica o estado anterior na StateTable
5. Decide se deve ligar, desligar ou não fazer nada
6. Executa a ação via API (ec2:StartInstances ou ec2:StopInstances)
7. Atualiza o estado na StateTable
8. Publica o resultado no EventBridge

**Handler:** `instance_scheduler.handler.scheduling_request.handle_scheduling_request`

**Role:** `default-SchedulingRequestHandler-Role`

**Por que essa role precisa de `cloudwatch:PutMetricData`:** publica métricas customizadas no namespace `instance-scheduler-on-aws:InstanceScheduler` — `ManagedInstances`, `RunningInstances`, `StoppedInstances`. Essas métricas alimentam os widgets do CloudWatch Dashboard.

**Por que precisa de acesso a 4 tabelas DynamoDB:** ConfigTable (schedules), StateTable (estados anteriores), ResourceRegistry (instâncias registradas) e MaintenanceWindowTable (janelas de manutenção SSM).

**Variáveis críticas:**
- `SCHEDULER_ROLE_NAME`: nome da role a ser assumida na conta destino
- `DEFAULT_TIMEZONE`: timezone usado quando o schedule não especifica um
- `ENABLE_OPS_MONITORING`: se `True`, publica métricas no CloudWatch
- `RESIZE_REQUEST_SQS_URL`: URL da fila para requisições de resize

---

### SchedulingOrchestratorLambda

**O que faz:** coordena o ciclo de agendamento. Lê o ResourceRegistry para obter todos os alvos registrados (account × região × serviço), pré-carrega schedules e períodos da ConfigTable, e invoca a `schedulingRequestHandlerLambda` de forma assíncrona para cada alvo.

**Por que existe como função separada:** separa *orquestração* de *execução*. O Orchestrator não sabe nada sobre EC2, RDS ou ASG — ele só sabe que precisa invocar o handler para cada alvo. Se um handler falhar, não afeta os outros. Se houver 100 contas gerenciadas, 100 invocações acontecem em paralelo.

**Handler:** `instance_scheduler.handler.scheduling_orchestrator.lambda_handler`

**Role:** `IS-SchedulingOrchestratorRole`

**Por que precisa de `lambda:InvokeFunction`:** invoca a `schedulingRequestHandlerLambda` de forma assíncrona para cada combinação account × região × serviço.

**Por que precisa de SSM:** o Orchestrator suporta que parâmetros como account IDs sejam armazenados no SSM Parameter Store e referenciados nos schedules como `{param: /IS/default/regions/account1}`.

**Variável crítica:**
- `SCHEDULING_REQUEST_HANDLER_NAME`: ARN da função handler a ser invocada. Se esse ARN estiver errado, o Orchestrator dispara mas nenhuma instância é agendada.
