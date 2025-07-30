# 🌐 Aplicativo Lightning: Help Desk Portal

Esta página documenta a criação do aplicativo personalizado Help Desk Portal dentro da plataforma Salesforce, bem como as páginas Lightning criadas para proporcionar uma experiência intuitiva e funcional aos usuários no atendimento de chamados (Cases).

# 🧩 Aplicativo: Help Desk Portal
<img width="1917" height="836" alt="image" src="https://github.com/user-attachments/assets/90c9e57d-fb1e-42fd-9a73-207b084db185" />

## 📌 Propósito

O aplicativo foi criado com o objetivo de centralizar as funcionalidades do sistema de chamados em um único ambiente, permitindo fácil acesso a dashboards e registros.

## 🛠️ Configurações

* Tipo: Lightning App
* Visibilidade: Acesso concedido a perfis específicos relacionados ao atendimento e suporte.
* Itens do menu:
 * Página inicial (Home)
 * Lista de registros de Case
 * Página de Visualização de Case

# 📄 Páginas Lightning Criadas

## 🏠 Página Home
<img width="1902" height="909" alt="image" src="https://github.com/user-attachments/assets/c03e2095-e2ba-404e-a7f3-262967fae9bf" />


## 🎯 Objetivo

Proporcionar uma visão geral dos chamados e acesso rápido às ferramentas principais.

## 📌 Componentes Inclusos:

* Dashboard de chamados: Visão gráfica da distribuição de chamados por status, prioridade e SLA.
* LWC createCase: Componente que permite abrir novos chamados diretamente da página inicial.
* LWC viewerSla: Exibe SLA dos chamados mais recentes para acompanhamento imediato.

## 📋 Página de Visualização de Case

## 🎯 Objetivo

Permitir a visualização detalhada e o gerenciamento do ciclo de vida de um chamado específico.

## 📌 Componentes Inclusos:

* Campos customizados do objeto Case (como StartService__c, Pause__c, Sla__c, etc.)
* LWC viewerSla: Mostra a barra de progresso do SLA em tempo real.

## 🔁 Relações com Outras Camadas

| Elemento           | Relacionamento                                             |
| ------------------ | ---------------------------------------------------------- |
| `createCase` (LWC) | Usa a classe Apex `CaseControl` para criar novos casos     |
| `viewerSla` (LWC)  | Exibe dados calculados por `CalcSLA`                       |
| Lightning Pages    | Configuradas para mostrar os LWCs em contextos específicos |



## 🔗 Veja também:

* [Lightning Web Components](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Lightning-Web-Components)
* [Classes Apex (Lógica de Negócio)](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Apex-logic-classes)