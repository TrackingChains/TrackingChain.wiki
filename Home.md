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
  
## How does this work  
  
### Introduzione:  
È importante configurare il sistema in modo che tutte le richieste in ingresso (nel Triage) siano associate al profilo e all'account desiderato. Ciò garantirà che le richieste di Tracking vengano successivamente inserite nel contratto intelligente corretto dall'account appropriato.
  
### Deploy dello Smart Contract:  
Innanzitutto, è necessario effettuare il deploy dello smart contract sulla catena preferita, che sia una EVM ([EVM Contract](https://github.com/TrackingChains/EVMTrackingChain)) o un contratto WASM (Pallet-Contract, [WASM Contract](https://github.com/TrackingChains/InkTrackingChain)). Una volta che lo smart contract è stato deployato, tieni presente che solo il creatore potrà utilizzare la funzione di inserimento tracking. Se desideri consentire ad altri utenti di scrivere, dovrai aggiungerli come amministratori ([Function Admin](https://github.com/TrackingChains/InkTrackingChain/blob/cf053d7fc200fce8c75d7baf3f39522916d72518/lib.rs#L109C16-L109C25)).

Aggiunta dello Smart Contract al Sistema:
Dopo aver deployato lo smart contract, dovrai aggiungerlo al sistema. Puoi farlo tramite la WebApp, accedendo a "Admin Tools" nella sezione Smartcontract.
  
### Configurazione del Profilo Group:  
Ora è il momento di configurare il Profilo Group, il quale assocerà le richieste in ingresso nel Triage a uno specifico smart contract. Ricorda che il triage accetta 3 parametri in ingresso: Code, Value e Category. Code e Value rappresentano la coppia chiave-valore che verrà salvata nello smart contract, mentre la Category verrà utilizzata dal ProfileGroup. Ogni category deve essere associata a un ProfileGroup. In caso di richiesta con una category senza ProfileGroup, il triage restituirà un errore, ma il valore verrà comunque salvato. Il profilo, oltre a Category, include anche CodeAggregation e Authority, campi che verranno utilizzati in versioni future per fornire calcoli di profili più complessi. È inoltre obbligatorio selezionare uno SmartContract associato al ProfiloGroup. In questo modo, quando una richiesta di Triage sarà associata a un ProfileGroup, verrà automaticamente collegata a uno SmartContract.
  
### Configurazione degli Account per la Scrittura sugli Smart Contract:  
Per consentire agli utenti di scrivere ed eseguire operazioni sugli smart contract censiti nell'applicativo, è necessario inserire la private key utilizzata per firmare le transazioni in ingresso. Gli utenti devono avere abbastanza token per coprire le fee delle transazioni gas. Inoltre, devi fornire un ChainWriterAddress, ovvero l'URL dell'endpoint a cui inviare le RPC di inserimento. Infine, il ChainWatcherAddress sarà l'endpoint utilizzato per recuperare i dati statistici delle transazioni, come il gas consumato. Per le catene con Pallet-Contract, sarà utilizzato Subscan. Ecco un esempio del valore utilizzato: "[https://shibuya.api.subscan.io|c5b981ec4efa4ad69a39578e81f1d583](https://shibuya.api.subscan.io%7Cc5b981ec4efa4ad69a39578e81f1d583/)". Questo valore include l'indirizzo e la KeyApi necessaria per chiamare Subscan, con il carattere "|" che indica la divisione tra l'URL e l'ApiKey. Se stai utilizzando una catena EVM, basta fornire l'indirizzo utilizzato in ChainWriterAddress. In caso di parachains senza supporto a Subscan, lascia questo valore vuoto.

### Configurazione del Collegamento tra Account e ProfileGroup:  
Infine, è necessario configurare il collegamento tra un Account e un Profilo attraverso il "Link Account to ProfileGroup". Questo passaggio consiste nell'associare un Account a un ProfiloGroup, permettendo così a tutti gli Account associati allo stesso ProfiloGroup di essere utilizzati per scrivere sullo smart contract associato al Profilo. È importante notare che è possibile associare più Account a diversi ProfiloGroup e che un ProfiloGroup può avere più Account associati. In questo caso, l'Account che effettuerà la transazione sullo SmartContract sarà scelto in modo casuale tra quelli abilitati all'interno del ProfiloGroup.  
  
Questa configurazione ti permetterà di distribuire le operazioni di scrittura sui tuoi SmartContract tra vari Account associati, garantendo una maggiore distribuzione del carico e una maggiore resilienza del sistema.  





