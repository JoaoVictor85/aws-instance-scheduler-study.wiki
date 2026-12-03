# Etapas de Execução

Este projeto foi executado em 16 etapas manuais, cada uma criando um conjunto de recursos com dependências claras entre si. Abaixo, o que foi feito em cada etapa, por que foi feito e quais serviços foram utilizados.

---

## Etapa 1 — KMS

**O que foi feito:** criação de uma Customer Managed Key (CMK) simétrica com rotação automática anual e um alias descritivo.

**Por que:** antes de criar qualquer recurso que armazena dados (DynamoDB, SNS, SQS, CloudWatch Logs), é necessário ter a chave de criptografia. Criar a KMS Key primeiro garante que todos os recursos subsequentes possam referenciá-la ao serem criados.

**Qual problema resolve:** sem uma CMK, os dados ficam criptografados com chaves gerenciadas pela AWS — funciona, mas você perde controle de auditoria e revogação. Com a CMK, toda operação de encrypt/decrypt aparece no CloudTrail com identidade de quem executou.

**Serviços:** AWS KMS

---

## Etapa 2 — DynamoDB

**O que foi feito:** criação de 4 tabelas DynamoDB com criptografia KMS, billing on-demand e Point-in-Time Recovery habilitado.

**Por que:** as tabelas são a memória persistente da solução. As Lambdas são stateless — elas não guardam nada entre execuções. Tudo que precisa sobreviver entre ciclos (schedules configurados, estados das instâncias, instâncias registradas) vive no DynamoDB.

**Qual problema resolve:** sem o DynamoDB, o scheduler não teria onde guardar os horários configurados, não saberia quais instâncias monitorar e não conseguiria detectar transições de estado (a instância estava ligada no ciclo anterior? ou já estava desligada?).

**Por que 4 tabelas separadas em vez de uma?** Separação de responsabilidades e performance. Cada tabela tem um padrão de acesso diferente: a ConfigTable é lida frequentemente (a cada ciclo), a StateTable é lida e escrita a cada ciclo, a ResourceRegistry é atualizada por eventos de tagging, e a MaintenanceWindowTable é consultada apenas quando SSM Maintenance Windows está ativo.

**Serviços:** Amazon DynamoDB, AWS KMS

---

## Etapa 3 — CloudWatch Log Groups

**O que foi feito:** criação de 2 log groups com retenção de 30 dias e criptografia KMS.

**Por que:** criados antes das Lambdas para garantir que os logs sejam criptografados com a CMK criada na Etapa 1. Se os log groups fossem criados automaticamente pelas Lambdas no primeiro uso, eles usariam a chave padrão da AWS sem criptografia KMS.

**Qual problema resolve:** centralização dos logs em dois contextos — logs administrativos (registro de contas, setup) e logs de scheduling (decisões de start/stop). Essa separação facilita troubleshooting: problemas de registro de instâncias vão para o log administrativo, problemas de agendamento vão para o log de scheduling.

**Serviços:** Amazon CloudWatch Logs, AWS KMS

---

## Etapa 4 — SNS

**O que foi feito:** criação de um tópico SNS criptografado com CMK, Topic Policy bloqueando publicações sem SSL, e assinatura de e-mail para alertas.

**Por que:** o SNS é o canal de alertas operacionais. Quando qualquer Lambda gera um erro, o Subscription Filter (criado na Etapa 11) encaminha o log ao SNS, que notifica os inscritos imediatamente.

**Qual problema resolve:** sem o SNS, erros de execução ficariam silenciosos — só seriam descobertos quando alguém fosse ativamente verificar os logs. Com o SNS, a equipe é notificada proativamente.

**Por que bloquear publicações sem SSL?** Uma falha comum em configurações SNS é permitir que mensagens sejam enviadas via HTTP não criptografado. A Topic Policy nega qualquer publicação onde `aws:SecureTransport = false`, forçando HTTPS em todas as comunicações.

**Serviços:** Amazon SNS, AWS KMS

