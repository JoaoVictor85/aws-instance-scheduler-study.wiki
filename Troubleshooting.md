# Troubleshooting

## Erros reais encontrados durante a execução deste projeto

Esta página documenta cada problema encontrado, a causa raiz e a solução aplicada. É uma das páginas mais valiosas do portfólio — troubleshooting real demonstra maturidade técnica que tutoriais não mostram.

---

## Erro 1: Handler incorreto nas Lambdas (`No module named 'lambda_function'`)

**Sintoma:**
```
Runtime.ImportModuleError: Unable to import module 'lambda_function': 
No module named 'lambda_function'
```

**Causa:** ao criar Lambdas via console, o campo `Handler` vem pré-preenchido como `lambda_function.lambda_handler` — o padrão do Hello World da AWS. As Lambdas desta solução usam handlers com caminhos específicos como `instance_scheduler.handler.scheduling_orchestrator.lambda_handler`.

**Solução:** após fazer upload do código S3, editar explicitamente o campo Handler em **Configuration → Runtime settings → Edit**.

**Como detectar:** verificar o log group da Lambda logo após a primeira execução — o erro aparece no primeiro `INIT_START`.

**Correção via CloudShell:**
```bash
aws lambda update-function-configuration \
  --function-name NomeDaFuncao \
  --handler instance_scheduler.handler.nome_do_modulo.lambda_handler
```

---

## Erro 2: Arquitetura arm64 incompatível com o pacote da AWS (`cannot import name 'ArgsKwargs' from 'pydantic_core'`)

**Sintoma:**
```
Runtime.ImportModuleError: Unable to import module 
'instance_scheduler.handler.resource_registration_handler': 
cannot import name 'ArgsKwargs' from 'pydantic_core._pydantic_core' (unknown location)
```

**Causa:** o console AWS cria Lambdas com arquitetura `arm64` por padrão em alguns cenários. O pacote `.zip` hospedado pela AWS contém binários do `pydantic_core` compilados para `x86_64`. Binários `x86_64` não executam em runtime `arm64`.

**Solução:** ao criar cada Lambda, selecionar explicitamente `x86_64` na seção de arquitetura. Se já criada com `arm64`, corrigir via CloudShell:
```bash
aws lambda update-function-code \
  --function-name NomeDaFuncao \
  --s3-bucket solutions-us-east-1 \
  --s3-key instance-scheduler-on-aws/v3.2.15/<hash>.zip \
  --architectures x86_64
```

**Como detectar:** `(unknown location)` no traceback indica que o Python não conseguiu localizar o arquivo do módulo — sintoma clássico de incompatibilidade de arquitetura.

---

## Erro 3: EventBridge não consegue encaminhar eventos entre buses (`No resources registered to schedule`)

**Sintoma:** o `SchedulingOrchestratorLambda` executa a cada 5 minutos mas reporta `No resources registered to schedule`. A tabela `ResourceRegistry` fica vazia mesmo após adicionar a tag `Schedule` em instâncias EC2.

**Causa:** a `IS-CreateRegionalEventRulesRole` foi criada com Trust Policy permitindo apenas `lambda.amazonaws.com`. O EventBridge precisa assumir esta role para encaminhar eventos do bus `default` para o bus `default-RegistrationEvents`. Sem `events.amazonaws.com` na Trust Policy, o encaminhamento falha silenciosamente.

**Diagnóstico:**
```bash
aws iam get-role --role-name IS-CreateRegionalEventRulesRole \
  --query 'Role.AssumeRolePolicyDocument'
# Deve mostrar tanto lambda.amazonaws.com quanto events.amazonaws.com
```

**Solução:**
```bash
aws iam update-assume-role-policy \
  --role-name IS-CreateRegionalEventRulesRole \
  --policy-document '{
    "Version":"2012-10-17",
    "Statement":[{
      "Effect":"Allow",
      "Principal":{"Service":["lambda.amazonaws.com","events.amazonaws.com"]},
      "Action":"sts:AssumeRole"
    }]
  }'
```

**Por que é silencioso:** o EventBridge não gera erro visível quando não consegue assumir a role de um target — ele simplesmente não entrega o evento. Verificar métricas de `FailedInvocations` no bus ou mensagens na DLQ ajuda a detectar.

---

## Erro 4: Policy IAM faltante — `AccessDeniedException: dynamodb:PutItem`

**Sintoma:**
```
AccessDeniedException: User: assumed-role/default-ResourceRegistrationHandler-Role/
ResourceRegistrationLambda is not authorized to perform: dynamodb:PutItem 
on resource: arn:aws:dynamodb:us-east-1:<account>:table/ResourceRegistry
```

**Causa:** a `default-ResourceRegistrationHandler-Role` foi criada sem a policy de DynamoDB. O guia original documentava políticas para apenas 5 das 13 roles — as outras 8 foram omitidas com a nota "serão configuradas junto com as Lambdas na Etapa 8", mas essa configuração não aconteceu.

