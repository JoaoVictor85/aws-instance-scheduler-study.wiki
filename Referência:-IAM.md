# Referência: IAM

## O princípio por trás de todas as decisões IAM

Cada role foi criada com o menor conjunto de permissões necessárias para a função específica da Lambda que a usa. Nenhuma Lambda tem acesso a serviços que não usa, e nenhuma tem permissão de administrador.

---

## Por que vincular uma policy a uma role?

A pergunta correta não é "por que a role X tem a policy Y?" mas sim: **"o que a Lambda precisa fazer para cumprir sua função, e quais permissões mínimas habilitam isso?"**

Exemplo prático — `schedulingRequestHandlerLambda` precisa:
1. Buscar schedules → `dynamodb:Query` na ConfigTable
2. Verificar estado anterior → `dynamodb:GetItem` na StateTable
3. Parar/ligar instâncias → `ec2:StopInstances` / `ec2:StartInstances`
4. Publicar resultado → `events:PutEvents` no GlobalEvents bus
5. Registrar logs → `logs:PutLogEvents` no SchedulingLogs

Cada permissão existe porque sem ela, a Lambda simplesmente não consegue executar sua função. Não há permissões "preventivas" ou "por via das dúvidas".

---

## As 13 Roles e suas justificativas

### IS-MetricsGeneratorRole

**Usada por:** MetricsUuidGenerator e HeartbeatMetricsReporter

**Policies e por quê:**
- `xray:PutTraceSegments/PutTelemetryRecords` → X-Ray tracing para debugging de performance
- `logs:CreateLogStream/PutLogEvents` no AdministrationLogs → escrever logs de execução
- `ssm:GetParameter*` no path `/Solutions/instance-scheduler-on-aws/UUID/*` → ler o UUID gerado anteriormente

**Por que as duas Lambdas compartilham a mesma role:** ambas têm exatamente as mesmas necessidades de permissão. Criar roles duplicadas aumentaria a superfície de gerenciamento sem benefício de segurança.

---

### IS-SnsLogForwarderRole

**Usada por:** SnsLogForwarder

**Policies e por quê:**
- `logs:CreateLogGroup/CreateLogStream/PutLogEvents` em `/aws/lambda/*` → escrever seus próprios logs de execução (usa o log group padrão do Lambda)
- `xray:PutTraceSegments/PutTelemetryRecords` → tracing
- `sns:Publish` no InstanceSchedulerSnsTopic → publicar notificações de erro
- `kms:Decrypt/GenerateDataKey*` na CMK → o tópico SNS é criptografado com KMS; para publicar, a Lambda precisa descriptografar/recriptografar

**Por que KMS aqui:** qualquer serviço que escreve em um recurso criptografado com CMK precisa de `kms:GenerateDataKey` para criptografar os dados. Qualquer serviço que lê precisa de `kms:Decrypt`. O SNS usa envelope encryption — o SDK gera uma chave de dados, criptografa com a CMK, e usa a chave de dados para criptografar a mensagem.

---

### default-SpokeRegistrationHandler-Role

**Usada por:** SpokeRegistrationHandler

**Policies e por quê:**
- `sts:AssumeRole` nas roles `default-SpokeRegistrationUpdateSSMParamRole` e `default-Scheduler-Role` → para verificar contas Spoke e acessar recursos delas
- `ssm:GetParametersByPath/PutParameter/DeleteParameter` em `/IS/default/regions/*` → manter o registro de regiões gerenciadas no SSM
- `kms:Decrypt/Encrypt/GenerateDataKey*` → acessar dados criptografados no DynamoDB
- `dynamodb:*` em ConfigTable e ResourceRegistry → ler configurações e manter o inventário de recursos
- `events:PutEvents` no GlobalEvents bus → publicar eventos de registro

---

### IS-CreateRegionalEventRulesRole

**Usada por:** ResourceRegistrationCreateRegionalEventRulesLambda (e pelo EventBridge)

