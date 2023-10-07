## Preface  
  
The purpose of this milestone is to demonstrate how each service can handle errors that may occur over time and attempt to self-resolve them. In the case of persistent errors, the Admin Tool will provide tools for manual interventions to unlock transactions in error. Additionally, an Alert Service will be responsible for generating reports of all errors and anomalies to notify the system administrator (depending on the configuration, either via email or by creating a file).
  
To run Milestone 3, all 9 services created are required.  
You can find the guide for installing and configuring the services at this link: [COMPLETE GUIDE](https://github.com/TrackingChains/TrackingChain/wiki/Configuration-Step-By-Step). Furthermore, with this milestone, a new TransactionMonitor service has been created, which should be executed subsequently to demonstrate its functionality (which is why it has not yet been included in the complete guide). 

Or you can use the [docker-compose](https://github.com/TrackingChains/TrackingChain/blob/main/docker-compose.yml) to run all services. (note until the SEED SQL data has been run, some services will fail at startup, therefore start the sql server and the triage API then run the SEED and start the other services)  
```BASH
docker-compose up
```
  
Below are the steps to demonstrate the recovery process
  
### Error Management and Recovery  
  
The [guide](https://github.com/TrackingChains/TrackingChain/wiki#workflow-tracking) has been updated to provide detailed information on all the processes and states of the Tracking Chain, necessary to understand what to expect and how to resolve any errors that may arise.  
  
### Insert monitor data  
  
If you have decided to run the SEED Monitor data (which is recommended because testing recovery cases is not simple, as it requires generating temporary errors that are difficult to achieve manually), remember not to start (or shutdown) the "Transaction Monitor Worker Service" before reading this section.  
  
If you have chosen to use docker-compose you will also need to use [THIS SCRIPT](https://github.com/TrackingChains/TrackingChain/wiki/Seed-Database) to pre-populate the Account, Smartcontract, Profile tables. (Once the SEED SQL has been launched, remember to restart the services, excluding "Transaction Monitor Worker Service").

Now you are ready for insert the Seed Monitor Data and will find the [GUIDE Insert monitor data here](https://github.com/TrackingChains/TrackingChain/wiki/Milestone-2-Guide-to-Demo#insert-monitor-data), which already contains some transactions that have encountered errors and can be used to demonstrate how the system will attempt to manage them.  
  
### Demo with SEED Monitor Data  
  
The first step I recommend is to access the Web App in the Monitor section. You will see that there are 2 Tracking Pool entries and 1 in Triage. The transaction in Triage is blocked by the Tracking entry in the Pool because they both have the same Code and Profile Group. So, as soon as the one in Pool is unblocked, the Triage transaction will progress. The two transactions in Tracking Pool are blocked for two different reasons: one is still locked, while the other has failed to be inserted on-chain.  
  
![TrackingMonitor](https://github.com/TrackingChains/TrackingChain/assets/58514549/998156e0-e1d1-4721-9259-da39c41fdf29)
  
For the Locked transaction, no action will be necessary because when the "Transaction Monitor Worker Service" is started, the locked will be automatically resolved by the "Transaction Locked Worker" service and the transaction will be processed again.  
  
So now you can start the monitor service "Transaction Monitor Worker Service", in order to see the Transaction stopped in Triage progress.  
  
For the transaction in error, manual intervention is needed because it has ended in Error due to exceeding the maximum number of attempts. Access the "Admin Tools" section in the Web App under "Tracking Error," where the list of Tracking entries that have ended in error will be displayed. Access the details, and you will have the option to decide what to do.  
  
![TrackingError](https://github.com/TrackingChains/TrackingChain/assets/58514549/ceabfc58-280e-4fce-bd9d-49973b1a4254)  
  
Now you can choose whether to retry the transaction or cancel it due to an error. I recommend starting with "ReTry To Process" to move the Tracking to the "WaitingToReTry" status. You will notice that it is no longer visible in the "Tracking Error" list. At this point, the "Transaction Failed Worker" service comes into play, which will assess the Tracking's status and return it to the Tracking Pool in "WaitingForWorker" status. Now the "Transaction Generator Worker" will find the Tracking to be processed again, and this time it will be processed correctly, and you will see it reach the "Completed" status in the Monitor.  
  
Now that both transactions are correctly processed, you will see the Tracking that was stuck in Triage progress to completion.  
  
If you want to test the case of a failed transaction, you can reload the database from the beginning. This time, instead of choosing "ReTry To Process," select "Cancel for Error." You will see that the "Transaction Failed Worker" will mark the Tracking as "Completed" but with an error status.
  
Inside the "ReportGenerated" folder present in the folder of the new "Transaction Monitor Worker" service, the report will be generated in File format containing the errors (which with the seed are 1 rows) while the Tracking Cancellation report will be created if it is choice of Cancel the transaction blocked in error.  
  
### Run Transaction Monitor Worker Service  
  
If you have chosen docker-compose these steps are not necessary, but you can still read this part to better understand all the configurations of the new service.
  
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
    "TxCancelReportOutputPath": "ReportGenerated",
    "TxFailedReportOutputPath": "ReportGenerated"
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