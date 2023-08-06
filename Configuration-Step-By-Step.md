La configurazione del programma può essere suddivisa in diverse categorie:
  
# Ink Smart Contract  
  
Per prima cosa, è necessario eseguire il deploy dello smart contract e procedere alla sua configurazione seguendo i seguenti step:  
1. [Guida Ink SmartContract](https://github.com/TrackingChains/TrackingChain/wiki/Ink-SmartContract) Seguire questa guida per il deploy dello smart contract.  
2. [Guida Seed Database](https://github.com/TrackingChains/TrackingChain/wiki/Seed-Database) Successivamente, seguire questa guida per il seed del database.  
3. [Guida Run Services](https://github.com/TrackingChains/TrackingChain/wiki/Run-Services) Infine, eseguire questa guida per avviare i servizi.  
  
Una volta completati questi passaggi, lo smart contract sarà deployato e configurato per essere utilizzato da tutti gli Account desiderati. Inoltre, otterrete i valori di configurazione, come BasicWeight, ByteWeight, RefTime e ProofSize, che saranno necessari per lo step successivo di Seed Database. 
  
# Triage API e Creazione Database  
  ## Installazione Sql Server
Attualmente, viene utilizzato il provider Microsoft SQL Server di default, ma è possibile utilizzare uno qualsiasi dei database supportati in questa [lista](https://learn.microsoft.com/en-us/ef/core/providers). Potete installare un SQL Server tramite Docker utilizzando i seguenti comandi:

```BASE
docker pull mcr.microsoft.com/mssql/server:2022-latest
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong@Passw0rd" -p 5533:1433 --name sql1 --hostname sql1 -d mcr.microsoft.com/mssql/server:2022-latest
```
  ## Installazione Triage API Service  
Il servizio "Triage API" svolge un ruolo fondamentale nella gestione delle migrazioni automatiche, inclusa la creazione del database nella fase di primo avvio e le eventuali modifiche alla struttura in caso di aggiornamenti dell'applicativo. Questo processo avviene in modo automatico ogni volta che si avvia il "Triage API". Di seguito, vediamo come configurare e lanciare questo servizio.
  
1. Scaricare il servizio "Triage API" dalla [pagina delle release](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.1.0-alpha) su GitHub. Assicurarsi di scaricare la versione più recente, ma controllare sempre se sono disponibili nuove versioni rilasciate.  
2. La guida di seguito si basa su un sistema operativo Unix, ma gli stessi step possono essere seguiti su Windows e Mac.  
3. Dopo aver scaricato il pacchetto, il file da ottenere è triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz. Questo pacchetto è stato scelto come "selfcontained", quindi non sarà necessario installare il runtime .NET sulla macchina in cui verrà eseguito il servizio.  
  
Se state utilizzando Windows o Mac, assicuratevi di adattare i comandi in base al sistema operativo in uso. Potete utilizzare uno strumento di estrazione dei file come 7-Zip o un software di compressione integrato nel sistema per estrarre il contenuto dell'archivio triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz.

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.1.0-alpha/triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz  
tar xzvf triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz  
cd triage-api-v0.1.0-alpha-linuxselfcontained
```
  
Una volta che il pacchetto è stato estratto, dovreste ottenere una serie di file e cartelle, compreso l'eseguibile del servizio "Triage API" ed il file di configurazione appsettings.json.  
  
4. Aprire e modificare il file appsettings.json con la configurazione corretta per il database:
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": true
  }
```  
5. Per creare un database chiamato "TrackingChain" e configurare il tuo server SQL raggiungibile all'indirizzo localhost sulla porta 5533, dovrai apportare le seguenti modifiche:  
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": true
  }
```  
Per maggiori informazioni sulle ConnectionString potete consultare https://www.connectionstrings.com/sql-server/  
  
6. Lanciare il "Triage API":
```BASH  
./Triage.API
```  

![Triage_01_Executed_Migration](https://github.com/TrackingChains/TrackingChain/assets/58514549/03d4d5ae-5e40-4120-a1c9-260b8728ebdd)

La foto mostra che il servizio è stato lanciato e ha eseguito la Migration Db, creando il database durante il primo avvio.

Successivamente, procedere con il Seed dei dati per ottenere una configurazione pronta all'uso per l'inserimento di dati onchain.  
  
## Seed Database
  
Per installare il vostro client SQL preferito, potete scegliere da questa lista: [SQL Tools Overview](https://learn.microsoft.com/en-us/sql/tools/overview-sql-tools?view=sql-server-ver16). Per gli utenti Windows, è caldamente consigliato utilizzare [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16).

Nella configurazione riportata di seguito, utilizziamo diverse chain:
  
Qua sotto è riportata una configurazione che contente di utilizzare le chain  
* Contract Rococo  
* Shibuya Substrate  
* Shibuya EVM  
* Moonbase EVM  
  
Gli account forniti sono già provvisti di abbastanza gas per eseguire tutte le transazioni di prova. Tuttavia, mancano ancora le private key, che andranno sostituite con le specifiche private key riportate in [questa altra pagina](https://github.com/TrackingChains/TrackingChain/wiki/Link-Guid-Key) per garantire la sicurezza.
  
```SQL
-- Astar Test EVM
insert into [Accounts] (Id, ChainWriterAddress, ChainWatcherAddress, PrivateKey) values
('4F8E591B-6A9C-486E-AB2B-2B42ABBF5B23','https://shibuya.blastapi.io/c8707e18-84fe-4b15-9665-a2897c0687df', 'https://shibuya.blastapi.io/c8707e18-84fe-4b15-9665-a2897c0687df', '.........')
insert into [Accounts] (Id, ChainWriterAddress, ChainWatcherAddress, PrivateKey) values
('5F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', 'https://shibuya.blastapi.io/7a2921d5-7c0c-411d-b687-4ba57cfbff25', 'https://shibuya.blastapi.io/7a2921d5-7c0c-411d-b687-4ba57cfbff25', '.........')
insert into [Accounts] (Id, ChainWriterAddress, ChainWatcherAddress, PrivateKey) values
('6F8E591B-6A9C-486E-AB2B-2B42ABBF5B23','https://shibuya.blastapi.io/c8707e18-84fe-4b15-9665-a2897c0687df', 'https://shibuya.blastapi.io/c8707e18-84fe-4b15-9665-a2897c0687df', '.........')
-- Moonbeam Test EVM
insert into [Accounts] (Id, ChainWriterAddress, ChainWatcherAddress, PrivateKey) values
('8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23','https://moonbase-alpha.blastapi.io/11cd5d86-565d-4b84-9cac-84cd08511215', 'https://moonbase-alpha.blastapi.io/11cd5d86-565d-4b84-9cac-84cd08511215', '.........')
insert into [Accounts] (Id, ChainWriterAddress, ChainWatcherAddress, PrivateKey) values
('9F8E591B-6A9C-486E-AB2B-2B42ABBF5B23','https://moonbase-alpha.blastapi.io/4e06bea6-56f2-40e0-a400-2e95f07a87e9', 'https://moonbase-alpha.blastapi.io/4e06bea6-56f2-40e0-a400-2e95f07a87e9', '.........')
-- Astar Test Ink
insert into [Accounts] (Id, ChainWriterAddress, ChainWatcherAddress, PrivateKey) values
('1F8E591B-6A9C-486E-AB2B-2B42ABBF5B23','wss://shibuya.blastapi.io/c8707e18-84fe-4b15-9665-a2897c0687df', 'https://shibuya.api.subscan.io|c5b981ec4efa4ad69a39578e81f1d583', '.........')
-- Contract Rococo Test Ink
insert into [Accounts] (Id, ChainWriterAddress, ChainWatcherAddress, PrivateKey) values
('2F8E591B-6A9C-486E-AB2B-2B42ABBF5B23','wss://rococo-contracts-rpc.polkadot.io', '', '.........')

-- SmartContract
insert into [SmartContract] (Address, ChainNumberId, ChainType, Currency, ExtraInfo, Name) values
('0xa0532A56179Eb1677D33709db82de6b5880f23c6', 81, 0, 'SBY', '{"WaitingSecondsForWatcherTx":90}', 'Shibuya Test Net EVM')
insert into [SmartContract] (Address, ChainNumberId, ChainType, Currency, ExtraInfo, Name) values
('0x55D64aB19C01e135b86429D9367DfCEE3EF615a3', 1287, 0, 'DEV', '{"WaitingSecondsForWatcherTx":90}', 'Moonbase Test Net')
insert into [SmartContract] (Address, ChainNumberId, ChainType, Currency, ExtraInfo, Name) values
('Yo6k7mxeRSK1nA2xrXEXwBruhcqbiMhLVbn3GPyoQUS2vwp', 101, 1, 'SBY', '{"InsertTrackSelectorValue":"0x1ba63d86","ProofSize":125952,"RefTime":4793859072,"BasicWeight":14000000000,"ByteWeight":1000000000,"SupportedClient":0,"WaitingSecondsForWatcherTx":90}', 'Shibuya Test Net INK')
insert into [SmartContract] (Address, ChainNumberId, ChainType, Currency, ExtraInfo, Name) values
('5CiSb6GG9mtpBSDoS52vrQjhmYaRLVKYE7V8rNducjLXma5T', 9420, 1, 'ROC', '{"InsertTrackSelectorValue":"0x1ba63d86","ProofSize":125952,"RefTime":4793859072,"BasicWeight":4999995,"ByteWeight":333333,"SupportedClient":1,"WaitingSecondsForWatcherTx":90}', 'Contract Rococo Test Net INK')

-- Profile
insert into [ProfileGroups] (Id, AggregationCode, Authority, Category, Name, SmartContractId, Priority) values
('8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', NULL, NULL, 'Shibuya EVM', 'EVM Solidity Shibuya', 1, 0)
insert into [ProfileGroups] (Id, AggregationCode, Authority, Category, Name, SmartContractId, Priority) values
('DB909755-29D0-4AA4-8815-C77232743991', NULL, NULL, 'Moonbase EVM', 'EVM Solidity Moonbase', 2, 0)
insert into [ProfileGroups] (Id, AggregationCode, Authority, Category, Name, SmartContractId, Priority) values
('71D944E7-CC29-4CA2-9B4D-78A07A503A52', NULL, NULL, 'Shibuya Ink', 'Substrate Ink Shibuya', 3, 0)
insert into [ProfileGroups] (Id, AggregationCode, Authority, Category, Name, SmartContractId, Priority) values
('51D944E7-CC29-4CA2-9B4D-78A07A503A52', NULL, NULL, 'Rococo Ink', 'Substrate Ink Contract Rococo', 4, 0)

-- Profile Shibuya EVM
insert into [AccountProfileGroup] (AccountId, ProfileGroupId, Priority) values
('4F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', '8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', 0)
insert into [AccountProfileGroup] (AccountId, ProfileGroupId, Priority) values
('5F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', '8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', 0)
insert into [AccountProfileGroup] (AccountId, ProfileGroupId, Priority) values
('6F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', '8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', 0)

-- Profile Moonbase EVM
insert into [AccountProfileGroup] (AccountId, ProfileGroupId, Priority) values
('8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', 'DB909755-29D0-4AA4-8815-C77232743991', 0)
insert into [AccountProfileGroup] (AccountId, ProfileGroupId, Priority) values
('9F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', 'DB909755-29D0-4AA4-8815-C77232743991', 0)

-- Profile Shibuya Ink
insert into [AccountProfileGroup] (AccountId, ProfileGroupId, Priority) values
('1F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', '71D944E7-CC29-4CA2-9B4D-78A07A503A52', 0)

-- Contract Rococo Ink
insert into [AccountProfileGroup] (AccountId, ProfileGroupId, Priority) values
('2F8E591B-6A9C-486E-AB2B-2B42ABBF5B23', '51D944E7-CC29-4CA2-9B4D-78A07A503A52', 0)
```  
  
Da notare che nelle righe relative alla tabella SmartContract, nella colonna "ExtraInfo" è presente un oggetto JSON.
```json 
{
  "InsertTrackSelectorValue": "0x1ba63d86",
  "ProofSize": 125952,
  "RefTime": 4793859072,
  "BasicWeight": 14000000000,
  "ByteWeight": 1000000000,
  "SupportedClient": 0,
  "WaitingSecondsForWatcherTx": 90
}
```  
Qua sono presenti i valori estratti in fase di deploy degli smartcontract Ink ovvero ProofSize, RefTime, BasicWeight, ByteWeight in questo caso non dovrete fare niente perchè sono già stati inseriti valori corretti.  
  
Inoltre, se avete sostituito correttamente le private key mancanti con quelle specificate nella [pagina dedicata](https://github.com/TrackingChains/TrackingChain/wiki/Link-Guid-Key), allora siete pronti per procedere alla fase di lancio degli altri servizi.
  
# Avvio servizi  
   ## Installazione Aggregator Pool Worker Service
  
1. Scaricare il servizio "Aggregator Pool Worker" dalla [pagina delle release](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.1.0-alpha) su GitHub. Assicurarsi di scaricare la versione più recente, ma controllare sempre se sono disponibili nuove versioni rilasciate.  
2. La guida di seguito si basa su un sistema operativo Unix, ma gli stessi step possono essere seguiti su Windows e Mac.  
3. Dopo aver scaricato il pacchetto, il file da ottenere è aggregator-pool-worker-v0.1.0-alpha-linuxselfcontained.tar.gz. Questo pacchetto è stato scelto come "selfcontained", quindi non sarà necessario installare il runtime .NET sulla macchina in cui verrà eseguito il servizio.  

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.1.0-alpha/aggregator-pool-worker-v0.1.0-alpha-linuxselfcontained.tar.gz
tar xzvf aggregator-pool-worker-v0.1.0-alpha-linuxselfcontained.tar.gz
cd aggregator-pool-worker-v0.1.0-alpha-linuxselfcontained
```
  
Una volta che il pacchetto è stato estratto, dovreste ottenere una serie di file e cartelle, compreso l'eseguibile del servizio "AggregatorPool.Worker" ed il file di configurazione appsettings.json.  
  
4. Aprire e modificare il file appsettings.json con la configurazione corretta per il database:
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": true
  }
```  
5. Per creare un database chiamato "TrackingChain" e configurare il tuo server SQL raggiungibile all'indirizzo localhost sulla porta 5533, dovrai apportare le seguenti modifiche:  
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": true
  }
```  
Per maggiori informazioni sulle ConnectionString potete consultare https://www.connectionstrings.com/sql-server/  

6. Lanciare il "Aggregator Pool":
```BASH  
./AggregatorPool.Worker
```  
![AggregatorPool_01_Start](https://github.com/TrackingChains/TrackingChain/assets/58514549/1c35bfaa-d456-4816-a3eb-1e5780707af3)

## Installazione Transaction Generator Worker Service

1. Scaricare il servizio "Transaction Generator Worker" dalla [pagina delle release](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.1.0-alpha) su GitHub. Assicurarsi di scaricare la versione più recente, ma controllare sempre se sono disponibili nuove versioni rilasciate.  
2. La guida di seguito si basa su un sistema operativo Unix, ma gli stessi step possono essere seguiti su Windows e Mac.  
3. Dopo aver scaricato il pacchetto, il file da ottenere è transaction-generator-worker-v0.1.0-alpha-linuxselfcontained.tar.gz. Questo pacchetto è stato scelto come "selfcontained", quindi non sarà necessario installare il runtime .NET sulla macchina in cui verrà eseguito il servizio.  

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.1.0-alpha/transaction-generator-worker-v0.1.0-alpha-linuxselfcontained.tar.gz
tar xzvf transaction-generator-worker-v0.1.0-alpha-linuxselfcontained.tar.gz
cd transaction-generator-worker-v0.1.0-alpha-linuxselfcontained
```
  
Una volta che il pacchetto è stato estratto, dovreste ottenere una serie di file e cartelle, compreso l'eseguibile del servizio "TransactionGenerator.Worker" ed il file di configurazione appsettings.json.  
  
4. Aprire e modificare il file appsettings.json con la configurazione corretta per il database:
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": true
  }
```  
5. Per creare un database chiamato "TrackingChain" e configurare il tuo server SQL raggiungibile all'indirizzo localhost sulla porta 5533, dovrai apportare le seguenti modifiche, inoltre è stata aggiunta anche la sezione Dequeuer::Accounts:  
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": true
  },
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
Dequeuer::Accounts è un array che contiene i GUID degli account configurati nella tabella sql Account. In questo modo il servizio saprà che dovrà avviare un istanza per ogni account trovato. Questa configurazione è necessaria per garantire che più worker possano essere avviati, ognuno con una configurazione di account diversa, in modo da evitare un sovraccarico eccessivo su una singola macchina. Il requisito fondamentale è che ogni account abbia una sola ed esclusiva istanza del processo per evitare potenziali problemi di concorrenza tra gli account con lo stesso GUID.

6. Lanciare il "Transaction Generator":
```BASH  
./TransactionGenerator.Worker
```    
  
![Generator_01_Start](https://github.com/TrackingChains/TrackingChain/assets/58514549/cc8cb8b9-07a2-431a-addb-b3e87a9555c1)

## Installazione Transaction Watcher Worker Worker Service

1. Scaricare il servizio "Watcher Worker" dalla [pagina delle release](https://github.com/TrackingChains/TrackingChain/releases/tag/v0.1.0-alpha) su GitHub. Assicurarsi di scaricare la versione più recente, ma controllare sempre se sono disponibili nuove versioni rilasciate.  
2. La guida di seguito si basa su un sistema operativo Unix, ma gli stessi step possono essere seguiti su Windows e Mac.  
3. Dopo aver scaricato il pacchetto, il file da ottenere è transaction-watcher-worker-v0.1.0-alpha-linuxselfcontained.tar.gz. Questo pacchetto è stato scelto come "selfcontained", quindi non sarà necessario installare il runtime .NET sulla macchina in cui verrà eseguito il servizio.  

```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.1.0-alpha/transaction-watcher-worker-v0.1.0-alpha-linuxselfcontained.tar.gz
tar xzvf transaction-watcher-worker-v0.1.0-alpha-linuxselfcontained.tar.gz
cd transaction-watcher-worker-v0.1.0-alpha-linuxselfcontained
```
  
Una volta che il pacchetto è stato estratto, dovreste ottenere una serie di file e cartelle, compreso l'eseguibile del servizio "TransactionWatcher.Worker" ed il file di configurazione appsettings.json.  
  
4. Aprire e modificare il file appsettings.json con la configurazione corretta per il database:
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": true
  }
```  
5. Per creare un database chiamato "TrackingChain" e configurare il tuo server SQL raggiungibile all'indirizzo localhost sulla porta 5533, dovrai apportare le seguenti modifiche, inoltre è stata aggiunta anche la sezione Dequeuer::Accounts:  
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": true
  },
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
Checker::Accounts è un array che contiene i GUID degli account configurati nella tabella sql Account. In questo modo il servizio saprà che dovrà avviare un istanza per ogni account trovato. Questa configurazione è necessaria per garantire che più worker possano essere avviati, ognuno con una configurazione di account diversa, in modo da evitare un sovraccarico eccessivo su una singola macchina. Il requisito fondamentale è che ogni account abbia una sola ed esclusiva istanza del processo per evitare potenziali problemi di concorrenza tra gli account con lo stesso GUID.

6. Lanciare il "Transaction Watcher":
```BASH  
./TransactionWatcher.Worker
```  
  
# Inviare richieste di TrackingChain  
   ## Inviare richiesta su chain Rococo

Se tutti i servizi sono stati lanciati, il Triage API sarà in ascolto su una porta http://localhost:5000 (vedi foto dell'installazione del servizio Triage API). Adesso sarà possibile inviare richieste tramite curl (o lo strumento che preferite per generare richieste http).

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
* Code: è il codice del prodotto che deve essere tracciato (lunghezz amassima 32 byte)
* Data: è il valore associato al prodotto tracciato
* Category: è la categoria al quale sarà associato il Tracking, necessaria per determinare a quale profilo di smart contract associare la transazione (e quindi decidere anche su quale chain dovrà finire)

## Inviare richiesta su chain Shibuya Ink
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
* Category: Da notareche è cambiato solamente il valore in quanto a questa categoria è stato associato uno smart contract che si trova su Shibuya Ink
  
## Approfondimenti  
Le transazioni sono fatte per essere eseguite in serie in caso di CODE duplicati, in questo modo è garantita l'ordine temporale del Tracking, mentre per CODE diversi si procede con inserimento parallelo in modo da scalare, per questo motivo sono stati configurati più Dequeuer::Accounts nella configurazione del generator.

## Swagger  
Annzichè eseguire le cURL è possibile utilizzare anche l'interfaccia grafica offerta da Swagger, e presente all'inidirizzo  http://localhost:5000


![Triage_Swagger_Insert](https://github.com/TrackingChains/TrackingChain/assets/58514549/ab76c128-200e-41a9-ad51-0ce2eebb445e)
NB: Nella foto in esempio il servizio girava all'indirizzo http://localhost:7230