**Trust Policy especial:** permite tanto `lambda.amazonaws.com` quanto `events.amazonaws.com`. O EventBridge usa esta role como `RoleArn` ao encaminhar eventos do bus `default` para o bus `default-RegistrationEvents`.

**Policies e por quê:**
- `events:PutRule/PutTargets/DeleteRule/RemoveTargets/DescribeRule/ListRules` em `*` → criar e gerenciar regras de tagging em múltiplas regiões
- `events:CreateEventBus/DeleteEventBus` para buses `IS-LocalEvents-*` → criar o bus local em cada região
- `iam:PassRole` em si mesma → ao criar uma regra EventBridge com `RoleArn`, a Lambda precisa de `PassRole` para "passar" a própria role para o EventBridge
- `events:PutEvents` no `default-RegistrationEvents` → esta permissão é usada pelo EventBridge quando ele assume esta role para encaminhar eventos

---

### default-ResourceRegistrationHandler-Role

**Usada por:** ResourceRegistrationLambda

**Policies e por quê:**
- `sts:AssumeRole` na `default-Scheduler-Role` → para verificar metadados da instância na conta onde ela existe
- `dynamodb:BatchGetItem/Query/GetItem/Scan/PutItem/UpdateItem/DeleteItem/DescribeTable` em ResourceRegistry e ConfigTable → registrar/desregistrar instâncias e verificar configurações
- `kms:Decrypt/DescribeKey/Encrypt/ReEncrypt*/GenerateDataKey*` → acessar tabelas DynamoDB criptografadas
- `events:PutEvents` no GlobalEvents bus → publicar eventos de registro
- `logs:CreateLogStream/PutLogEvents` no AdministrationLogs → logs de execução

**Por que `PutItem` é crítico:** sem essa permissão, a Lambda executa, recebe o evento de tagging, identifica a instância — mas falha ao tentar registrá-la no ResourceRegistry. Foi exatamente o erro `AccessDeniedException: not authorized to perform: dynamodb:PutItem` que bloqueou o funcionamento do scheduler durante o troubleshooting.

---

### default-InvokeHubFunctionRemoteRole

**Usada por:** RegionRegistrationCustomResourceLambda

**Policies e por quê:**
- `lambda:InvokeFunction` na SpokeRegistrationHandler → invocar a função de registro para processar a região
- `ssm:GetParametersByPath/GetParameters/GetParameter/DescribeParameters/PutParameter/DeleteParameter` → verificar e manter parâmetros de configuração de regiões

---

### IS-RegionRegistrationWaitRole

**Usada por:** RegionRegistrationWaitLambda

**Policies e por quê:**
- `ssm:*` em parâmetros de regiões → verificar se o registro foi concluído consultando o SSM
- `logs:CreateLogStream/PutLogEvents` → logs de execução

---

### IS-MainLambdaRole

**Usada por:** MainLambda

**Policies e por quê:**
- `dynamodb:*` em ConfigTable → criar/atualizar/deletar schedules e períodos
- `kms:Decrypt/Encrypt/GenerateDataKey*` → acessar ConfigTable criptografada
- `logs:CreateLogStream/PutLogEvents` no AdministrationLogs → logs de execução
- `sns:Publish` no InstanceSchedulerSnsTopic → notificar erros de setup

---

### default-Ec2ResizeRequestHandler-Role

**Usada por:** ResizeRequestHandlerLambda

**Policies e por quê:**
- `sqs:ReceiveMessage/DeleteMessage/GetQueueAttributes/ChangeMessageVisibility/GetQueueUrl` na Ec2ResizeRequestQueue → consumir mensagens da fila (necessário para o Event Source Mapping funcionar)
- `kms:Decrypt` na CMK → a fila SQS é criptografada com KMS; para ler mensagens, a Lambda precisa descriptografar

---

### default-SchedulingRequestHandler-Role

**Usada por:** schedulingRequestHandlerLambda

