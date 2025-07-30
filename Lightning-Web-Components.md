### 🧩 Lightning Web Components (LWC)

Esta seção documenta os componentes LWC personalizados desenvolvidos para o projeto System HelpDesk. Cada componente possui uma função específica dentro do ciclo de atendimento de chamados (Cases) no sistema.

## 📊 viewerSla


🎯 Propósito
Exibe visualmente o tempo restante de SLA de um chamado por meio de uma barra de progresso dinâmica.

🔧 Funcionalidades
Barra de progresso que muda de cor conforme o tempo restante:

Verde: SLA dentro do prazo.

Amarelo: SLA próximo do vencimento.

Vermelho: SLA vencido.

Calcula dinamicamente o percentual restante de SLA com base no campo personalizado Sla__c.


<img width="970" height="271" alt="image" src="https://github.com/user-attachments/assets/1e65554e-94e4-4cf9-8594-50eef6d596ff" />

