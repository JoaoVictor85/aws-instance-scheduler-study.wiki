# Evolução: Single-Account para Multi-Account

## O que mudaria para escalar para um ambiente corporativo

Este projeto foi executado em modo single-account (Hub e Spoke na mesma conta) por simplicidade. Em um ambiente corporativo real, o Hub ficaria em uma conta dedicada (ex: conta de operações/tooling) e cada ambiente teria sua própria conta Spoke.

---

## A arquitetura alvo com AWS Organizations

```
AWS Organizations
├── Management Account
│   └── (apenas billing, não executa workloads)
│
├── Tooling/Operations Account  ← HUB do scheduler
│   ├── SchedulingOrchestratorLambda
│   ├── schedulingRequestHandlerLambda
│   ├── DynamoDB (Config, State, Registry, MaintenanceWindow)
│   ├── EventBridge (GlobalEvents, RegistrationEvents buses)
│   └── CloudWatch (Dashboard, Logs Insights)
│
├── Development Account  ← SPOKE
│   ├── EC2 instances com tag Schedule
│   └── IAM Role: default-Scheduler-Role (trust: Tooling Account)
│
├── Staging Account  ← SPOKE
│   ├── EC2/RDS instances com tag Schedule
│   └── IAM Role: default-Scheduler-Role (trust: Tooling Account)
│
└── Production Account  ← SPOKE (geralmente não usa scheduler em instâncias críticas)
    └── IAM Role: default-Scheduler-Role (trust: Tooling Account)
```

---

## O que precisa mudar na configuração

### 1. Parâmetro `UsingAWSOrganizations = Yes`

Com Organizations habilitado, contas Spoke se registram automaticamente quando implantam a Spoke Stack — sem precisar adicionar cada Account ID manualmente no parâmetro `Principals`.

**Como funciona:** a Trust Policy da `SpokeAccountInvokeFunctionRole` passa a usar `aws:PrincipalOrgID` em vez de Account IDs individuais. Qualquer conta dentro da Organization pode se registrar no Hub.

### 2. Implantação da Spoke Stack em cada conta

Cada conta Spoke precisa da **Stack Spoke** (`instance-scheduler-on-aws-remote`) que cria:
- A `EC2SchedulerCrossAccountRole` (nome que virou `default-Scheduler-Role` neste projeto) com trust na conta Hub
- Um Custom Resource que se registra automaticamente no Hub

**Automatização via StackSets:** em vez de implantar manualmente em cada conta, o AWS CloudFormation StackSets propaga a Spoke Stack para todas as contas da Organization automaticamente. Novas contas adicionadas à Organization recebem a Spoke Stack automaticamente.

### 3. Event Bus Policy no default-RegistrationEvents

Para que contas Spoke enviem eventos de tagging ao Hub, o bus `default-RegistrationEvents` precisa de uma policy que autorize a Organization inteira:

```json
{
  "Effect": "Allow",
  "Principal": "*",
  "Action": "events:PutEvents",
  "Resource": "arn:aws:events:us-east-1:<HUB_ACCOUNT>:event-bus/default-RegistrationEvents",
  "Condition": {
    "StringEquals": {
      "aws:PrincipalOrgID": "o-xxxxxxxxxx"
    }
  }
}
```

---

## O que não muda

A lógica central do scheduler — schedules, períodos, tags, ciclos de agendamento — permanece idêntica. A diferença está apenas em **quem confia em quem** e **como as contas Spoke se registram**.

---

## Benefícios do modelo multi-account em produção

**Isolamento de blast radius:** um erro de permissão IAM no Hub não afeta as instâncias nas contas Spoke — a única coisa que para de funcionar é o agendamento.

**Auditoria centralizada:** todos os logs de scheduling ficam em um único lugar (conta Hub), independente de quantas contas gerenciadas existam.

**Governança simplificada:** equipes de operações gerenciam apenas uma instância do scheduler. Equipes de desenvolvimento apenas adicionam a tag `Schedule` em suas instâncias.

**Separação de responsabilidades:** a equipe de operações controla os schedules (na conta Hub). As equipes de desenvolvimento controlam quais instâncias são gerenciadas (via tag na própria conta).

---

## O que adicionar para produção

**Terraform/CDK para a Spoke Stack:** automatizar o deploy em cada nova conta via StackSets ou pipelines CI/CD.

**Alertas por conta:** adicionar filtros nas Logs Insights Queries para identificar qual conta Spoke gerou um erro, não apenas qual Lambda.

**Schedules por ambiente:** criar schedules específicos por ambiente — `dev-hours`, `staging-hours`, `never-stop` (para produção). Isso permite que a tag `Schedule=dev-hours` em contas de desenvolvimento aplique o horário correto sem configuração adicional.

**Conformidade:** usar AWS Config Rules para detectar instâncias sem a tag `Schedule` e notificar ou remediar automaticamente.
