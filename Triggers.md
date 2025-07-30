# 🔁 Triggers Apex

Esta página documenta as **triggers Apex** criadas no projeto **System HelpDesk**. Elas atuam diretamente nos objetos padrão e personalizados da Salesforce, garantindo a execução de regras de negócio automaticamente em resposta a eventos como inserção, atualização ou exclusão de registros.

---

## 📌 Objetivo

As triggers têm como propósito:

- Automatizar processos essenciais sem depender da ação direta do usuário.
- Validar e manipular dados em tempo real.
- Reforçar regras de negócio da aplicação.
- Manter a integridade dos dados nas operações críticas.

---

## ⚙️ Triggers Implementadas

| Trigger            | Evento(s)                              | Função                                                                 |
|--------------------|-----------------------------------------|------------------------------------------------------------------------|
| `CaseTrigger`       | `before insert`, `before update`       | Calcula valores de SLA, valida campos obrigatórios e controla flags de atendimento. |
| `AccountTrigger`    | `before insert`, `before update`       | Valida o CNPJ da conta, impedindo valores inválidos.                   |
| `ContactTrigger`    | `before insert`, `before update`       | Valida o formato dos e-mails de contato, impedindo duplicidade ou erro. |

---

## 🔍 Boas Práticas Utilizadas

- Toda a lógica de negócio é delegada para **handlers separados** (ex: `CaseTriggerHandler`) para manter a trigger enxuta.
- Uso de `Trigger.isInsert`, `Trigger.isUpdate`, `Trigger.isBefore`, `Trigger.isAfter` para controle preciso dos eventos.
- Validação centralizada para facilitar manutenção e testes.

---

## 🧪 Testes

Cada trigger possui uma **classe de teste dedicada**, garantindo que sua lógica seja corretamente executada para todos os cenários esperados.

---

## 🛠️ Exemplo de Estrutura

```apex
trigger CaseTrigger on Case (before insert, before update) {
    if (Trigger.isBefore) {
        if (Trigger.isInsert) {
            CaseTriggerHandler.handleBeforeInsert(Trigger.new);
        }
        if (Trigger.isUpdate) {
            CaseTriggerHandler.handleBeforeUpdate(Trigger.new, Trigger.oldMap);
        }
    }
}

## 📂 Observações Finais
Mantenha as triggers leves e delegue a lógica complexa para classes auxiliares.

Sempre cubra todas as triggers com testes unitários.

A ordem de execução entre triggers não é garantida — evite dependências entre elas.