**Policies e por quê:**
- `kms:Decrypt/DescribeKey/Encrypt/ReEncrypt*/GenerateDataKey*` → acessar todas as tabelas DynamoDB criptografadas
- `dynamodb:Query/GetItem/Scan/DescribeTable` em ConfigTable → ler schedules e períodos
- `dynamodb:*` em StateTable, ResourceRegistry e MaintenanceWindowTable → ler/escrever estados, inventário e maintenance windows
- `sqs:SendMessage/GetQueueAttributes/GetQueueUrl` na Ec2ResizeRequestQueue → publicar requisições de resize quando instâncias falham ao iniciar
- `events:PutEvents` no GlobalEvents bus → publicar resultados de scheduling
- `logs:CreateLogStream/PutLogEvents` no SchedulingLogs → logs de execução
- `sts:AssumeRole` na `default-Scheduler-Role` → assumir a role na conta destino para agir em EC2/RDS/ASG
- `cloudwatch:PutMetricData` → publicar métricas no namespace customizado do dashboard

---

### IS-SchedulingOrchestratorRole

**Usada por:** SchedulingOrchestratorLambda

**Policies e por quê:**
- `xray:PutTraceSegments/PutTelemetryRecords` → tracing distribuído entre Orchestrator e handlers
- `lambda:InvokeFunction` na schedulingRequestHandlerLambda → invocar o handler para cada alvo
- `kms:Decrypt/DescribeKey` → acessar tabelas DynamoDB criptografadas
- `dynamodb:Query/GetItem/Scan/DescribeTable` em ConfigTable e ResourceRegistry → pré-carregar schedules e listar alvos
- `logs:CreateLogStream/PutLogEvents` no SchedulingLogs → logs de execução
- `ssm:DescribeParameters/GetParameter/GetParameters` → suporte a parâmetros SSM em schedules

---

### IS-HeartbeatMetricsReporterRole

**Usada por:** HeartbeatMetricsReporter

**Policies e por quê:**
- `kms:Decrypt/DescribeKey/GenerateDataKey*` → acessar tabelas DynamoDB criptografadas
- `dynamodb:Query/GetItem/Scan/DescribeTable` em ConfigTable e ResourceRegistry → contar recursos gerenciados
- `logs:CreateLogStream/PutLogEvents` no AdministrationLogs → logs de execução

---

## A default-Scheduler-Role — a mais importante

Esta role não pertence a nenhuma Lambda específica — ela é assumida por múltiplas Lambdas via STS quando precisam agir em instâncias EC2/RDS/ASG.

**Trust Policy:** permite que as 4 roles de execução (SchedulingRequestHandler, ResourceRegistrationHandler, Ec2ResizeRequestHandler, SpokeRegistrationHandler) assumam esta role.

**Por que essa indireção:** em vez de dar permissões de EC2/RDS/ASG a cada Lambda diretamente, todas assumem uma role central com essas permissões. Isso facilita o modelo cross-account (a mesma `default-Scheduler-Role` é criada em contas Spoke e confia no Hub) e centraliza as permissões de acesso a recursos.

**Policies:**
- **EC2:** `ec2:DescribeInstances`, `ec2:StartInstances`, `ec2:StopInstances`, `ec2:CreateTags`, `ec2:DeleteTags`, `ec2:ModifyInstanceAttribute`, `ssm:DescribeMaintenanceWindows`
- **RDS:** `rds:DescribeDBInstances/Clusters`, `rds:StartDBInstance/Cluster`, `rds:StopDBInstance/Cluster`, `rds:CreateDBSnapshot`, `rds:AddTagsToResource`, `rds:RemoveTagsFromResource`
- **ASG:** `autoscaling:DescribeAutoScalingGroups`, `autoscaling:DescribeScheduledActions`, `autoscaling:BatchPutScheduledUpdateGroupAction`, `autoscaling:BatchDeleteScheduledAction`, `autoscaling:CreateOrUpdateTags`, `autoscaling:DeleteTags`
- **Tagging:** `tag:TagResources`, `tag:UntagResources` — para escrever tags informacionais nas instâncias gerenciadas
- **EventBridge:** `events:PutEvents` no `IS-LocalEvents-default` — para publicar eventos de scheduling na região
