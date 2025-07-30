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

---

### 🚫 Limitações Conhecidas

* O componente depende dos campos personalizados Sla__c, StartService__c, Pause__c, DatePause__c, DateUnpause__c.
* Não há cache de dados, todas as interações disparam leitura e escrita em tempo real.
* A atualização do SLA exige que o usuário tenha permissão para editar o registro Case.

---

## 📷 Visualização

<img width="958" height="272" alt="image" src="https://github.com/user-attachments/assets/2d092de6-3edb-4e0e-a0f8-45ffe4f6908a" />
<img width="968" height="275" alt="image" src="https://github.com/user-attachments/assets/a2c552ec-7ab9-4527-9e8b-73367cd129f0" />

---

### 📡 Fontes de Dados  

#### Wire:
```js
@wire(getRecord, { recordId: '$recordId', fields: [...] }){}
```
## 🎯 createCase

### 📌 Propósito
Permite que os usuários criem novos registros de chamados (Case) diretamente pela interface do Salesforce, com campos customizados e validações básicas.

### 🛠️ Funcionalidades
- Formulário dinâmico para abertura de chamados.
- Validação obrigatória de campos antes do envio.
- Criação automática do registro Case via Apex.
- Feedback visual após a criação (mensagem de sucesso ou erro).

### 🧩 API Pública (@api) - O componente não utiliza nenhuma @api

### 🔁 Fluxo de Ações

Estado Inicial | Ação | Novo Estado | Botão Exibido  
-- | -- | -- | --  
Formulário vazio | Usuário preenche os campos obrigatórios | Campos validados localmente | Criar Chamado  
Campos válidos | Clicar em "Criar Chamado" | Requisição enviada ao Apex | Criar Chamado  
Envio bem-sucedido | Resposta de sucesso do Apex | Formulário limpo + feedback visual | —  
Erro no envio | Resposta de erro do Apex | Mensagem de erro exibida | Criar Chamado

### 🚫 Limitações Conhecidas
- Os campos visíveis estão fixos no código; não há flexibilidade via metadata.
- Não possui tratamento para anexos ou relacionamentos complexos (ex: contatos).
- Depende de permissões para criação de registros do objeto Case.

### 📷 Visualização


### 📡 Fontes de Dados

Apex:

```js

@AuraEnabled
public static Case createCase(String subject, String description, ...) {
    // Lógica de criação do Case
}

```





