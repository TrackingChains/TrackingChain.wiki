# Welcome to the TrackingChain wiki!  

![TrackingChainSchema](https://github.com/TrackingChains/TrackingChain/assets/58514549/919aebe1-c0d6-4cbf-bb02-097920863a37)

## Project Overview :page_facing_up:

During this time, I have had the opportunity to work with several companies that wanted to adopt blockchain technology. However, I have observed that they often face challenges that hinder their adoption, mainly due to the following reasons:

 - Difficulties integrating legacy software with blockchain, such as dealing with long confirmation times or scalability issues when handling a large number of transactions. I have personally spoken with clients who need to handle over a million transactions per year, with peaks of thousands of requests per minute.

 - Concerns regarding wallet security, custody, accounting management, and the purchase of tokens for transaction fees.

 - Challenges in querying the blockchain to retrieve or interpret transactions over time, lacking a user-friendly interface.
 
 - High cost of using the blockchain (those who are not familiar with the blockchain world have heard of ethereum and how much it costs to do operations on it)

### Overview

To address these challenges, I have decided to create a web application specifically designed for companies and users who are eager to venture into the world of blockchain. The application aims to bridge the gap between "Web2" and "Web3" by providing a simple API call to feed data into smart contracts, with an immediate response providing a unique identifier.

To achieve this, I am developing a microservices architecture capable of handling millions of requests and scaling to accommodate peak traffic.

My plan involves creating an endpoint that can be accessed from Web2, exclusively responsible for collecting data values to be inserted into a smart contract. Currently, I am focusing on storing key-value pairs; however, I intend to dynamically handle more complex cases in the future. In this way, the Web2 user will be relieved of any concerns regarding the bottleneck presented by the blockchain, as their task will already be completed (which we address through our bridge development), we can manage an unlimited number of requests per second, ensuring a smooth user experience. Upon successful transaction completion, we will send a registration notification to the customer, including all relevant onchain transaction data. Additionally, we will provide a graphical tool enabling users to verify their transactions onchain, ensuring transparency and data correctness.

The application will handle all the necessary infrastructure setup for transaction transmission, including endpoint creation, failed transaction recovery, private key security, among others. The customer's role will be to select the appropriate smart contract type and chain for deployment, based on their future needs. For instance, in the future, certain data inputs may generate NFTs representing the final products, which could be utilized in other contexts through interoperability. Please note that this initial idea will not be present in the alpha version. Furthermore, we can leverage interoperability to store data in backup smart contracts created on secondary blockchains in case the primary chain faces congestion or other issues.

  
![StepTracking](https://github.com/TrackingChains/TrackingChain/assets/58514549/f8f4c074-7bb3-4231-8a02-367b7e781b89)
  
## Configuring Your System for Smart Contract Integration
  
### Introduction:  
It is important to configure the system in such a way that all incoming requests (in the Triage) are associated with the desired profile and account. This will ensure that Tracking requests are subsequently inserted into the correct smart contract by the appropriate account.  
This configuration will allow you to distribute write operations on your SmartContracts among various associated Accounts, ensuring greater load distribution and system resilience.  
  
### Smart Contract Deployment:  
Firstly, you need to deploy the smart contract on the preferred chain, whether it is an EVM ([EVM Contract](https://github.com/TrackingChains/EVMTrackingChain)) or a WASM contract  (Pallet-Contract, [WASM Contract](https://github.com/TrackingChains/InkTrackingChain)). Once the smart contract has been deployed, please note that only the creator will be able to use the tracking insertion function. If you wish to allow other users to write, you will need to add them as administrators ([Function Admin](https://github.com/TrackingChains/InkTrackingChain/blob/cf053d7fc200fce8c75d7baf3f39522916d72518/lib.rs#L109C16-L109C25)).   
  
### Adding the Smart Contract to the System:  
After deploying the smart contract, you will need to add it to the system. You can do this through the WebApp by accessing "Admin Tools" in the Smartcontract section. You will need to specify the smartcontract address, the type (EVM or Ink) and some ExtraInfo documented in detail in the specific sections of the documentation.    
  
### Profile Group Configuration:  
Now it's time to configure the Profile Group, which will associate incoming requests in the Triage with a specific smart contract. Remember that the triage accepts 3 input parameters: Code, Value, and Category. Code and Value represent the key-value pair that will be saved in the smart contract, while Category will be used by the ProfileGroup. Each category must be associated with a ProfileGroup. In the case of a request with a category but no associated ProfileGroup, the triage will return an error, but the value will still be saved. The profile, in addition to Category, also includes CodeAggregation and Authority, fields that will be used in future versions to provide more complex profile calculations. It is also mandatory to select a SmartContract associated with the ProfileGroup. This way, when a Triage request is associated with a ProfileGroup, it will automatically be linked to a SmartContract.  
  
### Configuring Accounts for Writing to Smart Contracts:  
To allow users to write and perform operations on the smart contracts managed by the application, it is necessary to enter the private key used to sign incoming transactions. Users must have enough tokens to cover the gas transaction fees. Additionally, you need to provide a ChainWriterAddress, which is the URL of the endpoint to send insertion RPCs to. Lastly, the ChainWatcherAddress will be used to retrieve transaction statistics data, such as gas consumed. For chains with Pallet-Contract, Subscan will be used. Here is an example of the value used: "[https://shibuya.api.subscan.io|c5b981ec4efa4ad69a39578e81f1d583](https://shibuya.api.subscan.io%7Cc5b981ec4efa4ad69a39578e81f1d583/)". This value includes the address and the necessary KeyApi to call Subscan, with the "|" character indicating the division between the URL and the ApiKey. If you are using an EVM chain, simply provide the address used in ChainWriterAddress. In the case of parachains without Subscan support, leave this value blank.

### Account-ProfileGroup Link Configuration:  
Finally, you need to configure the link between an Account and a Profile through "Link Account to ProfileGroup." This step involves associating an Account with a ProfileGroup, allowing all Accounts associated with the same ProfileGroup to be used for writing to the smart contract associated with the Profile. It is important to note that you can associate multiple Accounts with different ProfileGroups, and a ProfileGroup can have multiple associated Accounts. In this case, the Account that will perform the transaction on the SmartContract will be randomly chosen from those enabled within the ProfileGroup.  
  
### Transaction Generator Worker:  
It is possible to launch multiple instances of the worker, in order to ensure that a single server is not overloaded with work. Each worker will be associated with one or more Accounts responsible for sending transactions. The only requirement is that different running workers are not configured to perform operations with the same Account. This way, you can manage the load on your server by distributing transactions across multiple machines. To configure which Accounts are running on a Worker, simply add the Account ID (visible in the WebApp by accessing the Account details grid) and insert it into the appsettings.json configuration file.  
This service can be configured to retry executing the onchain Transaction in case of failure up to a configurable maximum number of times. Once the maximum number of attempts is reached, the transaction will be blocked and marked as an error. At this point, through the "Admin Tool" in the WebApp, you will need to select the action to take, either to retry the transaction or to mark it as Cancel. It is important to remember that a transaction, until it is Completed or Cancelled, will block the transaction process within the Triage having the same ProfileGroup and Code.

### Transaction Watcher Worker:  
As with the generator, it is possible to configure with the appsettings.json file.
  
## Workflow Tracking  
    
In questa sezione andremo a descrivere nel dettaglio tutti gli step necessari per portare una Transazione dalla fase iniziale (Triage) alla fase finale  (Completed in Registry), illustrando anche tutti i possibili errori che potrebbero verificarsi.  
  
### Triage Step  
  
Questa fase è quella più semplice, un Tracking resta in Triage finchè non viene settato come IsInPool = true. A quel punto significa che è già stata presa in carico e si troverà almeno nella Pool. Quando la invece verrà settata  come Completed = True significa che è stata processata e quindi si potrà procedere ad elaborare l'eventuale Tracking successivo avente il solito ProfileGroup e Code (ti ricordo che la coppia Code e ProfileGroup avanzano una dopo l'altro e non parellalelamente perchè deve essere rispettato l'ordine di ingresso temporale).  
Il Completed non ci indca se è stata elaborata correttamente o annullata, ma solamente che è stata completamente gestita, per sapere nel dettaglio l'esito si deve fare riferimento al TrackingRegistry. Inoltre ogni Completed=True potrà essere eliminato dalla TrackingTrige in qualsiasi momento dal sistema al fine di liberare spazio e velocizzare le successive operazioni.  
Triage non prevede casi di errori da gestire in quanto le operazioni solo poche e semplici, l'unico problema che potrebbe incontrare qualche errori nell'invio in Pool che lascerebbe IsInPool in stato false.  
Altro problema che si potrebbe verificare è a causa di una errata configurazione del ProfileGroup che non ha nessun match con le richieste in ingresso, in quel caso andrebbero in errore e non sarebbero salvate nella tabella TrackingRegistry. 

### Pool Step  
  
In questa fase si trovano tutti Tracking in attesa di un Generator Worker Service che inserisca il Tracking OnChain nello SmartContract selezionato in fase di Triage.  Quando un worker (associato ad un Account) inizia l'elaborazione imposta il Locked = true in questo modo sono evitati accessi concorrenziali da parte di altri worker\account.  Qua potrebbero verificarsi diversi eventi da gestire in fase di Monitor & Recovery, come un errore non gestito che non permette di concludere la transazione onchain ma lascia il Locked = true per sempre, in questo caso nessun Worker potrebbe processare di nuovo il Tracking, per queto motivo il "Monitor & Recovery" si occuperà di sbloccare tutti i Tracking con Locked = true ma che non hanno avuto ne esito negativo ne positivo dopo un totale di tempo configurabile.  
Altro errore  che si potrebbe verificare è il fallimento della transazione onchain dovuta ad esempio a problemi nel raggiungere endpoint oppure perchè non abbiamo gas per le fee (o nella peggiore delle ipotesi per un down della blockchain), in tutti questi casi la transazione verra segnata come finita in errore ed un contatore di errore sarà incrementato. Quando il contatore raggiunge il numero massimo di errori per il Tracking nel Pool, questa verrà segnata come InError e non saranno fatti altri tentativi di inserimento.  
  
Un Tracking nel Pool può avere diversi stati:
  * **WaitingForWorker**: in attesa che un Worker\Account lo prenda in carico  
  * **InProgress**: un Worker\Account sta inserendo il dato onchain
  * **Done**: La fase di Pool è terminata
  * **Error**: E' stato raggiunto il numero massimo di tentativi in seguito ad errori
  
NB: ogni volta che una  transazione va in errore, il tentativo di riprocessarla avviene sempre un delay incrementale sul numero degli errori, ad esempio al primo errore avverrà dopo 6 secondi, al secondo dopo 12 al terzo dopo 18 e così via fino al numero massimo di errore che la bloccherà.
  
Come per il Triage anche qua troiamo il campo Completed con le medesime modlaità di funzionamento.  
  
### Pending Step  
  
Le transazioni che sono state inviate onchain hanno bisngo di alcuni empo tecnici della blockchain per essere elaborate (attesa nel mempool, attesa per finalizzzazione del blocco), durante questa fase i tracking si troveranno in fase di Pending. Per evitare la concorrenza di più Worker\Account è presente anche in questo caso il flag Locked con i medesimi casi di uso e recovery in caso di errore non gestito.  
In casi di errore che si possono verificare sono molteplici (a differenza di quanto visto in Pool), ecco una lista di eventuali errori nel processo di watching del dato on chain:
  
  * **TransactionNotFound**: La transazione che stiamo cercando onchain non è ancora presente.
  * **GetTrasactionReceiptExpection**: Errore nel tentativo di accedere al dato onchain (in caso si smartcontract Ink potrebbero esserci problemi anche nel comunicare con Subscan)
  * **UnableToWatchTransactionOnChain**: Si verifica quando il Worker prova a fare un Watch ma il numero massimo di tentativi è già stato raggiunto.
  
Un Tracking nel Pending può avere diversi stati:
  * **WaitingForWorker**: in attesa che un Worker\Account lo prenda in carico  
  * **InProgress**: un Worker\Account sta controllando il dato onchain
  * **Done**: La fase di Pending è terminata
  * **Error**: E' stato raggiunto il numero massimo di tentativi in seguito ad errori  
  
### Registry 
  
Il TrackingRegistry contiene tutte le anagrafiche complete dei Tracking e non saranno mai cancellati perchè serviranno come storico. Può anche essere considerato uno Step, in quando tutti i Tracking che hanno completato la fase di Pending possiamo considerarli come in status Completed o Registry, infatti è proprio in questo passaggio che i dati presenti nel Triage\Pool\Pending vengono settati come Completed e potranno essere cancellati.
Il campo TransactionStep indica lo status in cui si trova il Tracking in questione:  
  
  * **Triage**
  * **Pool** 
  * **Pending** 
  * **Completed**   
  
Mentre il RegistryStatus ci da un informazione dettagliata dello status corrente a livello di Registry:  
  
  * **InProgress**: Il tracking è in corso e sta passando i vari step (fare riferimento a TransactionStep  per capire in quale si trova)  
  * **SuccessfullyCompleted**: Il tracking è stato completato con successo  
  * **Error**: Ci troviamo attualmente in errore a causa del numero massimo di tentativi raggiungo  
  * **CanceledDueToError**: E' stato deciso di cancellare a causa di errori che non riusciamo a risolvere. (quindi è come se l'operazione fosse stata completata)  
  * **Aborted**: Operazione annullata (sarà implementata in futuri rilasci, ma anche in questo caso l'operazione è considerata completata)  
  * **WaitingToReTry**: Il tracking è in attesa di essere riprocessato a seguito di un errore e siamo in attesa che passi in InProgress  
  * **WaitingToCancel**: Il tracking è stato settato come da cancellare e siamo in attesa che passi in CanceledDueToError  
  
Quando una Tracking finesce in Error a causa del numero massimo di tentativi (che sia a causa del Pool o del Pending), dobbiamo gestire manualmente questa situazione, e scegliere se ritentare la transazione oppure metterla definitivamente in errore. Ad esempio se guardando l'errore capiamo che è dovuto ad un problema di endpoint o di gas insufficente, procederemo a sistemare il problema e poi a riprocessare il Tracking in errore, in questo modo avrà successo, altrimetni se ci rendiamo conto che la transazione non potrà  essere mai completata saremo costretti a metterla in Cancel, ed è qua che entrano in gioco alcuni degli status che abbiamo visto poco fa.  
Tramite la WebApp in "Admin Tools" nella sezione "Tracking Error" sono presenti tutti i Tracking fermi per Error, da qui possiamo decidere l'azione, in caso vogliate riprovare ad eseguarla la transazione si sposterà da Error a WaitingToReTry, a quel punto quando Transaction Failed Worker processerà il Tracking e riprenderà il processo da dove si era bloccato, alcuni esempi:  
  
  * Se l'errore era in fase di Pending per TransactionNotFound allora tornerà in fase di Pool e proverà di nuovo ad inserire OnChain la transazione.
  * Se l'errore era in fase di Pending per GetTrasactionReceiptExpection allora riprenderà la fase di watching per leggere lo status onchain della transazione eseguita.
  * Se l'errore era in fase di Pending per UnableToWatchTransactionOnChain allora sarà scelto uno dei due casi sopra riportati.
  * Se l'errore era in fase di Pool proverà di nuovo ad inserire OnChain la transazione.
  
Lo sblocco manuale dalla sezione "Tracking Error" azzererà il contatore degli errori dello step in cui era finito in Error in modo da consentire nuovamente il processo.  
  
Nota che anche il Tracking Registry ha un proprio contatore degli errori, in quanto è possibile configurare un numero massimo di volte per il quale un Tracking può finire in Tracking Error, superato quel numero, la transazione finirà automaticamente in WaitingToCancel.