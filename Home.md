## Welcome to the TrackingChain wiki!  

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
  
### How does this work  
  
E' importante configurare il sistema affinchè tutte le richieste in ingresso (quindi nel Triage) siano associate al profilo ed account desiderato. In questo modo le richieste di Tracking saranno successivamente inserite nel corretto smartcontract da parte dell'account.  
Per prima cosa si dovrà fare il deploy dello smartcontract nella chain preferita, sia essa una EVM (quindi [EVM Contract](https://github.com/TrackingChains/EVMTrackingChain)) oppure Pallet-Contract (quindi [WASM Contract](https://github.com/TrackingChains/InkTrackingChain)). Una volta che lo smartcontract è stato deploytato ricordati che solamente il creatore potrà utilizzare la funzione di insert tracking, quindi se vuoi che anche altri utenti siano in grado di scrivere, dovrai aggiungere altri utenti come admin ([Function Admin](https://github.com/TrackingChains/InkTrackingChain/blob/cf053d7fc200fce8c75d7baf3f39522916d72518/lib.rs#L109C16-L109C25)).  
Una volta che lo smartcontract è stato deployato dovrà essere aggiunto al sistema, quindi tramite la WebApp accedendo a "Admin Tools" nella section Smartcontract. 
Una volta censito lo smartcontract è il momento di passare al Profilo Group, questo ha il compito di associare le richieste in ingresso nel Triage ad un determinato smart contract. Ti ricordo che il triage prende 3 parametri in ingresso, Code, Value, Category. Code e Value sono la coppia chiave valore che sarà salvata nello smartcontract, mentre la category è utilizzzata dal ProfileGroup. Ogni category deve essere associata ad un ProfileGroup, in caso di richiesta con una category senza ProfileGroup il triage restituirà errore ed il valore sarà salvato. Il profile oltre ad avere il campo Category ha il CodeAggregation e Authority (sono campo che saranno utilizzati in versioni future per offrire calcoli di profili più complessi). Inoltre a livello di ProfileGroup è obbligatorio sselezionare lo SmartContract associato al Profilo. In questo modo quando una richiesta di Triage sarà associata ad un ProfileGroup, automaticamente sarà legata ad uno SmartContract.  
Adesso dobbiamo occuparci di configurare quali Account saranno utilizzati per scrivere operare sugli smartcontract censiti nel nostro applicativo. E' necessario inserire la privatekey usata per firmare le transazioni in ingresso (quindi l'utente dovrà avere ababstanza toke per pagare le gas fee delle transazioni), un ChainWriterAddress ovvero URL dell'endpoint verso il quale inviare le RPC di inserimento ed in fine il ChainWatcherAddress che sarà l'endpoint utilizzato per recuperare i dati statistici della transazione (come il gas consumato, ecc..), per le chain con Pallet-Contract sarà utilizzato Subscan ecco qua un esempio del valore utilizzato "https://shibuya.api.subscan.io|c5b981ec4efa4ad69a39578e81f1d583" oltre all'indirizzo deve essere specificata la KeyApi necessaria per poter chiamare SUbscan, il carattere | indica la divisione tra Url ed ApiKey. In caso di chain EVM basta riportare l'indirizzo utilizzato in ChainWriterAddress. Nel caso di parachains senza supporto a Subscan questo valore dovrà restare vuoto.
