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

<html>
<body>
<!--StartFragment--><html><head></head><body>
Estado Inicial | Ação | Novo Estado | Botão Exibido
-- | -- | -- | --
check = false | Iniciar atendimento | check = true | Pause SLA
pause = false | Pausar atendimento | pause = true | Resume Service
pause = true | Retomar atendimento | pause = false | Pause SLA

</body></html><!--EndFragment-->
</body>
</html>

### 🚫 Limitações Conhecidas

* O componente depende dos campos personalizados Sla__c, StartService__c, Pause__c, DatePause__c, DateUnpause__c.

* Não há cache de dados, todas as interações disparam leitura e escrita em tempo real.

* A atualização do SLA exige que o usuário tenha permissão para editar o registro Case.
---

### 📡 Fontes de Dados  

#### Wire:
```js
@wire(getRecord, { recordId: '$recordId', fields: [...] })





