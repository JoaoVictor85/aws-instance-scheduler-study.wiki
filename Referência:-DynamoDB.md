# Referência: DynamoDB

As 4 tabelas compartilham a mesma configuração de segurança e disponibilidade:
- **Billing:** PAY_PER_REQUEST (paga apenas pelo uso, sem capacidade provisionada)
- **Criptografia:** SSE com KMS Customer Managed Key
- **PITR:** Point-in-Time Recovery habilitado (restauração para qualquer ponto nos últimos 35 dias)

---

## ConfigTable

**Para que serve:** armazena a configuração central da solução — os schedules (horários) e os períodos (blocos de tempo). É a tabela mais lida da solução.

**Schema:**
- Partition Key: `type` (String) — valor `"schedule"` ou `"period"`
- Sort Key: `name` (String) — nome do schedule ou período (ex: `"stopped"`, `"office-hours"`)

**Por que esse schema:** permite buscar todos os schedules (`type = "schedule"`) ou todos os períodos (`type = "period"`) com uma única query por Partition Key, sem varredura completa da tabela.

**DynamoDB Streams habilitado (KEYS_ONLY):** registra apenas as chaves dos itens alterados (não o conteúdo). Permite que outros componentes reajam a mudanças na configuração sem polling constante.

**Exemplo de item de schedule:**
```json
{
  "type": "schedule",
  "name": "stopped",
  "description": "Instances stopped",
  "override_status": "stopped"
}
```

**Exemplo de item de período:**
```json
{
  "type": "period",
  "name": "office-hours",
  "begintime": "09:00",
  "endtime": "17:00",
  "weekdays": "mon-fri"
}
```

---

## StateTable

**Para que serve:** rastreia o último estado conhecido de cada instância por serviço e região. É consultada a cada ciclo de agendamento para detectar transições de estado.

**Schema:**
- Partition Key: `service` (String) — `"ec2"`, `"rds"` ou `"autoscaling"`
- Sort Key: `account-region` (String) — ex: `"123456789-us-east-1"`

**Por que rastrear estado anterior:** o scheduler precisa saber se a instância *mudou* de estado para decidir se deve agir. Sem o estado anterior, o scheduler tentaria parar uma instância que já estava parada — gerando chamadas de API desnecessárias e potencialmente erros.

**Exemplo:** se a StateTable registra que `i-0abc123` estava `stopped` no ciclo anterior e o schedule diz `stopped`, a lógica é `DO_NOTHING` — não há transição de estado. Isso é exatamente o que os logs mostram: `reason: "No schedule state transition detected (prev state: stopped, new state: STOPPED)"`.

---

## ResourceRegistry

**Para que serve:** inventário de todos os recursos que possuem a tag `Schedule`. É a fonte de verdade de *o que* deve ser gerenciado.

**Schema:**
- Partition Key: `account` (String) — ID da conta AWS
- Sort Key: `sk` (String) — chave composta identificando o recurso e serviço

**Como é populada:** automaticamente pela `ResourceRegistrationLambda` quando detecta eventos de tagging via EventBridge. Quando a tag `Schedule` é adicionada a uma instância → ela entra no Registry. Quando a tag é removida → ela sai.

**Por que existe em vez de listar instâncias diretamente:** listar todas as instâncias EC2/RDS/ASG de uma conta a cada 5 minutos seria caro (em termos de chamadas de API) e lento. O Registry funciona como cache — mantém a lista atualizada por eventos, não por polling.

**Impacto no fluxo:** o `SchedulingOrchestratorLambda` lê o ResourceRegistry para saber *para onde* enviar as requisições de scheduling. Se uma instância não está no Registry, o scheduler não sabe que ela existe e nunca a agenda.

---

## MaintenanceWindowTable

**Para que serve:** armazena dados de Maintenance Windows do SSM. Quando uma instância está em janela de manutenção, o scheduler não a para — mesmo que o schedule diga para parar.

**Schema:**
- Partition Key: `account-region` (String) — ex: `"123456789-us-east-1"`
- Sort Key: `name-id` (String) — nome e ID da maintenance window

**Quando é usada:** apenas quando `ENABLE_EC2_SSM_MAINTENANCE_WINDOWS = True` na configuração. Neste projeto, foi mantida como `False` para simplificar.

**Por que existe como tabela separada:** consultar a API do SSM para listar maintenance windows ativas a cada ciclo seria lento. A tabela funciona como cache local — a Lambda consulta o SSM periodicamente e mantém a tabela atualizada, tornando as consultas durante o ciclo de agendamento muito mais rápidas.
