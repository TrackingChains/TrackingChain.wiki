## Preface  
  
Lo scopo di questa milestone è quella di mostrare come ogni servizio è in grado di gestire gli errori che si possono verificare nel tempo e di provare ad auto risolversi. In caso di errori persistenti il Tool Admin fornirà gli strumenti per effettuare interventi manuali al fine di sbloccare le transazioni in errore. Inoltre un Alert Service avrà il compito di generare dei report di tutti gli errori ed anomali al fine da avvisare l'amministratore di sistema (a seconda della configurazione tramite email o creando un file).
  
In order to run Milestone 3 sono necessari tutti e 9 i servizi creati. Puoi trovare la guida per installare e configurare i servi a questo link. [COMPLETE GUIDE](https://github.com/TrackingChains/TrackingChain/wiki/Configuration-Step-By-Step). Inoltre con questa milestone è stato creato un nuovo servizio di TransactionMonitor che dovrà essere eseguito succcessivamente proprio per dimostrare il suo funzionamento (per questo motivo non è stato ancora incluso nella guida completa). Qua di seguito sono illustrati i passi da eseguire per dimostrare il funzionamento del recovery
  
### Insert monitor data  
  
Here you will find the [GUIDE](https://github.com/TrackingChains/TrackingChain/wiki/Milestone-2-Guide-to-Demo#insert-monitor-data), questi dati contengono già alcune transazioni andate in errore, e possono essere sfruttate per mostrare come il sistema proverà a gestirle.
  
### Gestione errori e Recovery  
  
E' stata aggiornata la [guida](https://github.com/TrackingChains/TrackingChain/wiki#workflow-tracking) in modo da fornire un ampio dettaglio su tutti i processi e gli stati del Tracking Chain , necessari per comprendere che cosa espettarsi e come risolvere gli errori che si potrebbero presentare.
  
### Run Transaction Monitor Worker Service  
  
1. Download the "Transaction Generator Worker" service from the [releases page](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.3.0-alpha) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.
2. The guide below is based on a Unix operating system, but the same steps can be followed on Windows and Mac.
3. After downloading the package, the file to get is transaction-monitor-worker-v0.3.0-alpha-linuxselfcontained.tar.gz. This package has been chosen as "selfcontained", so you won't need to install the .NET runtime on the machine where the service will run. 

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.3.0-alpha/transaction-monitor-worker-v0.3.0-alpha-linuxselfcontained.tar.gz
tar xzvf transaction-monitor-worker-v0.3.0-alpha-linuxselfcontained.tar.gz
cd transaction-monitor-worker-v0.3.0-alpha-linuxselfcontained
```
  
Once the package has been extracted, you should get a number of files and folders, including the "TransactionMonitor.Worker" service executable and the appsettings.json configuration file.  
  
4. Open and edit the appsettings.json file with the correct configuration for your database:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;"
  }
```  
5. To create a database called "TrackingChain" and configure your SQL server reachable at address localhost on port 5533, you will need to make the following changes:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;"
  }
```  
  
6. Lanciare il "Transaction Monitor":
```BASH  
./TransactionMonitor.Worker
```  
  
There are several configuration options available in the appsettings.json file that can be customized:  
```Json
"ReportSettings": {
  "ReportOutput": "File"
}
```  
* File: Generates a text report.  
* Mail: Sends a report via email.  
* All: Generates both file and email reports.  
  
The FileReportSettings will be used when choosing to create a file-based report:
```Json
"FileReportSettings": {
    "TxCancelReportOutputPath": "",
    "TxFailedReportOutputPath": ""
}
```  
You should specify the path where the generated reports should be saved.  
  
The MailSettings will be used when choosing to create an email-based report:  
```Json
  "MailSettings": {
    "Mail": "<fromemail>",
    "DisplayName": "<displayname>",
    "Password": "<yourpasswordhere>",
    "Host": "smtp.gmail.com",
    "Port": 587
  }
```  
Here, you should provide the credentials for sending emails via SMTP.  
  
Finally, in the Monitor section, you can configure various settings such as the maximum number of errors, timeouts, waiting times, and more:
  
```Json
"Monitor": {
  "FailedReTryTimes": 2,
  "GetMaxCompletedTransaction": 10,
  "GetMaxFailedTransaction": 10,
  "GetMaxUnlockTimeout": 100,
  "IntervalMinutesBetweenTransactionCancelledReport": 1440,
  "IntervalMinutesBetweenTransactionErrorReport": 1440,
  "UnlockUncompletedGeneratorAfterSeconds": 60,
  "UnlockUncompletedWatcherAfterSeconds": 60
}
```    
  * FailedReTryTimes: The maximum number of retry attempts for errors within a Tracking in the Transaction Registry.  
  * GetMaxCompletedTransaction: GetMaxCompletedTransaction: The maximum number of Completed transactions to delete at once by the "Transaction Deleter Worker." This acts as a form of pagination to prevent large deletions in a single process (to distribute the load).  
  * GetMaxFailedTransaction: The maximum number of transactions in locked timeout to unlock at once by the "Transaction Failed Worker." This acts as a form of pagination to prevent large unlocks in a single process (to distribute the load).  
  * GetMaxUnlockTimeout: The maximum number of transactions in locked timeout to unlock at once by the "Transaction Locked Worker." This acts as a form of pagination to prevent large unlocks in a single process (to distribute the load).  
  * IntervalMinutesBetweenTransactionCancelledReport: How often to send the report; by default, it is set to once a day.  
  * IntervalMinutesBetweenTransactionErrorReport: How often to send the report; by default, it is set to once a day.  
  * UnlockUncompletedGeneratorAfterSeconds: The time after which a Tracking in Locked status in the Tracking Pool is considered in timeout.  
  * UnlockUncompletedWatcherAfterSeconds: The time after which a Tracking in Locked status in the Tracking Pending is considered in timeout.  
  
## Services Included in the Monitor  
  
Several services are included within the "Transaction Monitor Worker" that are responsible for monitoring and managing the Trackings:  
  
### Transaction Deleter Worker  
  
This service is responsible for checking all Trackings in Triage/Pool/Pending with Completed=True in order to remove them.  

### Transaction Failed Worker
  
This service is responsible for checking all Trackings in the WaitingToReTry or WaitingToCancel status and processing them based on their status.

### Transaction Locked Worker
  
This service is responsible for checking all Trackings in Pool/Pending that have timed out and unlocking them for reprocessing. Each unlock due to a timeout will increment the error counter.  

### Alert Worker
  
This service generates statistics reports to be sent.  