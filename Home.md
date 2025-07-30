# 🗂️ Índice Geral da Wiki — System HelpDesk

Bem-vindo à Wiki oficial do projeto **System HelpDesk**! Aqui você encontrará a documentação técnica das principais partes do sistema.

---

## ⚡ Componentes Lightning Web Components (LWC)

- [viewerSla](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Lightning-Web-Components#🎯-viewersla) — Exibe barra de progresso com tempo restante do SLA.
- [createCase](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Lightning-Web-Components#🎯-createcase) — Interface para abertura de chamados pelo usuário.
- [editCase](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Lightning-Web-Components) - Componente para atualização de dados

---

## 🧪 Classes de Teste

- [Classes de Teste](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Classes-de-Teste)
  - Testam 100% das regras de negócio.
  - Utilizam dados mockados e reais (`seeAllData`).

---

## 🔁 Apex Triggers

- [Triggers do Sistema](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Apex-Triggers)
  - `CaseTrigger`, `AccountTrigger`, `ContactTrigger`
  - Automatizam validações e cálculos no momento da gravação dos registros.

---

## ⚙️ Classes Apex (Lógica de Negócio)

- [Classes de Lógica de Negócio](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/L%C3%B3gica-de-Neg%C3%B3cio)
  - `CaseControl`, `CalcSLA`, `UpdateSLAScheduler`
  - Implementam regras de negócio, controle de SLA e execuções assíncronas.


---

## 🧭 Aplicativo Lightning

- [Help Desk Portal](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Aplicativo-Lightning)
  - Aplicativo personalizado com navegação centralizada.
  - Contém páginas Lightning com dashboard e componentes LWC como `createCase` e `viewerSla`.

## 🌐 Web-to-Case

- [Integração com Formulários Externos](https://github.com/mtfreitas-dev/SystemHelpDesk/wiki/Web%E2%80%90to%E2%80%90Case)
  - Automatiza a criação de registros `Case` a partir de envios externos.
  - Integra-se com triggers, classes Apex e fluxos para processar os dados recebidos.

