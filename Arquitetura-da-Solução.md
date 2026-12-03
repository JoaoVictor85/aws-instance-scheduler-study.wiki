# Arquitetura da Solução

## O que é o AWS Instance Scheduler?

O **Instance Scheduler on AWS** (solução oficial AWS, código SO0030, versão 3.2.15) automatiza o **start e stop de instâncias EC2, bancos RDS e Auto Scaling Groups** com base em horários configuráveis. O objetivo é reduzir custos parando recursos fora do horário de uso.

**Exemplo concreto:** uma instância EC2 de desenvolvimento que fica ligada 24h custa ~$70/mês (t3.medium). Se ela só precisar funcionar das 8h às 19h de segunda a sexta, o scheduler a mantém ligada apenas ~55h por semana em vez de 168h — uma redução de 67% no custo dessa instância.

---

## O padrão Hub-and-Spoke

A solução usa o padrão **Hub-and-Spoke** — um modelo de topologia onde existe um ponto central (Hub) que se comunica com múltiplos pontos periféricos (Spokes), sem que os Spokes se comuniquem diretamente entre si.

```
┌─────────────────────────────────────────────────────────┐
│                    HUB ACCOUNT                          │
│                                                         │
│  EventBridge ──► Orchestrator ──► SchedulingHandler     │
│                       │                   │             │
│                  DynamoDB           assume_role          │
│                       │                   │             │
└───────────────────────┼───────────────────┼─────────────┘
                        │                   │
              ┌─────────┘         ┌─────────┘
              │                   │
    ┌─────────▼──────┐  ┌─────────▼──────┐
    │  Spoke Account │  │  Spoke Account │
    │   EC2 / RDS    │  │   EC2 / RDS    │
    └────────────────┘  └────────────────┘
```

**Por que Hub-and-Spoke e não cada conta gerenciando a si mesma?** Centralizar o controle no Hub significa que você mantém apenas um conjunto de schedules, monitora apenas um conjunto de logs e gerencia apenas uma infraestrutura de agendamento — independente de quantas contas Spoke existam.

---

## Fluxo completo de como uma instância EC2 é parada

Este é o caminho percorrido desde o gatilho do EventBridge até a instância ficar no estado `stopped`:

```
1. EventBridge Scheduler dispara a cada 5 minutos
        │
        ▼
2. SchedulingOrchestratorLambda acorda
   - Lê ConfigTable → carrega todos os schedules e períodos
   - Lê ResourceRegistry → lista todos os alvos (account × região × serviço)
   - Para cada alvo, invoca assincronamente a schedulingRequestHandlerLambda
        │
        ▼
3. schedulingRequestHandlerLambda executa por alvo
   - Chama STS AssumeRole → obtém credenciais temporárias via default-Scheduler-Role
   - Lista instâncias EC2 com a tag "Schedule" na conta/região destino
   - Para cada instância:
     a. Lê o valor da tag (ex: "stopped")
     b. Consulta a ConfigTable → resolve o schedule "stopped"
     c. Avalia: o schedule diz que agora a instância deve estar parada?
     d. Consulta a StateTable → qual era o estado anterior?
     e. Se houve transição de estado (running → stopped): executa ec2:StopInstances
     f. Atualiza StateTable com o novo estado
     g. Publica resultado no EventBridge (IS-GlobalEvents-default)
        │
        ▼
4. Instância muda para estado "stopping" → "stopped"
```

---

## Por que cada serviço existe nesta solução

### AWS KMS
Toda informação armazenada em repouso é criptografada — tabelas DynamoDB, logs do CloudWatch, tópico SNS, filas SQS. O KMS fornece a chave mestra gerenciada pelo cliente (CMK) que centraliza essa criptografia. Usar uma CMK em vez da chave gerenciada pela AWS dá controle total: você pode revogar acesso, auditar uso via CloudTrail e definir quem pode usar a chave.

### Amazon DynamoDB
As Lambdas são stateless — elas não guardam informação entre execuções. O DynamoDB é a "memória persistente" da solução. Sem ele, o scheduler não saberia quais schedules existem, quais instâncias monitorar nem qual era o estado anterior de cada instância.

### AWS Lambda
O motor de execução. Serverless por design — não há servidor para gerenciar, não há custo quando não está executando. Cada Lambda tem uma responsabilidade única e bem definida, seguindo o princípio de responsabilidade única.

### Amazon EventBridge
O "despertador" da solução. O EventBridge Scheduler dispara o ciclo de agendamento a cada 5 minutos. Também captura eventos de tagging de instâncias EC2/RDS/ASG para registrá-las automaticamente no ResourceRegistry quando recebem a tag `Schedule`.

### AWS IAM + STS
O IAM define **o que cada componente pode fazer**. O STS permite que as Lambdas do Hub **atuem em outras contas** via `AssumeRole` — sem precisar armazenar credenciais. É o mecanismo que viabiliza o padrão Hub-and-Spoke de forma segura.

### Amazon SNS
Canal de alertas. Quando uma Lambda gera um log de ERROR ou WARNING, o CloudWatch Logs Subscription Filter detecta e encaminha ao SNS, que notifica os inscritos (ex: e-mail da equipe de operações) em tempo real.

### Amazon SQS
Buffer para operações de resize de EC2. Quando uma instância não consegue iniciar por falta de capacidade (ICE — Insufficient Capacity Error), a Lambda coloca um pedido na fila SQS. Uma Lambda dedicada processa essa fila e tenta alternativas de tipo de instância, garantindo que falhas temporárias não percam a requisição.

### Amazon CloudWatch
Observabilidade completa: logs estruturados em JSON de todas as execuções, métricas customizadas de instâncias gerenciadas, dashboard operacional e queries salvas para análise. É o ponto central de monitoramento da solução.

### AWS Step Functions
Orquestra operações assíncronas de longa duração. O registro de regiões pode levar até 20 minutos — a State Machine implementa polling automático (verifica a cada 30 segundos por até 40 tentativas) sem bloquear nem desperdiçar recursos.

### AWS SSM Parameter Store
Armazena a lista de regiões gerenciadas por cada conta Spoke. É uma forma segura e auditável de compartilhar configuração entre o Hub e as contas Spoke sem usar variáveis hardcoded.

---

## Os schedules padrão criados pela inicialização

Ao executar a MainLambda na Etapa 13, os seguintes schedules são criados automaticamente na ConfigTable:

| Schedule | O que faz |
|---|---|
| `running` | Mantém instâncias sempre ligadas |
| `stopped` | Mantém instâncias sempre paradas |
| `seattle-office-hours` | Liga seg-sex 9h-17h (horário de Seattle) |
| `uk-office-hours` | Liga seg-sex 9h-17h (horário de Londres) |
| `scale-up-down` | Exemplo de escalonamento por horário |

Além de 4 períodos reutilizáveis: `office-hours`, `working-days`, `weekends` e `first-monday-in-quarter`.
