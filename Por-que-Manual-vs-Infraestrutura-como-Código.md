# Por que Manual vs Infraestrutura como Código

## Por que este projeto foi executado manualmente

A decisão de criar todos os recursos individualmente no console AWS e via CloudShell, em vez de usar o deploy automático com CloudFormation ou CDK, foi intencional e tem valor didático específico.

---

## O que a execução manual ensina que o deploy automático não ensina

**Visibilidade das dependências:** ao criar o KMS antes do DynamoDB, o DynamoDB antes das Lambdas e as Lambdas antes das regras EventBridge, você experimenta fisicamente as dependências da arquitetura. Com CloudFormation, essas dependências são resolvidas automaticamente — você nunca precisa pensar nelas.

**Conhecimento de cada serviço:** criar uma IAM Role manualmente, escrever a Trust Policy e depois adicionar as policies inline força o entendimento de como IAM funciona. Com CDK, `new iam.Role(this, 'MyRole', { assumedBy: new iam.ServicePrincipal('lambda.amazonaws.com') })` abstrai completamente esse processo.

**Troubleshooting real:** os erros que ocorreram durante este projeto — arquitetura `arm64` incompatível, Trust Policy faltando `events.amazonaws.com`, policies IAM incompletas — só aparecem quando você opera os serviços diretamente. Com deploy automático, esses erros seriam mascarados por mensagens de rollback do CloudFormation.

**Compreensão do "porquê" de cada recurso:** quando você cria 13 IAM Roles manualmente, você inevitavelmente se pergunta "por que esta role precisa desta permissão?". Com deploy automático, você apenas aceita que o template sabe o que está fazendo.

---

## Por que em produção se usa IaC

Após entender cada peça individualmente, a execução manual não escala. Em produção, Infraestrutura como Código resolve problemas reais:

**Reprodutibilidade:** um template CloudFormation ou módulo Terraform cria a mesma infraestrutura idêntica em qualquer conta, qualquer região. Zero risco de inconsistência humana.

**Controle de versão:** mudanças na infraestrutura ficam rastreadas no git. Você sabe exatamente quem mudou o quê e quando — com possibilidade de reverter.

**Code review de infraestrutura:** antes de uma mudança ir para produção, ela passa pelo mesmo processo de revisão que código de aplicação. Isso captura erros de segurança e configuração antes do deploy.

**Drift detection:** CloudFormation detecta quando um recurso foi modificado manualmente fora do template (drift). Em produção, mudanças manuais são perigosas porque quebram a sincronização entre o estado real e o estado declarado.

**Automação de deploy:** pipelines CI/CD podem fazer deploy de infraestrutura automaticamente em resposta a mudanças no repositório — sem intervenção humana.

---

## A sequência correta de aprendizado

```
1. Estude a solução (análise do projeto, documentação)
        ↓
2. Execute manualmente (este projeto)
   → você entende cada peça e por que ela existe
        ↓
3. Implante via IaC (CloudFormation/CDK/Terraform)
   → você entende o que o template está fazendo
   → você consegue modificar, debugar e evoluir o template
        ↓
4. Automatize (StackSets, pipelines CI/CD)
   → você gerencia dezenas de contas com o mesmo esforço de uma
```

Pular o passo 2 e ir direto para o passo 3 cria profissionais que sabem implantar soluções mas não sabem o que está rodando — o que é um risco em cenários de incidente ou evolução arquitetural.

---

## Quando usar cada abordagem

| Situação | Abordagem recomendada |
|---|---|
| Aprendizado e estudo | Manual no console |
| Prova de conceito | Manual ou IaC simples |
| Ambiente de desenvolvimento individual | IaC (Terraform/CDK) |
| Ambiente compartilhado (staging) | IaC com code review |
| Produção | IaC com pipeline CI/CD e code review obrigatório |
| Multi-account em escala | IaC + CloudFormation StackSets ou AWS Control Tower |
