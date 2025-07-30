# ⚙️ Classes Apex (Lógica de Negócio)

Esta página documenta as classes Apex que implementam a lógica de negócio personalizada no projeto System HelpDesk. Estas classes interagem diretamente com os dados, garantem a consistência das operações e implementam processos essenciais, como criação de chamados, atualização de SLA e execuções em background.

# 📌 CaseControl

Classe responsável por controlar as operações CRUD no objeto Case e expor métodos para uso em componentes Lightning Web Components (LWC).

## 🔧 Funções principais:

* Criar chamado (createCase****): Recebe dados como e-mail, sobrenome e mensagem para criar um novo Case, relacionando-o ao Contact e à Account correspondentes.

* Atualizar status (updateCaseStatus****): Controla o fluxo de atendimento, incluindo início do SLA, pausas e retomadas, manipulando os campos personalizados:

  * StartService__c
  * Pause__c
  * DatePause__c
  * DateUnpause__c


* Buscar detalhes (getCaseData): Retorna os dados detalhados de um chamado para exibição em LWC.> 

## ⏳ Classes Assíncronas

Estas classes implementam a interface Queueable, permitindo que sejam executadas em segundo plano. São ideais para tarefas longas ou programadas, como a atualização de SLAs.

# ✔ CalcSLA

Classe que recalcula o tempo restante de SLA para todos os chamados em andamento.

## 🛠 Lógica:
Consulta casos com atendimento iniciado (StartService__c = true) e não encerrados.

* Verifica se houve pausas no atendimento.

* Calcula o tempo decorrido considerando interrupções.

* Atualiza o campo Sla__c com o valor ajustado.

## 🧩 Campos usados:

* StartService__c

* Pause__c

* DatePause__c

* DateUnpause__c

* Sla__c

## 📊 Fluxograma:
```js
graph TD
    A[Início] --> B[Seleciona casos ativos]
    B --> C{Caso está pausado?}
    C -- Sim --> D[Calcula tempo de pausa]
    C -- Não --> E[Calcula tempo restante normal]
    D --> F[Subtrai tempo de pausa do SLA]
    E --> F
    F --> G[Atualiza campo Sla__c]
    G --> H[Fim]
```
 
# ✔ UpdateSLAScheduler

Classe Schedulable usada para agendar execuções periódicas da CalcSLA.AScheduler

## 📆 Exemplo de agendamento:

```js
String cron = '0 0 * * * ?'; // Executa a cada hora
System.schedule('Atualiza SLA', cron, new UpdateSLAScheduler());
```

## 📊 Fluxograma:
```js 
graph TD
    A[Horário agendado] --> B[Executa UpdateSLAScheduler]
    B --> C[Chama CalcSLA]
    C --> D[Recalcula SLAs]
```

## 🔁 Relação com Outras Camadas

| Classe               | Função Principal                      | Relacionamentos                                 |
| -------------------- | ------------------------------------- | ----------------------------------------------- |
| `CaseControl`        | CRUD de `Case` + controle de SLA      | Invocada por LWC `createCase` e `viewerSla`     |
| `CalcSLA`            | Recalcula o SLA de casos

