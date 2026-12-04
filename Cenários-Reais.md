# Cenários Reais

## Onde este projeto gera valor real em empresas

---

## Cenário 1 — Ambientes de desenvolvimento e QA

**O problema:** equipes de engenharia mantêm instâncias EC2 e bancos RDS para desenvolvimento e testes. Essas instâncias ficam ligadas 24/7 — inclusive finais de semana e madrugadas em que ninguém trabalha.

**O impacto:** em uma empresa com 20 desenvolvedores, cada um com uma instância de desenvolvimento (t3.medium ~$0,04/hora) e uma instância RDS (db.t3.micro ~$0,02/hora), o custo mensal é:
- 20 × ($0,04 + $0,02) × 730h = **$876/mês**

Com o scheduler ligando apenas seg-sex 8h às 19h (~55% do tempo):
- Custo com scheduler: **$482/mês**
- **Economia: $394/mês**

**Como o scheduler resolve:** um único schedule `dev-hours` é criado. Todos os desenvolvedores adicionam `Schedule=dev-hours` em suas instâncias. O scheduler cuida do resto — sem processo manual de ligar/desligar.

---

## Cenário 2 — Ambientes de homologação e staging

**O problema:** ambientes de staging muitas vezes replicam a produção em termos de tamanho (para validar performance), mas são usados apenas durante janelas específicas de testes.

**O impacto:** um ambiente de staging com instâncias grandes pode custar $2.000+/mês rodando 24/7. Se é usado apenas 3h por dia durante sprints de 2 semanas por mês, o custo ideal seria $2.000 × (3h × 10 dias / 730h) = **$82/mês**.

**Como o scheduler resolve:** um schedule `staging-sprint` é criado com períodos específicos de janelas de testes. O ambiente sobe automaticamente antes das sessões e desce automaticamente depois.

---

## Cenário 3 — Ambiente de demonstração para clientes

**O problema:** empresas de SaaS mantêm ambientes de demo para apresentações comerciais. Esses ambientes ficam ligados continuamente mas são usados apenas durante reuniões comerciais.

**Como o scheduler resolve:** um schedule `demo-hours` é criado cobrindo horário comercial (8h-18h seg-sex). Executivos de vendas podem temporariamente colocar a tag `Schedule=running` quando precisam de acesso fora do horário para uma demo urgente — o scheduler respeita o override.

---

## Cenário 4 — Redução de custos em conta de sandbox/estudo

**O problema:** empresas criam contas AWS sandbox para que equipes experimentem novos serviços. Essas contas frequentemente acumulam recursos esquecidos rodando indefinidamente.

**Como o scheduler resolve:** uma política corporativa é criada: todo recurso em contas sandbox deve ter a tag `Schedule=stopped`. O scheduler para automaticamente qualquer instância no fim do dia útil. Instâncias sem a tag ficam fora do controle — mas como a ResourceRegistrationLambda monitora eventos de tagging, quando qualquer instância receber a tag ela é automaticamente incluída no ciclo de agendamento.

---

## Benefícios além da economia financeira

**Redução da superfície de ataque:** instâncias paradas não aceitam conexões de rede — elas não podem ser exploradas via vulnerabilidades de serviços em execução. Um scheduler que para instâncias de desenvolvimento à noite reduz o risco de um atacante explorar uma vulnerabilidade fora do horário comercial quando ninguém está monitorando.

**Governança de recursos:** a tag `Schedule` serve como evidência de que alguém é responsável por aquele recurso. Recursos sem a tag são candidatos a limpeza — ajuda a combater o problema de "recursos zumbi" em contas AWS.

**Cultura de eficiência:** equipes que usam o scheduler desenvolvem consciência sobre o custo de manter recursos rodando. Isso frequentemente leva a outras iniciativas de otimização — uso de tipos de instância corretos, rightsizing, spot instances para workloads tolerantes a falhas.

**Compliance:** algumas regulamentações (ex: SOC 2) exigem que recursos de não-produção não fiquem acessíveis 24/7. O scheduler pode fazer parte da evidência de compliance.

---

## Quando NÃO usar o scheduler

**Produção com SLA 24/7:** instâncias que atendem usuários finais não devem ser paradas automaticamente. Um bug no scheduler ou na configuração poderia derrubar o serviço.

**Databases com dados não persistidos:** instâncias RDS que usam armazenamento temporário ou configurações específicas de replicação que requerem uptime contínuo.

**Instâncias com jobs longos:** workflows de processamento de dados, treinamento de modelos ML ou compilações longas — parar a instância no meio interrompe o trabalho sem checkpoint.

**Reserved Instances e Savings Plans:** se você já pagou antecipadamente pela capacidade, parar a instância não reduz o custo — o commitment já foi feito. O scheduler faria sentido apenas para instâncias On-Demand ou Spot.
