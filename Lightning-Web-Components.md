# 🧩 Lightning Web Components (LWC)

Esta seção documenta os componentes LWC personalizados desenvolvidos para o projeto **System HelpDesk**. Cada componente possui uma função específica dentro do ciclo de atendimento de chamados (Cases) no sistema.

---

## 🎯 viewerSla

### 📌 Propósito  
Exibe visualmente o tempo restante de SLA de um chamado por meio de uma barra de progresso dinâmica.

---

### 🛠️ Funcionalidades  
- **Barra de progresso com cores dinâmicas** conforme o percentual restante:
  - 🟢 Verde: SLA dentro do prazo.
  - 🟡 Amarelo: SLA próximo do vencimento.
  - 🔴 Vermelho: SLA vencido.
- Atualização dinâmica do SLA ao iniciar, pausar ou retomar o atendimento.

---

### 🧩 API Pública (`@api`)

| Propriedade | Tipo     | Descrição                                 |
|------------|----------|-------------------------------------------|
| `recordId` | `String` | Id do registro de `Case` utilizado no LWC |


--- 

### 🔁 Fluxo de Estados

Estado Inicial | Ação | Novo Estado | Botão Exibido
-- | -- | -- | --
check = false | Iniciar atendimento | check = true | Pause SLA
pause = false | Pausar atendimento | pause = true | Resume Service
pause = true | Retomar atendimento | pause = false | Pause SLA

### 🚫 Limitações Conhecidas

* O componente depende dos campos personalizados Sla__c, StartService__c, Pause__c, DatePause__c, DateUnpause__c.

* Não há cache de dados, todas as interações disparam leitura e escrita em tempo real.

* A atualização do SLA exige que o usuário tenha permissão para editar o registro Case.
---
##📷 Visualização

<img width="958" height="272" alt="image" src="https://github.com/user-attachments/assets/2d092de6-3edb-4e0e-a0f8-45ffe4f6908a" />
<img width="968" height="275" alt="image" src="https://github.com/user-attachments/assets/a2c552ec-7ab9-4527-9e8b-73367cd129f0" />
---

### 📡 Fontes de Dados  

#### Wire:
```js
@wire(getRecord, { recordId: '$recordId', fields: [...] }){}

```js
---
## 🎯 createCase

### 📌 Propósito  
Permite que os usuários criem novos registros de chamados (`Case`) diretamente pela interface do Salesforce, com campos customizados e validações básicas.

---

### 🛠️ Funcionalidades  
- Formulário dinâmico para abertura de chamados.
- Validação obrigatória de campos antes do envio.
- Criação automática do registro `Case` via Apex.
- Feedback visual após a criação (mensagem de sucesso ou erro).

---

### 🧩 API Pública (`@api`)

| Propriedade | Tipo     | Descrição                         |
|------------|----------|-----------------------------------|
| Nenhuma    | —        | O componente não utiliza `@api`. |

---

### 🔁 Fluxo de Ações

Ação do Usuário | Resultado Esperado
-- | --
Preenche os campos obrigatórios | Campos são validados localmente
Clica em "Criar Chamado" | Apex é chamado para criar o registro
Criação bem-sucedida | Mensagem de sucesso é exibida
Erro ao criar chamado | Mensagem de erro é exibida ao usuário

---

### 🚫 Limitações Conhecidas

* Os campos visíveis estão fixos no código; não há flexibilidade via `metadata`.
* Não possui tratamento para anexos ou relacionamentos complexos (ex: contatos).
* Depende de permissões para criação de registros do objeto `Case`.

---

### 📡 Fontes de Dados  

#### Apex:
```apex
@AuraEnabled
public static Case createCase(String subject, String description, ...) {
    // Lógica de criação do Case
}

##📷 Visualização





