# 🔁 Apex Triggers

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

📌 CaseTrigger

Eventos: before insert, before update

Funções executadas:

Validação de campos obrigatórios: Garante que os campos essenciais estejam preenchidos, como Subject, Status e Origin.

Cálculo de SLA inicial: Ao criar um chamado (before insert), define o valor inicial de SLA com base em lógica de prioridade e data de criação.

Controle de atualização de SLA: Impede atualizações manuais indevidas no campo Sla__c, mantendo consistência com os cálculos automáticos.

Gerenciamento de estados de atendimento: Atualiza flags como StartService__c, Pause__c e datas relacionadas, conforme o andamento do atendimento.

📌 AccountTrigger

Evento: before insert, before update

Funções executadas:

Validação de CNPJ: Verifica se o CNPJ informado está no formato correto e é válido, evitando cadastros duplicados ou inválidos.

Padronização de dados: Converte o CNPJ para um formato uniforme (ex: sem pontos ou traços) antes do salvamento.

📌 ContactTrigger

Evento: before insert, before update

Funções executadas:

Validação de e-mail: Verifica se o e-mail inserido está em formato válido e não contém domínios restritos.

Preenchimento automático de campos auxiliares: Com base no e-mail ou nome, pode preencher campos como AccountId de forma automática.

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