## Preface  
  
The purpose of this milestone is to demonstrate how each service can handle errors that may occur over time and attempt to self-resolve them. In the case of persistent errors, the Admin Tool will provide tools for manual interventions to unlock transactions in error. Additionally, an Alert Service will be responsible for generating reports of all errors and anomalies to notify the system administrator (depending on the configuration, either via email or by creating a file).
  
To run Milestone 3, all 9 services created are required. You can find the guide for installing and configuring the services at this link: [COMPLETE GUIDE](https://github.com/TrackingChains/TrackingChain/wiki/Configuration-Step-By-Step). urthermore, with this milestone, a new TransactionMonitor service has been created, which should be executed subsequently to demonstrate its functionality (which is why it has not yet been included in the complete guide). Below are the steps to demonstrate the recovery process:
  
### Error Management and Recovery  
  
The [guide](https://github.com/TrackingChains/TrackingChain/wiki#workflow-tracking) has been updated to provide detailed information on all the processes and states of the Tracking Chain, necessary to understand what to expect and how to resolve any errors that may arise.  
  
### Insert monitor data  
  
You will find the [GUIDE here](https://github.com/TrackingChains/TrackingChain/wiki/Milestone-2-Guide-to-Demo#insert-monitor-data), which already contains some transactions that have encountered errors and can be used to demonstrate how the system will attempt to manage them.  
  
### Demo with SEED Monitor Data  
  
Se hai deciso di eseguire il SEED Monitor dei dati (scelta consigliata perchè testare i casi di recovery non è semplice, in quanto è necessario generare degli errori temporanei che manualmente è difficile da ottenere, quindi fare una demo sarebbe molto difficile), ricordati di non avviare il "Transaction Monitor Worker Service" prima di aver letto questa sezione.  
  
Il primo passo che ti consiglio è di accedere alla Web App nella sezione Monitor, vedrai che ci sono 2 Tracking Pool ed 1 in Triage. La transazione in triage è bloccata dal Tracking che si trova in Pool in quanti entrambi hanno il solito Code e Profile Group, quindi vedrai che appena sbloccata quella, anche il Tracking in Triage andrà avanti. Mentre quelle in Tracking Pool sono bloccate per due motivi diversi, una è rimasta in Locked mentre l'altra ha fallito l'inserimento onchain.  
  
Il motivo per cui il "Transaction Monitor Worker Service" non doveva essere avvito subito era per permetterti di verificare questa situazione dalla WebApp, adesso che è stata verificata puoi lanciarlo e vedrai che una transazione sarà subito sbloccata. Questo perchè il Worker che si occupa delle Transazioni Locked processerà la transazioni e vedrai avanzarla fino ad arrivare in stato completato con successo.  
Per l'altra transazione invece c'è bisogno di un operazione manuale in quanto è finita in Error perchè è stato superato il numero massimo di tentativi. Accedendo sempre dalla WebApp in "Admin Tools" sezione "Tracking Error" sarà mostrata la lista dei Tracking finiti in errore, accedi al dettaglio  e vedrai che avrai la possibilità di decidere che cosa fare.  
  
![TrackingError](https://github.com/TrackingChains/TrackingChain/assets/58514549/ceabfc58-280e-4fce-bd9d-49973b1a4254)  
  
Adesso potrai scegliere se riprovare ad eseguire la transazioen oppure se metterla in cancellata a causa di errore. Ti consigli di partire con "ReTry To Process" in modo da far passare il Tracking in Status WaitingToReTry e noterai che non sarà più visibile nella lista delle "Tracking Error". A questo punto entra in gioco il servizio "Transaction Failed Worker" che valuterà lo stato del Tracking e lo riporterà nel TrackingPool in Status WaitingForWorker. Adesso il "Transaction Generator Worker" troverà il Tracking per essere nuovamente processato e questa volta sarà processato correttamente, e vedrai arrivarlo in status Completed nel Monitor.  
  
Adesso che entrambe le transazioni sono correttamente processate, vedrai che anche il Tracking che si trovava fermo in Triage avanzerà fino ad essere completato.  
  
Se vuoi testare anche il caso di transazione fallita, puoi caricare nuovamente il database dall'inizio e questa volta anzichè scegliere "ReTry To Process" devi selezionare "Cancel for Error" e vedrà che il "Transaction Failed Worker" metterà il Tracking in Status Completed ma con errore.

### Run Transaction Monitor Worker Service  
  
1. Download the "Transaction Monitor Worker" service from the [releases page](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.3.0-alpha) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.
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
  
6. Run "Transaction Monitor":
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