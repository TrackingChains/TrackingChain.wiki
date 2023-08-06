La fase di configurazione può essere divisa in varie categorie come:  
  
* Ink Smartcontract  
* Avvio servizio TriageAPI per Creazione database  
* Seed database  
* Avvio servizi (Pool, Generator e Watcher)  
  
# Ink Smart Contract  
  
Per prima cosa è necessario fare il deploy dello smart contract e procedere alla sua configurazione seguendo i seguenti step:  
1. [Ink SmartContract](https://github.com/TrackingChains/TrackingChain/wiki/Ink-SmartContract)  
1. [Seed Database](https://github.com/TrackingChains/TrackingChain/wiki/Seed-Database)  
1. [Run Services](https://github.com/TrackingChains/TrackingChain/wiki/Run-Services)  
  
Una volta terminato questi passi avrete deployato e configurato lo smartcontract per essere utilizzato da tutti gli Account desiderati.  
Inoltre avrete ottenuto i valori di configurazione BasicWeight, ByteWeight, RefTime, ProofSize che serviranno successivamente nello step di Seed Database.  
  
# Triage API e Creazione Database  
  
Al momento di default viene utilizzato il provider Microsoft SQL Server, per questo motivo tutte le guide faranno riferimento a questo ma è possibile utilizzare uno qualsiasi dei database supportati in questa lista https://learn.microsoft.com/en-us/ef/core/providers  
  
E' possibile installare un Sql Server tramite docker:  
```BASE
docker pull mcr.microsoft.com/mssql/server:2022-latest
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong@Passw0rd" -p 5533:1433 --name sql1 --hostname sql1 -d mcr.microsoft.com/mssql/server:2022-latest
```

Il servizio di "Triage API" è quello che si occupa di gestire tutte le migration in automatico cioè la creazione (nella fase di primo avvio) o le eventuali modifiche alla struttura (in caso di eventuali aggiornamenti dell'applicativo).  
Questa operazione è automatica e verrà eseguita all'avvio del "Triage API", quindi vediamo adesso come si configura e lancia questo servizio.  
  
Download del servizio https://github.com/TrackingChains/TrackingChain/releases/tag/v0.1.0-alpha (attualmente questa è la versione più recente, ma vi consiglio di controllare sempre eventuali nuove versioni rilasciate), la guida si base su un sistema operativo Unix, ma gli step sono i soliti anche per Windows e Mac. Quindi il pacchetto che scarico è [triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz](https://github.com/TrackingChains/TrackingChain/releases/download/v0.1.0-alpha/triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz) abbiamo scelto la selfcontained in questo modo non c'è bisogno di installare il .Net sulla macchina.  
```BASH   
mkdir TrackingChain
cd TrackingChain
wget https://github.com/TrackingChains/TrackingChain/releases/download/v0.1.0-alpha/triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz  
tar xzvf triage-api-v0.1.0-alpha-linuxselfcontained.tar.gz  
cd triage-api-v0.1.0-alpha-linuxselfcontained
```
Adesso dovrete aprire e modifica il file appsettings.json
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Data Source=; Initial Catalog=;Trusted_Connection=True;",
    "UseMigrationScript": true
  }
```  
Nel mio caso voglio creare un database chiamato "TrackingChain" ed il mio Sql Server è raggiungibile all'indirizzo:localhost porta: 5533 (se avete copiato i comandi per l'installazione di sql server su docker) quindi la configurazione sarà:  
```BASH  
"Database": {
    "DbType": "system.data.sqlclient",
    "ConnectionString": "Server=localhost,5533;Database=TrackingChain;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
    "UseMigrationScript": true
  }
```  
Per maggiori informazioni sulle ConnectionString potete consultare https://www.connectionstrings.com/sql-server/  
  
Adesso basterà lanciare il "Triage API":  
```BASH  
./Triage.API
```  

![Triage_01_Executed_Migration](https://github.com/TrackingChains/TrackingChain/assets/58514549/03d4d5ae-5e40-4120-a1c9-260b8728ebdd)

Nella foto è possibile vedere che il servizio è stato lanciato ed ha anche eseguito la Migration Db (che nel caso di primo avvio ha creato il database).
  
Adesso dobbiamo fare il Seed dei dati per avere una configurazione già pronta ed utilizzabile per inserire dati onchain.

Installate il vostro client sql preferito da questa lista https://learn.microsoft.com/en-us/sql/tools/overview-sql-tools?view=sql-server-ver16 per chi avesse windows è caldamene consigliato [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16)  
  
Qua sotto è riportata una configurazione che contente di utilizzare le chain  
* Contract Rococo  
* Shibuya Substrate  
* Shibuya EVM  
* Moonbase EVM  
  
Anche gli account sono già provvisti di abbastanza gas per fare tutte le transazioni di prova, sono mancanti solo della private key a cui va sostituiti i ..... con la specifica private key che per sicurezza ho riportato in un [altra pagina](https://github.com/TrackingChains/TrackingChain/wiki/Configuration-Step-By-Step/) 
  
```SQL

--https://blockscout.com/shibuya/address/0xa0532A56179Eb1677D33709db82de6b5880f23c6
--https://moonbase.moonscan.io/address/0x55D64aB19C01e135b86429D9367DfCEE3EF615a3#code
--https://shibuya.subscan.io/account/aKpb5m5WBvTA164EdZhkYHU1SHBixY4QPnxbekMDUSfUYGd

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
  
Da notareche nelle insert relative alla tabella SmartContract, nella colonna ExtraINfo è presente questo json:  
```json {"InsertTrackSelectorValue":"0x1ba63d86","ProofSize":125952,"RefTime":4793859072,"BasicWeight":14000000000,"ByteWeight":1000000000,"SupportedClient":0,"WaitingSecondsForWatcherTx":90}
```  
Qua sono presenti i valori estratti in fase di deploy degli smartcontract Ink ovvero ProofSize, RefTime, BasicWeight, ByteWeight in questo caso non dovrete fare niente perchè sono già stati inseriti valori corretti.  
  
Quindi se avete già riportato le private key giuste avendole sostituite ai "......" siete pronti per passare alla fase di lancio di tuti gli altri servizi  
  
# Avvio servizzi
