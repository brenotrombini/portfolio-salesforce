# Triagem automática de chamados (Salesforce Flow)

Automação declarativa, feita só com Flow Builder, que define a prioridade de cada chamado assim que ele é criado. Quando o chamado é urgente, ela também cria uma tarefa de acompanhamento para o responsável. Se a criação da tarefa falhar, o time recebe um aviso por email com o motivo.

**Stack:** Salesforce (Developer Edition) · Flow Builder (Record-Triggered Flows) · Salesforce DX / metadata XML

---

## O problema

Em um time de suporte, a fila de chamados chega sem ordem. Alguém precisa ler cada chamado, decidir o que é urgente e lembrar de agir. Isso é lento, e um cliente importante pode esperar tanto quanto qualquer outro.

## A solução

Dois Flows trabalham em sequência sempre que um **Case** é criado:

1. **`Case_Triage`** define a prioridade e registra o motivo.
2. **`Case_Triage_Task`** cria uma tarefa para o responsável, apenas quando a prioridade for **High**.

### Regras de prioridade

| Prioridade | Quando |
|---|---|
| **High** | A conta é do nível **Gold**, **ou** o assunto contém "urgente", "fora do ar" ou "down" |
| **Medium** | A conta é do nível **Silver** |
| **Low** | Qualquer outro caso |

Cada decisão fica registrada no campo **Triage Notes** do chamado, para que qualquer pessoa entenda por que ele recebeu aquela prioridade.

## Como funciona

```
Chamado criado
      │
      ▼
┌───────────────────────────┐   Flow 1 · antes de salvar (before-save)
│ Case_Triage               │   Decide High / Medium / Low
│ Define Priority           │   e grava Priority + Triage Notes
└─────────────┬─────────────┘
              │ chamado salvo
              ▼
┌───────────────────────────┐   Flow 2 · depois de salvar (after-save)
│ Case_Triage_Task          │   Só roda se Priority = High
│ Create Triage Task        │──── sucesso ──► tarefa criada
└─────────────┬─────────────┘
              │ falha (fault path)
              ▼
        Notify Failure ──► email com a mensagem de erro
```

![Flow Case_Triage](img/flow1-case-triage.png)

![Flow Case_Triage_Task com o caminho de falha](img/flow2-case-triage-task.png)

### Por que dois Flows?

- O **primeiro** muda campos do próprio chamado. Por isso é *before-save*: é mais rápido, porque não precisa de uma segunda gravação no banco.
- O **segundo** cria um registro novo (a tarefa) e precisa do chamado já salvo, para ligar a tarefa a ele. Por isso é *after-save*.
- Como o primeiro roda antes, o segundo já enxerga a prioridade calculada.

### Decisões de projeto

- **Usei objetos padrão (Case, Account, Task) em vez de criar objetos novos.** Aproveita o que a plataforma já oferece, e qualquer administrador Salesforce reconhece a estrutura.
- **Dois campos customizados apenas:** `Account.Customer_Tier__c` (lista restrita: Gold, Silver, Bronze) e `Case.Triage_Notes__c` (texto longo). A lista é *restrita* para impedir valores fora do padrão.
- **Fórmulas no Flow** para o assunto (`"Triage high priority case " & {!$Record.CaseNumber}`) e para o vencimento (`TODAY() + 1`). Mudar a regra depois é editar uma fórmula, não refazer o Flow.
- **Fault path na criação da tarefa.** Sem ele, uma falha apareceria só como erro genérico para o usuário. Com ele, o time recebe o motivo real (`{!$Flow.FaultMessage}`).

## Como testei

Criei chamados de exemplo para cada regra e conferi o resultado na org. Exemplo do caso `00001032` (conta Gold, assunto sem nenhuma palavra-chave):

| Esperado | Resultado |
|---|---|
| Prioridade **High**, porque a conta é Gold | ✅ High |
| **Triage Notes** preenchido com o motivo | ✅ "Priority High: Gold customer or urgent keyword in the subject" |
| Tarefa criada, ligada ao chamado, vencimento no dia seguinte | ✅ "Triage high priority case 00001032" |

![Chamado 00001032 com a prioridade, as notas e a tarefa criada](img/caso-00001032-resultado.png)

**Teste do caminho de falha:** no Debug do Flow, troquei temporariamente o responsável da tarefa por um ID inválido. A criação falhou com `INVALID_CROSS_REFERENCE_KEY` e o Flow seguiu pelo fault path até o `Notify Failure`, como previsto. Depois desfiz a alteração.

## O que aprendi

- **Ordem de execução:** Flows *before-save* rodam antes dos *after-save*, e isso define em qual dos dois colocar cada lógica.
- **Fault path:** é uma segunda saída do elemento, usada quando dá erro. Provocar a falha de propósito é a única forma de saber que ela funciona.
- **Nem todo valor "errado" causa erro.** Meu primeiro teste de falha usou `Banana` como Status da tarefa, e o Salesforce aceitou, porque esse campo não é restrito. Um ID inexistente, esse sim, é sempre recusado.
- **Versões de Flow:** um Flow ativo é somente leitura. Para editar, salvo como nova versão e só ativo quando estiver completo e testado.

## Estrutura do repositório

```
01-triagem-de-chamados/
├── force-app/main/default/
│   ├── flows/
│   │   ├── Case_Triage.flow-meta.xml
│   │   └── Case_Triage_Task.flow-meta.xml
│   └── objects/
│       ├── Account/fields/Customer_Tier__c.field-meta.xml
│       └── Case/fields/Triage_Notes__c.field-meta.xml
├── img/
└── sfdx-project.json
```

## Como implantar em uma org de teste

Precisa do [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) e de uma org Developer Edition ou sandbox.

```bash
sf org login web --alias minha-org
sf project deploy start --source-dir force-app --target-org minha-org
```

Depois do deploy:

1. Em **Setup → Flows**, abra o `Case_Triage_Task` e troque, no elemento `Notify Failure`, o email `seu-email@exemplo.com` por um endereço real.
2. Crie contas com **Customer Tier** preenchido (Gold, Silver, Bronze) e depois chamados para testar cada regra.

> O endereço de email nos metadados é um valor de exemplo. Troque antes de depender do aviso de falha.

## Próximos passos

- Cobrir também as palavras-chave em outros idiomas.
- Trocar as palavras-chave fixas por **Custom Metadata**, para que um administrador altere a lista sem editar o Flow.
- Evoluir para Apex e testes automatizados no [projeto 3](../README.md#projetos).