---

## Etapa 5 — SQS

**O que foi feito:** criação de 3 filas — uma DLQ para falhas de registro de tagging, uma DLQ para falhas de resize de EC2, e a fila principal de requisições de resize.

**Por que:** a fila de resize resolve um problema específico de resiliência. Quando uma instância EC2 falha ao iniciar por falta de capacidade do tipo solicitado, a requisição vai para a fila SQS. Uma Lambda dedicada (`ResizeRequestHandlerLambda`) processa essa fila e tenta tipos alternativos — garantindo que a instância seja iniciada mesmo em cenários de capacity constraint.

**Por que DLQs (Dead Letter Queues)?** Sem uma DLQ, mensagens que falham repetidamente ficam presas em loop infinito consumindo recursos. A DLQ captura essas mensagens para análise posterior sem bloquear o processamento das demais.

**Por que Visibility Timeout de 180 segundos?** O timeout da Lambda que processa a fila (`ResizeRequestHandlerLambda`) é de 180 segundos. O Visibility Timeout precisa ser igual ou maior ao timeout da Lambda — se a Lambda ainda estiver processando quando o timeout expirar, a mensagem reapareceria na fila e seria processada duas vezes.

**Serviços:** Amazon SQS, AWS KMS

---

## Etapa 6 — EventBridge Event Buses

**O que foi feito:** criação de 2 event buses customizados no formato clássico.

**Por que:** o bus padrão da AWS (`default`) já existe e recebe eventos de todos os serviços AWS. Criar buses separados isola o tráfego da solução — eventos de tagging e scheduling não se misturam com eventos de outros sistemas que podem estar usando o mesmo bus padrão.

**`IS-GlobalEvents-default`:** canal de *saída* da solução. Quando o scheduler executa uma ação (para ou liga uma instância), publica um evento neste bus. Outros sistemas podem assinar esse bus para reagir a essas ações (ex: um sistema de billing que quer saber quando instâncias foram paradas).

**`default-RegistrationEvents`:** canal de *entrada* para registro de recursos. Quando a tag `Schedule` é adicionada a uma instância em qualquer conta gerenciada, o evento de tagging chega neste bus e dispara a Lambda de registro.

**Por que formato clássico?** O novo formato EventBridge v2 (`event-busv2`) não é compatível com a API clássica que a solução usa internamente. Essa foi uma das correções descobertas durante a execução — os buses precisam ser criados via CLI ou pelo menu "Classic event routing" do console.

**Serviços:** Amazon EventBridge

---

## Etapa 7 — IAM Roles e Policies

**O que foi feito:** criação de 13 IAM Roles com suas respectivas policies seguindo o princípio do mínimo privilégio.

**Por que:** cada Lambda precisa de uma identidade com permissões mínimas para executar sua função específica. Dar permissões amplas (ex: `AdministratorAccess`) seria uma falha grave de segurança — se uma Lambda fosse comprometida, o atacante teria acesso total à conta.

**A lógica por trás das trust policies:** uma Trust Policy define *quem pode assumir* a role. Para as 11 roles de Lambda, apenas `lambda.amazonaws.com` pode assumi-las. Para a `IS-CreateRegionalEventRulesRole`, tanto `lambda.amazonaws.com` quanto `events.amazonaws.com` precisam assumir — porque o EventBridge usa essa role para encaminhar eventos entre buses.

**Por que a `default-Scheduler-Role` é diferente?** Ela não é assumida pelo serviço Lambda diretamente — é assumida pelas *outras roles* das Lambdas via STS. Isso cria uma cadeia de confiança: a Lambda executa com sua própria role (ex: `default-SchedulingRequestHandler-Role`), que por sua vez tem permissão de fazer `sts:AssumeRole` na `default-Scheduler-Role`. Essa indireção é o que permite que a mesma `default-Scheduler-Role` seja implantada em contas Spoke e confiada pelo Hub.

**Serviços:** AWS IAM, AWS STS

---

