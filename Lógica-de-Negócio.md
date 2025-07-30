# ⚙️ Classes Apex (Lógica de Negócio)

Esta página documenta as classes Apex que implementam a lógica de negócio personalizada no projeto System HelpDesk. Estas classes interagem diretamente com os dados, garantem a consistência das operações e implementam processos essenciais, como criação de chamados, atualização de SLA e execuções em background.

## 📌 CaseControl

Classe responsável por controlar as operações CRUD no objeto Case e expor métodos para uso em componentes Lightning Web Components (LWC).

## 🔧 Funções principais:

* Criar chamado (createCase****): Recebe dados como e-mail, sobrenome e mensagem para criar um novo Case, relacionando-o ao Contact e à Account correspondentes.

* Atualizar status (updateCaseStatus****): Controla o fluxo de atendimento, incluindo início do SLA, pausas e retomadas, manipulando os campos personalizados:

* * * * * * StartService__c
* * * * * * Pause__c
* * * * * * DatePause__c
* * * * * * DateUnpause__c


* Buscar detalhes (getCaseData****): Retorna os dados detalhados de um chamado para exibição em LWC.> 