**Impacto:** a Lambda recebia o evento de tagging, identificava a instância, mas falhava ao tentar registrá-la no DynamoDB. O `ResourceRegistry` ficava sempre vazio.

**Solução:**
```bash
aws iam put-role-policy \
  --role-name default-ResourceRegistrationHandler-Role \
  --policy-name ResourceRegistrationOfficialPolicy \
  --policy-document '{ ... policy completa ... }'
```

**Lição aprendida:** sempre verificar os logs da Lambda antes de assumir que um problema está em outro componente. O log mostrou exatamente qual permissão estava faltando: `dynamodb:PutItem`.

---

## Erro 5: Event Buses criados no formato v2 incompatível (`Provided Arn is not in correct format`)

**Sintoma:**
```
ValidationException: Parameter 
arn:aws:events:us-east-1:<account>:event-busv2/IS-GlobalEvents-default/<id> 
is not valid. Reason: Provided Arn is not in correct format.
```

**Causa:** o novo console do EventBridge cria buses no formato v2 (`event-busv2`). A solução usa a API clássica do EventBridge que espera o formato `event-bus`. Os dois formatos não são compatíveis.

**Diagnóstico:**
```bash
aws events list-event-buses --query 'EventBuses[*].{Name: Name, Arn: Arn}'
# Buses v2 mostram "event-busv2" no ARN
# Buses clássicos mostram "event-bus" no ARN
```

**Solução:** recriar os buses usando a AWS CLI (que cria no formato clássico):
```bash
aws events create-event-bus --name IS-GlobalEvents-default
aws events create-event-bus --name default-RegistrationEvents
```

**Lição aprendida:** o console AWS frequentemente usa novas APIs que podem ser incompatíveis com soluções existentes. Para soluções que especificam versões (v3.2.15), sempre verificar se o formato dos recursos criados pelo console corresponde ao esperado pelo código.

---

## Erro 6: Policy IAM faltante — `AccessDeniedException: events:PutEvents`

**Sintoma:**
```
AccessDeniedException: User: assumed-role/default-SchedulingRequestHandler-Role/
schedulingRequestHandlerLambda is not authorized to perform: events:PutEvents 
on resource: arn:aws:events:us-east-1:<account>:event-bus/IS-GlobalEvents-default
```

**Causa:** a `default-SchedulingRequestHandler-Role` foi configurada com policy de DynamoDB, SQS e STS — mas não tinha permissão explícita de `events:PutEvents` no `IS-GlobalEvents-default`. Essa permissão foi adicionada à `default-Scheduler-Role`, mas não à role da Lambda que usa a role de agendamento diretamente para publicar eventos.

**Impacto:** o scheduler executava, parava as instâncias, mas falhava ao tentar publicar o resultado no EventBridge. Os logs mostravam o erro, mas a ação de stop/start havia ocorrido com sucesso.

**Solução:**
```bash
aws iam put-role-policy \
  --role-name default-SchedulingRequestHandler-Role \
  --policy-name SchedulingRequestHandler-EventBridge \
  --policy-document '{
    "Version":"2012-10-17",
    "Statement":[{
      "Effect":"Allow",
      "Action":"events:PutEvents",
      "Resource":"arn:aws:events:us-east-1:<account-id>:event-bus/IS-GlobalEvents-default"
    }]
  }'
```

---

## Checklist de diagnóstico quando o scheduler não funciona

Siga esta ordem para isolar o problema rapidamente:

1. **O Orchestrator está sendo disparado?**
   ```bash
   aws logs tail instance-scheduler-on-aws-default-scheduling-logs \
     --since 10m --format short
   ```
   Se não há logs: problema no EventBridge Scheduler (regra desabilitada ou handler incorreto).

2. **O Orchestrator encontra recursos?**
   Procure por `No resources registered to schedule` nos logs. Se sim: problema no ResourceRegistry — vá para o passo 3.

3. **A ResourceRegistrationLambda está sendo invocada?**
   ```bash
   aws logs describe-log-streams \
     --log-group-name instance-scheduler-on-aws-default-administrative-logs \
     --order-by LastEventTime --descending --limit 5 \
     --query 'logStreams[*].logStreamName'
   ```
   Se `ResourceRegistrationLambda` não aparece: problema no pipeline de eventos (EventBridge, Trust Policy, resource-based policy).

4. **A ResourceRegistrationLambda tem erros?**
   Leia o log stream mais recente — o erro exato aparecerá lá. 90% dos casos é `AccessDeniedException` indicando uma policy IAM faltando.

5. **O scheduler executa mas não age nas instâncias?**
   Procure por `action_taken: None` com `reason: No schedule state transition detected` — isso é comportamento normal (instância já no estado correto). Procure por `action_taken: Error` — isso indica falha na execução.
