# 🌐 Web-to-Case

Esta página documenta a implementação do recurso Web-to-Case no projeto System HelpDesk, utilizado para permitir que chamados sejam abertos diretamente por meio de um formulário web externo, como um site institucional ou portal do cliente.

## 🎯 Propósito

O Web-to-Case tem como objetivo facilitar a abertura de chamados por parte dos clientes, convertendo as informações submetidas em formulários web em registros do objeto Case dentro do Salesforce automaticamente.

## ⚙️ Configuração

* Status: Ativado no ambiente Salesforce.
* Email de resposta: Definido para confirmação automática ao cliente.
* Campos obrigatórios: Nome, Email, Assunto, Descrição.
* Validação automática: Feita por regras de negócio e triggers Apex.

## 🧩 Integração

O Web-to-Case gera registros que são processados automaticamente pelas seguintes camadas:

| Camada             | Responsabilidade                                                                 |
|--------------------|----------------------------------------------------------------------------------|
| Triggers (`CaseTrigger`) | Valida campos, define valores padrão e aciona o cálculo de SLA.                  |
| Classe Apex (`CalcSLA`)  | Realiza o cálculo do tempo de resposta baseado nas datas e status do caso.      |
| Fluxos             | Envio de notificações e atualização de campos automáticos.                      |


## 🔁 Relações com Outras Camadas

| Elemento          | Relacionamento                                                |
|-------------------|---------------------------------------------------------------|
| Web-to-Case       | Origem dos chamados criados a partir do portal do cliente.    |
| Triggers Apex     | Tratam os registros logo após sua criação automática.         |
| Classes Apex      | `CalcSLA` é invocada para definir o tempo de atendimento.     |
| Notificações      | E-mails enviados ao cliente após a criação do chamado.        |
