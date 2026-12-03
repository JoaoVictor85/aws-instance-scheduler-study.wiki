# Estrutura do Projeto

## Como o repositório está organizado

```
instance_scheduler_on_aws/
├── README.md                               # Visão geral para visitantes do repositório
├── ANALISE_PROJETO.md                      # Análise técnica da solução antes da execução
├── instance-scheduler-on-aws.template     # Template CloudFormation oficial (referência)
├── guide.pdf                               # Guia oficial da solução AWS
│
├── docs/
│   └── GUIA_EXECUCAO_MANUAL.md            # 16 etapas documentadas com orientações detalhadas
│
├── evidencias/
│   ├── 01-kms/                            # Prints da KMS Key e Alias
│   ├── 02-dynamodb/                       # Prints das 4 tabelas DynamoDB
│   ├── 03-cloudwatch-logs/                # Prints dos Log Groups
│   ├── 04-sns/                            # Prints do SNS Topic
│   ├── 05-sqs/                            # Prints das filas SQS
│   ├── 06-eventbridge-buses/              # Prints dos Event Buses
│   ├── 07-iam/                            # JSONs e prints das IAM Roles e Policies
│   ├── 08-lambda/                         # Prints das Lambda Functions
│   │   └── 09-lambda-permissions/         # Policies resource-based e triggers
│   ├── 10-eventbridge-rules/              # Prints das regras EventBridge
│   ├── 11-cloudwatch-filters/             # Prints dos Subscription Filters
│   ├── 12-stepfunctions/                  # Print e JSON da State Machine
│   ├── 13-inicializacao/                  # Prints e JSONs da inicialização via CloudShell
│   ├── 14-validacao/                      # Prints da validação com EC2 real
│   ├── 15-dashboard/                      # Print do CloudWatch Dashboard
│   └── 16-logs-insights/                  # Prints das Logs Insights Queries
│
└── Wiki/                                  # Esta documentação
```

---

## 1.1 — Por que tem que ser assim essa estrutura?

A estrutura foi desenhada para **separar três tipos de conteúdo** que têm propósitos distintos:

**Documentação** (`docs/`) — explica como reproduzir o projeto. É a "receita" técnica. Qualquer pessoa que leia o `GUIA_EXECUCAO_MANUAL.md` consegue recriar toda a infraestrutura do zero, sem depender de nenhum script automatizado.

**Evidências** (`evidencias/`) — provam que o projeto foi executado. Não é só teoria: tem prints reais do console AWS, JSONs das políticas aplicadas e logs de execução. Para um portfólio profissional, a evidência é tão importante quanto o conhecimento técnico.

**Referência** (template + análise) — o template CloudFormation oficial serviu como "gabarito". A `ANALISE_PROJETO.md` documenta o entendimento da solução *antes* da execução — demonstrando que o projeto foi compreendido, não apenas copiado.

---

## 1.2 — Qual o sentido por trás da estrutura?

A pasta `evidencias/` está numerada de **01 a 16** seguindo exatamente a ordem de criação dos recursos. Isso não é coincidência — reflete as **dependências reais** da arquitetura:

- Você não pode criar uma tabela DynamoDB criptografada (02) sem a chave KMS (01)
- Você não pode criar uma Lambda (08) sem a IAM Role que ela vai usar (07)
- Você não pode testar o scheduler (14) sem inicializá-lo (13)

Essa ordem também é a ordem em que o CloudFormation criaria os recursos internamente, respeitando `DependsOn` e referências via `Ref/GetAtt`.

---

## 1.3 — O que essa estrutura ensina?

Três lições práticas que a estrutura transmite a qualquer pessoa que a examine:

**Dependência entre serviços AWS** — ao ver que KMS (01) vem antes de DynamoDB (02), CloudWatch (03) e SNS (04), fica evidente que criptografia em repouso é um fundamento da arquitetura, não um detalhe opcional adicionado depois.

**Separação entre IaC e execução manual** — o template CloudFormation está ali como referência, mas os recursos foram criados manualmente. Isso demonstra conhecimento tanto do "o que" (a solução) quanto do "como" (cada serviço individualmente), em vez de delegar tudo a uma ferramenta de automação.

**Rastreabilidade** — cada pasta de evidências tem prints e JSONs com nomes descritivos. Um recrutador técnico ou colega de equipe consegue entender o que foi configurado em cada etapa sem precisar executar nada.
