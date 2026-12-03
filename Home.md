# AWS Instance Scheduler on AWS — Wiki do Projeto

Bem-vindo à documentação completa deste projeto de estudo. Esta wiki explica **o que foi feito, por que foi feito e o que cada peça da arquitetura representa** — pensada para quem quer entender o projeto em profundidade, não apenas reproduzi-lo.

---

## Navegação

| Página | Conteúdo |
|---|---|
| [Estrutura do Projeto](Estrutura-do-Projeto) | Por que o repositório está organizado assim e o que cada pasta significa |
| [Arquitetura da Solução](Arquitetura-da-Solucao) | Visão geral do fluxo, padrão Hub-and-Spoke e por que cada serviço existe |
| [Etapas de Execução](Etapas-de-Execucao) | O que foi feito em cada etapa, por que e quais serviços foram usados |
| [Referência: Lambda Functions](Referencia-Lambda-Functions) | Cada Lambda, sua função, handler e variáveis de ambiente explicadas |
| [Referência: DynamoDB](Referencia-DynamoDB) | As 4 tabelas, seus schemas e por que cada uma existe |
| [Referência: IAM](Referencia-IAM) | Cada role, cada policy e por que a vinculação foi feita assim |
| [Referência: EventBridge](Referencia-EventBridge) | Buses, regras e por que cada um foi criado |
| [Observabilidade](Observabilidade) | Como monitorar o scheduler no dia a dia sem olhar instância por instância |
| [Custos](Custos) | Quanto custa manter o scheduler vs quanto ele economiza |
| [Evolução: Single para Multi-Account](Evolucao-Multi-Account) | O que mudaria para escalar para um ambiente corporativo com Organizations |
| [Por que Manual vs IaC](Por-que-Manual-vs-IaC) | Valor didático da execução manual e quando usar IaC em produção |
| [Cenários Reais](Cenarios-Reais) | Onde este projeto gera valor real em empresas |
| [Troubleshooting](Troubleshooting) | Erros reais encontrados durante a execução e como foram resolvidos |
