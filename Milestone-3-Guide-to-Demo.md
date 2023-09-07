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
  
Ci sono diverse configurazioni a livello di appsettings.json che possono essere personalizzate:  
```Json
"ReportSettings": {
  "ReportOutput": "File"
}
```  
* File: Sarà creato un report di testo  
* Mail: Sarà inviato un report per email  
* All: Report per File e Mail  
  
Il FileReportSettings sarà utilizzato in caso di scelta di creazione del report per file
```Json
"FileReportSettings": {
    "TxCancelReportOutputPath": "",
    "TxFailedReportOutputPath": ""
}
```  
E dovrà indicare il path in cui dovranno essere salvati i report generati.  
  
Il MailSettingssarà utilizzato in caso di scelta di creazione del report per mail
```Json
  "MailSettings": {
    "Mail": "<fromemail>",
    "DisplayName": "<displayname>",
    "Password": "<yourpasswordhere>",
    "Host": "smtp.gmail.com",
    "Port": 587
  }
```  
Qua dovranno essere inseriti le credenziali per inviare le mail tramite SMTP.  
  
Infine tramite la sezione Monitor andremo a stabilire il numero massimo di errori, i timeout, tempi di attesa, ecc..

```Json
"Monitor": {
  "FailedReTryTimes": 2,
  "GetMaxAlert": 5,
  "GetMaxCompletedTransaction": 10,
  "GetMaxFailedTransaction": 10,
  "GetMaxUnlockTimeout": 100,
  "IntervalMinutesBetweenTransactionCancelledReport": 1440,
  "IntervalMinutesBetweenTransactionErrorReport": 1440,
  "UnlockUncompletedGeneratorAfterSeconds": 60,
  "UnlockUncompletedWatcherAfterSeconds": 60
}
```    
  * FailedReTryTimes: Numero massimo di tentativi per errori all'interno di un Tracking nel TransactionRegistry.
  * GetMaxAlert: .
  * GetMaxCompletedTransaction: Numero massimo di transazioni Completed da eliminare per volta da parte del "Transaction Deleter Worker", è una sorta di paginazione per impedire di fare delette troppo grandi per singolo precesso (in modo da distribuire il carico in più volte).
  * GetMaxFailedTransaction: Numero massimo di transazioni in locked timeout da sbloccate per volta da parte del "Transaction Failed Worker", è una sorta di paginazione per impedire di fare sblocchi troppo grandi per singolo precesso (in modo da distribuire il carico in più volte).
  * GetMaxUnlockTimeout: Numero massimo di transazioni in locked timeout da sbloccate per volta da parte del "Transaction Locked Worker", è una sorta di paginazione per impedire di fare sblocchi troppo grandi per singolo precesso (in modo da distribuire il carico in più volte).
  * IntervalMinutesBetweenTransactionCancelledReport: Ogni quanto inviare il report, di default impostato per una volta al giorno.
  * IntervalMinutesBetweenTransactionErrorReport: Ogni quanto inviare il report, di default impostato per una volta al giorno.
  * UnlockUncompletedGeneratorAfterSeconds: Tempo oltre il quale il TrackingPool in Locked è considerato in timeout.
  * UnlockUncompletedWatcherAfterSeconds: Tempo oltre il quale il TrackingPending in Locked è considerato in timeout.
