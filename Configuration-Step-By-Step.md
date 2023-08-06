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

