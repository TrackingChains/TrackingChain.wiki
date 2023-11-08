The program configuration can be divided into several categories:
  
# Ink Smart Contract  
  
**NB:** Seed Database provider the already configuration that used already deployed smartcontract, so this section can be skipped as it is not needed. However, it is useful if you want to deploy a new smart contract or use chains that are not present by default. To do this, it is also necessary to generate the Substrate client for the chain, also [following this guide](https://github.com/TrackingChains/TrackingChain/wiki/How-to-support-a-new-Substrate-Chain), so you can skip to [next section](https://github.com/TrackingChains/TrackingChain/wiki/Configuration-Step-By-Step/_edit#triage-api-e-create-database).

First, you need to deploy the smart contract and proceed with its configuration by following the steps below:
1. [Guide Ink SmartContract](https://github.com/TrackingChains/TrackingChain/wiki/Ink-SmartContract) Follow this guide to deploy the smart contract.
2. Finally, run this guide to start the services.
  
Once these steps are completed, the smart contract will be deployed and configured to be used by all desired Accounts. Also, you will get the configuration values, such as BasicWeight, ByteWeight, RefTime and ProofSize, which will be needed for the next step of Seed Database (the scripts are already configured correctly, so you won't need this data unless you are entering a new smartcontract/chain). 
  
# Triage API e Create Database  
**Recommended environment:**  
To simplify the installation and configuration, I recommend installing the Microsoft Sql Server via docker (in the guide exposed with port 5533), while all the other services (Api, WebApplication and Workers) will be on the usual Ubuntu machine. This is because each installation of the service is selfcontained and therefore does not require particular installations or versions of libraries, just run the executable provided on the github repository.  
  ## Install Sql Server
Currently, the default Microsoft SQL Server provider is used, but you can use any of the supported databases in this [list](https://learn.microsoft.com/en-us/ef/core/providers). You can install a SQL Server via Docker using the following commands:

```BASE
docker pull mcr.microsoft.com/mssql/server:2022-latest
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong@Passw0rd" -p 5533:1433 --name sql1 --hostname sql1 -d mcr.microsoft.com/mssql/server:2022-latest
```
  ## Install Triage API Service  
The "Triage API" service plays a fundamental role in the management of automatic migrations, including the creation of the database in the initial start-up phase and any changes to the structure in the event of application updates. This process happens automatically every time you start the "Triage API". Below, we see how to configure and launch this service.
  
1. Download the "Triage API" service from [releases page](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.4.0-alpha) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.
2. The guide below is based on a Unix operating system, but the same steps can be followed on Windows and Mac.
3. After downloading the package, the file to get is triage-api-v0.4.0-alpha-linuxselfcontained.tar.gz. This package has been chosen as "selfcontained", so you won't need to install the .NET runtime on the machine where the service will run. 
  
If you're using Windows or Mac, make sure you adapt the commands according to your operating system. You can use a file extraction tool such as 7-Zip or your system's built-in compression software to extract the contents of the triage-api-v0.4.0-alpha-linuxselfcontained.tar.gz archive.

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.4.0-alpha/triage-api-v0.4.0-alpha-linuxselfcontained.tar.gz  
tar xzvf triage-api-v0.4.0-alpha-linuxselfcontained.tar.gz  
cd triage-api-v0.4.0-alpha-linuxselfcontained
```
  
Once the package has been extracted, you should end up with a number of files and folders, including the "Triage API" service executable and the appsettings.json configuration file.
  
4. Open and edit the appsettings.json file with the correct configuration for your database:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": true,
    "SeedData": true
  }
```  
5. To create a database called "TrackingChain" and configure your SQL server reachable at address localhost on port 5533, you will need to make the following changes: 
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": true,
    "SeedData": false
  }
```  
For more information about ConnectionStrings you can consult https://www.connectionstrings.com/sql-server/
  
6. Launch the "Triage API":
```BASH  
./Triage.API
```  

![Triage_01_Executed_Migration](https://github.com/TrackingChains/TrackingChain/assets/58514549/03d4d5ae-5e40-4120-a1c9-260b8728ebdd)

The photo shows that the service has been launched and has performed the Migrate Db, creating the database during the first start.

Next, proceed with Data Seed to get a ready-to-go setup for onchain data ingestion.
  
## Seed Database
  
Here you will find the [GUIDE for the SEED](https://github.com/TrackingChains/TrackingChain/wiki/Seed-Database)  
  
# Starting services  
## Run Aggregator Pool Worker Service  
  
1. Download the "Aggregator Pool Worker" service from [releases page](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.4.0-alpha) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.
2. The guide below is based on a Unix operating system, but the same steps can be followed on Windows and Mac.
3. After downloading the package, the file to get is aggregator-pool-worker-v0.4.0-alpha-linuxselfcontained.tar.gz. This package has been chosen as "selfcontained", so you won't need to install the .NET runtime on the machine where the service will run.

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.4.0-alpha/aggregator-pool-worker-v0.4.0-alpha-linuxselfcontained.tar.gz
tar xzvf aggregator-pool-worker-v0.4.0-alpha-linuxselfcontained.tar.gz
cd aggregator-pool-worker-v0.4.0-alpha-linuxselfcontained
```
  
Once the package has been extracted, you should end up with a number of files and folders, including the "AggregatorPool.Worker" service executable and the appsettings.json configuration file.
  
4. Open and edit the appsettings.json file with the correct configuration for your database:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": true
  }
```  
5. To create a database called "TrackingChain" and configure your SQL server reachable at address localhost on port 5533, you will need to make the following changes:  
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": true
  }
```  
For more information about ConnectionStrings you can consult https://www.connectionstrings.com/sql-server/

6. Launch the "Aggregator Pool":
```BASH  
./AggregatorPool.Worker
```  
![AggregatorPool_01_Start](https://github.com/TrackingChains/TrackingChain/assets/58514549/1c35bfaa-d456-4816-a3eb-1e5780707af3)

## Run Transaction Generator Worker Service

1. Download the "Transaction Generator Worker" service from the [releases page](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.4.0-alpha) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.
2. The guide below is based on a Unix operating system, but the same steps can be followed on Windows and Mac.
3. After downloading the package, the file to get is transaction-generator-worker-v0.4.0-alpha-linuxselfcontained.tar.gz. This package has been chosen as "selfcontained", so you won't need to install the .NET runtime on the machine where the service will run. 

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.4.0-alpha/transaction-generator-worker-v0.4.0-alpha-linuxselfcontained.tar.gz
tar xzvf transaction-generator-worker-v0.4.0-alpha-linuxselfcontained.tar.gz
cd transaction-generator-worker-v0.4.0-alpha-linuxselfcontained
```
  
Once the package has been extracted, you should get a number of files and folders, including the "TransactionGenerator.Worker" service executable and the appsettings.json configuration file.
  
4. Open and edit the appsettings.json file with the correct configuration for your database:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;"
  },
"ReTryAfterSeconds": 6,
"MaxErrorTime": 5
```  
5. To create a database called "TrackingChain" and configure your SQL server reachable at address localhost on port 5533, you will need to make the following changes, and the Dequeuer::Accounts section has also been added:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;"
  },
"ReTryAfterSeconds": 6,
"MaxErrorTime": 5
"Dequeuer": {
    "Accounts": [
      "1F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "2F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "4F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "5F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "6F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "9F8E591B-6A9C-486E-AB2B-2B42ABBF5B23"
    ]
}
```  
**Dequeuer::Accounts** is an array containing the GUIDs of the accounts configured in the Accounts sql table. This way the service will know that it has to start an instance for each account found. This configuration is necessary to ensure that multiple workers can be started, each with a different account configuration, to avoid excessive overhead on a single machine. The key requirement is that each account has only one unique instance of the process to avoid potential concurrency issues between accounts with the same GUID.  
  
**ReTryAfterSeconds**: In the event of an error, this is the time after which the transaction will be retried.  
  
**MaxErrorTime**: Maximum number of attempts after which the TrackingPool will go into Error status.  
  
6. Run the "Transaction Generator":
```BASH  
./TransactionGenerator.Worker
```    
  
![Generator_01_Start](https://github.com/TrackingChains/TrackingChain/assets/58514549/cc8cb8b9-07a2-431a-addb-b3e87a9555c1)

## Run Transaction Watcher Worker Service

1. Download the "Watcher Worker" service from the [releases page](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.4.0-alpha) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.  
2. The guide below is based on a Unix operating system, but the same steps can be followed on Windows and Mac.
3. After downloading the package, the file to get is transaction-watcher-worker-v0.4.0-alpha-linuxselfcontained.tar.gz. This package has been chosen as "selfcontained", so you won't need to install the .NET runtime on the machine where the service will run. 

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.4.0-alpha/transaction-watcher-worker-v0.4.0-alpha-linuxselfcontained.tar.gz
tar xzvf transaction-watcher-worker-v0.4.0-alpha-linuxselfcontained.tar.gz
cd transaction-watcher-worker-v0.4.0-alpha-linuxselfcontained
```
  
Once the package has been extracted, you should get a number of files and folders, including the "TransactionWatcher.Worker" service executable and the appsettings.json configuration file. 
  
4. Open and edit the appsettings.json file with the correct configuration for your database:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;"
  },
"ReTryAfterSeconds": 6,
"MaxErrorTime": 5
```  
5. To create a database called "TrackingChain" and configure your SQL server reachable at address localhost on port 5533, you will need to make the following changes, and the Dequeuer::Accounts section has also been added:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;"
  },
"ReTryAfterSeconds": 6,
"MaxErrorTime": 5,
  "Checker": {
    "Accounts": [
      "1F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "2F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "4F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "5F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "6F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "9F8E591B-6A9C-486E-AB2B-2B42ABBF5B23"
    ]
  }
```  
**Checker::Accounts** is an array that contains the GUIDs of the accounts configured in the SQL table Account. This way, the service will know that it needs to start an instance for each account found. This configuration is necessary to ensure that multiple workers can be launched, each with a different account configuration, to avoid excessive overload on a single machine. The fundamental requirement is that each account has a unique and exclusive instance of the process to prevent potential concurrency issues among accounts with the same GUID.
  
**ReTryAfterSeconds**: In the event of an error, this is the time after which the transaction will be retried.  
  
**MaxErrorTime**: Maximum number of attempts after which the TrackingPool will go into Error status.  
  
6. Lanciare il "Transaction Watcher":
```BASH  
./TransactionWatcher.Worker
```  

![WatcherStart](https://github.com/TrackingChains/TrackingChain/assets/58514549/302a8051-d3b5-46c6-84f8-18e2f8489c0a)

### Requirement Subscan
The watcher will use the [Subscan](https://www.subscan.io) service to be able to check the status of the transaction performed by the generator Worker, in the configuration file provided there is already an account used for the use of subscan. In the cases of the rococo chain which is not available on Subscan, all transactions once executed will be considered frozen, without any verification of the positive or negative outcome returned by the smart contract (any improvements in this phase are foreseen in the future improvements section and are not are included in these first milestones).
For EVM chains instead there is no need for any scanner and the RPC node will be used to directly obtain the result of the transaction
  
## Run Web Application
  
1. Download the "Web Application" service from [releases page](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.4.0-alpha) on GitHub. Make sure you download the latest version, but always check if there are any new released versions.
2. The guide below is based on a Unix operating system, but the same steps can be followed on Windows and Mac.
3. After downloading the package, the file to get is web-application-v0.4.0-alpha-linuxselfcontained.tar.gz. This package has been chosen as "selfcontained", so you won't need to install the .NET runtime on the machine where the service will run.
  
```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.4.0-alpha/web-application-v0.4.0-alpha-linuxselfcontained.tar.gz
tar xzvf web-application-v0.4.0-alpha-linuxselfcontained.tar.gz
cd web-application-v0.4.0-alpha-linuxselfcontained
```
  
Once the package has been extracted, you should end up with a number of files and folders, including the "WebApplication" service executable and the appsettings.json configuration file.
  
4. Open and edit the appsettings.json file with the correct configuration for your database:
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": false
  }
```  
5. To create a database called "TrackingChain" and configure your SQL server reachable at address localhost on port 5533, you will need to make the following changes:  
```Json
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": false
  }
```  
For more information about ConnectionStrings you can consult https://www.connectionstrings.com/sql-server/

6. Launch the "TrackingChain WebApp":
```BASH  
./TrackingChain.WebApp --urls http://0.0.0.0:12345
```  
![WebApplication_01](https://github.com/TrackingChains/TrackingChain/assets/58514549/21e9095a-bcd1-4de3-ac83-fd69d0dd413c)

![WebApplication_02](https://github.com/TrackingChains/TrackingChain/assets/58514549/e7d39cdc-5109-49de-a8ec-b10e33ce86a3)

# Send TrackingChain requests 
   ## Send request on chain Rococo

If all services have been launched successfully, the Triage API will be listening on the HTTP port http://localhost:5000/ (as shown in the installation photo of the Triage API service). Now, you can send requests using cURL (or the HTTP request generation tool of your preference).

```CURL
curl -X 'POST' \
  'http://localhost:5000/TrackingEntry/Product' \
  -H 'accept: text/plain' \
  -H 'Content-Type: application/json' \
  -d '{
  "code": "CAMICIA",
  "data": "{colore: \"blu\"}",
  "category": "Rococo Ink"
}'
```
* Code: is the product code that needs to be tracked (maximum length 32 bytes).
* Data: is the value associated with the tracked product.
* Category: is the category to which the Tracking will be associated, necessary to determine which smart contract profile to link the transaction (and therefore decide on which chain it should end up).
  
## Send request on chain Shibuya Ink
```CURL
curl -X 'POST' \
  'http://localhost:5000/TrackingEntry/Product' \
  -H 'accept: text/plain' \
  -H 'Content-Type: application/json' \
  -d '{
  "code": "CAMICIA",
  "data": "{colore: \"blu\"}",
  "category": "Shibuya Ink"
}'
```
* Category: Note that only the value has changed as a smart contract found on Shibuya Ink has been associated with this category
  
## Insights
Transactions are designed to be executed in series in case of duplicate CODEs, ensuring the chronological order of Tracking. However, for different CODEs, parallel insertion is used for scalability. That's why multiple Dequeuer::Accounts have been configured in the generator's settings.

## Swagger  
Instead of executing cURL commands, it is possible to use the graphical interface provided by Swagger, which is accessible at http://localhost:5000/.
  
![Triage_Swagger_Insert](https://github.com/TrackingChains/TrackingChain/assets/58514549/ab76c128-200e-41a9-ad51-0ce2eebb445e)
NB: In the example photo the service ran at the address http://localhost:7230
  
## Demo Insert (Milestone 1) Step by Step  
  
You can see how to insert data onchain and verify all steps [HERE](https://github.com/TrackingChains/TrackingChain/wiki/Demo-Step-By-Step)

## Demo FrontEnd Configuration (Milestone 2) Step by Step  
  
You can see how to configure Account, Smartcontract and Profile with [FrontEnd WebApp Guide](https://github.com/TrackingChains/TrackingChain/wiki/Milestone-2-Guide-to-Demo)

## Demo Monitor and Recovery (Milestone 3) Step by Step  
  
You can see how to configure Alert and Recovery settings with [this Guide](https://github.com/TrackingChains/TrackingChain/wiki/Milestone-3-Guide-to-Demo)  
  
## Demo Waiting for Result (Milestone 4) Step by Step  
  
You can see [this Guide](https://github.com/TrackingChains/TrackingChain/wiki/Milestone-4-Guide-to-Demo)