## Etapa 8 — Lambda Functions

**O que foi feito:** criação de 12 Lambda Functions em Python 3.12, arquitetura x86_64, com código carregado de um bucket S3 público da AWS.

**Por que x86_64 obrigatoriamente?** O pacote `.zip` hospedado pela AWS contém binários compilados para x86_64 — especificamente o `pydantic_core`, que usa extensões nativas em C. Se as funções forem criadas com arquitetura `arm64` (que o console AWS às vezes sugere como padrão), o Python não consegue importar o módulo e a função falha com `ImportModuleError`. Essa foi uma das correções necessárias durante o troubleshooting.

**Por que todas as funções usam o mesmo arquivo .zip?** A solução empacota todo o código Python em um único arquivo por simplificidade de distribuição. O handler de cada função aponta para o módulo específico dentro do pacote — ex: `instance_scheduler.handler.scheduling_orchestrator.lambda_handler`.

**Variáveis de ambiente:** são o mecanismo pelo qual as funções sabem com quais recursos trabalhar. Em vez de hardcodar ARNs e nomes de tabelas no código, esses valores são injetados via variáveis de ambiente — tornando o código agnóstico ao ambiente (desenvolvimento, staging, produção).

**Serviços:** AWS Lambda, AWS IAM, Amazon CloudWatch Logs

---

## Etapa 9 — Lambda Permissions e Event Source Mapping

**O que foi feito:** adição de resource-based policies na `SnsLogForwarder` e configuração de um Event Source Mapping (SQS → ResizeRequestHandlerLambda).

**Por que resource-based policies?** O CloudWatch Logs não usa IAM para invocar Lambdas — ele precisa de uma permissão explícita na própria função (resource-based policy). Sem essa permissão, o Subscription Filter criado na Etapa 11 seria silenciosamente ignorado.

**Por que Event Source Mapping e não uma regra EventBridge?** O SQS e Lambda têm um mecanismo nativo de integração via Event Source Mapping. A Lambda faz polling da fila automaticamente — não é necessário um trigger externo. Isso é mais eficiente e tem menor latência do que usar EventBridge como intermediário.

**Serviços:** AWS Lambda, Amazon SQS, Amazon CloudWatch Logs

---

## Etapa 10 — EventBridge Rules

**O que foi feito:** criação de 4 regras — 2 de agendamento (cron/rate) e 2 de evento (padrão JSON).

**Por que 2 tipos diferentes de regra?** As regras de agendamento (`IS-SchedulerEventRule` e `IS-MetricsGathererEventRule`) disparam por tempo — como um cron job. As regras de evento (`IS-TaggingEventsToLambda` e `IS-AsgTaggingEventsToLambda`) disparam por padrão — quando um evento específico ocorre em qualquer lugar da conta AWS.

**Por que a regra de tagging está no bus `default-RegistrationEvents` e não no `default`?** Os eventos de tagging da AWS chegam no bus `default`. A regra `IS-Tagging-default-resource-tagging` (criada na Etapa 13 pela Lambda de inicialização) fica no bus `default` e encaminha os eventos para o `default-RegistrationEvents`. Lá, a regra `IS-TaggingEventsToLambda` invoca a `ResourceRegistrationLambda`. Essa separação isola o tráfego e permite que o bus `default-RegistrationEvents` seja acessível a contas Spoke via policy cross-account.

**Serviços:** Amazon EventBridge, AWS Lambda

---

## Etapa 11 — CloudWatch Subscription Filters

**O que foi feito:** criação de 2 Subscription Filters que encaminham logs de ERROR e WARNING ao `SnsLogForwarder`.

**Por que:** é o elo que conecta os logs ao sistema de alertas. Sem os Subscription Filters, o SNS nunca receberia notificações — eles existiriam como recursos separados sem comunicação.

**Como funciona o filtro `{ ($.level = "ERROR") || ($.level = "WARNING") }`?** As Lambdas usam `LogFormat: JSON`, então cada linha de log é um JSON. O filtro usa sintaxe de filtro métrico do CloudWatch para verificar o campo `level` em cada linha JSON.

**Serviços:** Amazon CloudWatch Logs, AWS Lambda

---

## Etapa 12 — Step Functions

**O que foi feito:** criação de uma State Machine com padrão de polling (waiter) para o registro assíncrono de regiões.

**Por que:** o registro de regiões no Hub é uma operação que pode levar vários minutos. Uma Lambda tem timeout máximo de 15 minutos — mas bloquear uma Lambda por minutos esperando é ineficiente e caro. A State Machine implementa o padrão "poll until done": chama a Lambda isComplete a cada 30 segundos por até 40 tentativas (~20 minutos total), liberando recursos enquanto aguarda.

**Serviços:** AWS Step Functions, AWS Lambda, AWS IAM

---

## Etapa 13 — Inicialização

**O que foi feito:** invocação de 3 Lambdas via CloudShell para popular o DynamoDB com schedules padrão e criar as regras EventBridge regionais.

**Por que via CloudShell?** No deploy original com CloudFormation, essas Lambdas são invocadas automaticamente como Custom Resources durante o deploy. Como o projeto foi executado manualmente, sem CloudFormation, as invocações precisaram ser feitas explicitamente. O CloudShell garante autenticação automática sem expor credenciais localmente.

**Por que o formato de payload com `ResponseURL`?** As Lambdas de inicialização foram escritas para funcionar como CloudFormation Custom Resources — elas esperam campos como `RequestType`, `ResponseURL`, `StackId` e `LogicalResourceId`. O webhook.site foi usado como endpoint temporário para receber a resposta de conclusão.

**Serviços:** AWS Lambda, Amazon DynamoDB, Amazon EventBridge, AWS CloudShell

---

## Etapa 14 — Validação End-to-End com EC2

**O que foi feito:** criação de uma instância EC2 de teste com a tag `Schedule=stopped`, aguardo do ciclo de agendamento e confirmação da parada automática nos logs do CloudWatch.

**Por que esta etapa vem depois da inicialização?** Sem os schedules padrão na ConfigTable (criados na Etapa 13), o scheduler não saberia o que `stopped` significa — a instância ficaria na tabela ResourceRegistry sem nenhuma ação sendo tomada.

**O que os logs provam:** a linha `action_taken: Started` / `action_taken: stopped` nos logs do CloudWatch confirma que o scheduler avaliou a instância, tomou uma decisão e agiu — fechando o ciclo de ponta a ponta.

**Serviços:** Amazon EC2, AWS Lambda, Amazon DynamoDB, Amazon EventBridge, Amazon CloudWatch

---

## Etapa 15 — CloudWatch Dashboard

**O que foi feito:** criação do dashboard `instance-scheduler-on-aws-default-Operational-Insights-Dashboard` com 4 widgets de métricas.

**Por que depois da validação?** O dashboard depende de métricas reais no namespace `instance-scheduler-on-aws:InstanceScheduler`. Essas métricas só são publicadas quando a `schedulingRequestHandlerLambda` executa sobre instâncias reais. Criar o dashboard antes resultaria em widgets vazios.

**Serviços:** Amazon CloudWatch, AWS Lambda

---

## Etapa 16 — CloudWatch Logs Insights Queries

**O que foi feito:** criação de 3 queries salvas no CloudWatch Log Analytics para análise operacional do scheduler.

**Por que salvar queries?** Queries salvas são ferramentas de observabilidade que qualquer membro da equipe pode usar sem precisar conhecer a sintaxe de filtro. São especialmente úteis durante incidentes, quando há pressão de tempo para encontrar a causa de um problema.

**Por que esta etapa é a última?** Para criar queries úteis e verificar que elas retornam resultados, é necessário ter logs gerados por execuções reais. Criar as queries antes da validação resultaria em queries que não retornam nada — o que dificulta validar se estão corretas.

**Serviços:** Amazon CloudWatch Logs (Log Analytics)
