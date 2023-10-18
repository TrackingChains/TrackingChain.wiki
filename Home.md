# Welcome to the TrackingChain wiki!  

![TrackingChainSchema](https://github.com/TrackingChains/TrackingChain/assets/58514549/919aebe1-c0d6-4cbf-bb02-097920863a37)

## Project Overview :page_facing_up:

Are you looking to integrate blockchain technology into your business but facing challenges like these?

 - **Seamless Integration with Legacy Software:** Many businesses struggle with incorporating blockchain due to issues like long confirmation times and scalability problems when dealing with high transaction volumes. Our software addresses this by providing efficient integration solutions, even for clients handling millions of transactions annually with peaks of thousands of requests per minute.

 - **Wallet Security and Management:** Worried about wallet security, custody, accounting, and token purchase for transaction fees? Our software offers robust solutions to ensure your assets are secure, transactions are streamlined, and accounting is hassle-free.

 - **User-Friendly Blockchain Querying:** Querying the blockchain for transaction history can be complex and unintuitive. Our platform simplifies this process with a user-friendly interface, making it easy to retrieve and interpret transactions over time.
 
 - **Cost-Effective Blockchain Operations:** Concerned about the high costs associated with blockchain, particularly on networks like Ethereum? We've got you covered. Our software helps you optimize costs, ensuring that you get the most out of blockchain technology without breaking the bank.  
  
Experience the benefits of blockchain adoption without the usual hurdles. Join us and revolutionize your business operations today!  
  
### Overview  
  
Introducing our groundbreaking web application designed specifically for businesses and users eager to explore the possibilities of blockchain technology. Our application addresses the challenges encountered when transitioning from "Web2" to "Web3" and simplifies the integration process.  
  
**Seamless Data Feeding to Smart Contracts:**  
Our application offers a straightforward API call for data input into smart contracts. With a single request, users receive an immediate response, complete with a unique identifier. This bridge between "Web2" and "Web3" makes blockchain integration hassle-free.  
  
**Scalable Microservices Architecture:**  
To ensure reliability and scalability, we've adopted a robust microservices architecture capable of handling millions of requests and scaling to accommodate peak traffic seamlessly.  
  
**Efficient Data Collection Endpoint:**  
We've created an exclusive endpoint accessible from "Web2" for collecting data values to be inserted into smart contracts. Initially, we focus on storing key-value pairs, but our platform is designed to handle more complex cases in the future. This approach relieves "Web2" users from blockchain-related concerns, as we manage an unlimited number of requests per second. Once a transaction is successfully completed, customers receive a registration notification containing all relevant on-chain transaction data.  
  
**User-Friendly Verification Tool:**  
Our platform includes a graphical tool allowing users to easily verify their transactions on-chain. Transparency and data accuracy are at the forefront of our design, ensuring users have complete confidence in their blockchain interactions.  
  
**Streamlined Infrastructure Setup:**  
We handle all the intricate details of infrastructure setup for transaction transmission. This includes endpoint creation, failed transaction recovery, and private key security. Customers need only select the appropriate smart contract type and blockchain for deployment based on their future needs.  
  
**Interoperability for Future Possibilities:**  
In the future, our application will enable data inputs to generate NFTs representing final products, opening doors to new possibilities. While this feature won't be available in the alpha version, we plan to leverage interoperability to store data in backup smart contracts on secondary blockchains in case the primary chain experiences congestion or other issues.  
  
Experience a smooth transition into the world of blockchain technology with our user-friendly application. Join us in embracing the future of decentralized solutions and unlock endless possibilities for your business.  
  
## Configuring Your System for Smart Contract Integration
  
### Introduction:  
Efficiently configuring your system is crucial to ensure that all incoming requests in the Triage are associated with the correct profiles and accounts. This association is essential for directing Tracking requests into the appropriate smart contracts, enhancing load distribution, and ensuring system resilience.    
  
### Smart Contract Deployment:  
  
Firstly, you need to deploy the smart contract on the preferred chain, whether it is an EVM () or a WASM contract  (Pallet-Contract, [WASM Contract](https://github.com/TrackingChains/InkTrackingChain)). Once the smart contract has been deployed, please note that only the creator will be able to use the tracking insertion function. If you wish to allow other users to write, you will need to add them as administrators ([Function Admin](https://github.com/TrackingChains/InkTrackingChain/blob/cf053d7fc200fce8c75d7baf3f39522916d72518/lib.rs#L109C16-L109C25)).   
  
### Adding the Smart Contract to the System:  
  
After deploying the smart contract, add it to your system through the WebApp's "Admin Tools" in the Smart Contract section. Specify the smart contract's address, type (EVM or Ink), and provide detailed ExtraInfo as documented in the specific sections of the documentation.  
  
### Profile Group Configuration:  
  
Configure the Profile Group to associate incoming Triage requests with specific smart contracts. Remember that the Triage accepts three input parameters: Code, Value, and Category. Code and Value represent the key-value pair saved in the smart contract, while Category is used by the Profile Group. Each category must be linked to a Profile Group. If a request has a category but no associated Profile Group, the Triage will return an error, but the value will still be saved. Profiles also include Code Aggregation and Authority fields for future complex profile calculations. Additionally, select a Smart Contract associated with the Profile Group. When a Triage request is linked to a Profile Group, it will automatically be associated with a Smart Contract.  
  
### Configuring Accounts for Writing to Smart Contracts:  
  
To enable users to write and perform operations on smart contracts managed by the application, provide the private key used to sign incoming transactions. Users should also have sufficient tokens to cover gas transaction fees. Specify the ChainWriterAddress (the URL endpoint for insertion RPCs) and the ChainWatcherAddress (for transaction statistics retrieval). For chains with Pallet-Contract, Subscan is used. Example value: "https://shibuya.api.subscan.io%7Cc5b981ec4efa4ad69a39578e81f1d583" which includes the address and KeyApi for Subscan. For EVM chains, use the address in ChainWriterAddress. If using parachains without Subscan support, leave this value blank.

### Account-ProfileGroup Link Configuration:  
Associate Accounts with Profiles through "Link Account to Profile Group." This step links an Account with a Profile Group, allowing all Accounts in the same Profile Group to write to the smart contract associated with the Profile. Note that you can associate multiple Accounts with different Profile Groups, and a Profile Group can have multiple associated Accounts. The Account responsible for the transaction within the Profile Group will be chosen randomly.  
  
### Transaction Generator Worker:  
  
Multiple instances of the worker can be launched to distribute work across servers effectively. Each worker is associated with one or more Accounts responsible for sending transactions. Ensure that different workers do not use the same Account to manage server load. Configure worker Accounts by adding the Account ID (found in the WebApp's Account details grid) to the appsettings.json configuration file. The service can be set to retry executing on-chain transactions a configurable number of times. After reaching the maximum attempts, you can take action through the "Admin Tool" in the WebApp, either retrying or marking the transaction as Cancel. Until a transaction is completed or canceled, it will block transactions within the same ProfileGroup and Code in the Triage.  
  
### Transaction Watcher Worker:  
  
Similar to the generator, configure the Transaction Watcher Worker using the appsettings.json file.  
  
## Workflow Tracking  
    
In this detailed guide, we will outline the step-by-step process of moving a transaction from its initial phase (Triage) to its final phase (Completed in the Registry). We will cover each stage, including potential errors that may arise.  

![StepTracking](https://github.com/TrackingChains/TrackingChain/assets/58514549/f8f4c074-7bb3-4231-8a02-367b7e781b89)  
    
### Triage Step  
  
This phase is the simplest one; a Tracking record remains in Triage until it is set as IsInPool = true. At that point, it means it has been taken over and will be at least in the Pool. When it is instead set as Completed = true, it means it has been processed, and you can proceed to process any subsequent Tracking with the same ProfileGroup and Code (please note that the Code and ProfileGroup pairs advance one after the other and not in parallel to respect the temporal entry order). Completed does not indicate whether it was processed correctly or canceled, only that it has been completely managed. For detailed results, you should refer to the TrackingRegistry. Furthermore, each Completed=True can be removed from the TrackingTriage at any time by the system to free up space and speed up subsequent operations. Triage does not involve error cases to handle since the operations are simple, and the only problem could be an error in sending it to the Pool, leaving IsInPool in a false state. Another issue that might occur is due to incorrect ProfileGroup configuration that has no match with incoming requests. In that case, they would result in errors and would not be saved in the TrackingRegistry table.
  
### Pool Step  
  
In this phase, all Trackings are waiting for a Generator Worker Service to insert the Tracking OnChain into the selected SmartContract as defined during the Triage phase. When a worker (associated with an Account) begins processing, it sets Locked = true to prevent concurrent access by other workers/accounts. Several events could occur here, which need to be managed during the Monitor & Recovery phase, such as an unhandled error preventing the onchain transaction from completing but leaving Locked = true forever. In this case, no worker could process the Tracking again. For this reason, "Monitor & Recovery" takes care of unlocking all Trackings with Locked = true that have not had a negative or positive outcome after a configurable amount of time. Another error that might occur is the failure of the onchain transaction due to, for example, issues in reaching endpoints or not having enough gas for fees (or in the worst-case scenario, a blockchain downtime). In all these cases, the transaction will be marked as an error, and an error counter will be incremented. When the error counter reaches the maximum number of errors for the Tracking in the Pool, it will be marked as InError, and no further insertion attempts will be made.  
If WaitingForResult is active for the current smartcontract, then the tx will never end up in Pending because the result will be awaited and controlled directly by the generator. In this case the Tx in Pending will have this value and the Tx that have obtained a positive result will immediately end up in the Completed state.
  
A Tracking in the Pool can have several states:  
  * **WaitingForWorker**: Awaiting a Worker/Account to take charge.  
  * **InProgress**: A Worker/Account is inserting the data on-chain.  
  * **Done**: The Pool phase is complete.  
  * **Error**: The maximum number of attempts has been reached due to errors.  
  
Note: Each time a transaction fails, the retry attempt will occur with an incremental delay based on the number of errors. For example, the first retry will occur after 6 seconds, the second after 12, the third after 18, and so on, until the maximum number of errors is reached, which will block the transaction.  
  
As with Triage, here we also find the Completed field with the same operating modes.  
  
### Pending Step  
  
Transactions that have been sent on-chain need some technical time of the blockchain to be processed (waiting in the mempool, waiting for block finalization). During this phase, the Trackings will be in a Pending state. To avoid the concurrency of multiple Workers/Accounts, the Locked flag is also present in this case, with the same use cases and recovery in case of unhandled errors. Various errors could occur in this process, unlike what we saw in the Pool. Here is a list of potential errors in the watching process of the on-chain data:  
  
  * **TransactionNotFound**: The on-chain transaction we are looking for is not yet present.
  * **GetTrasactionReceiptExpection**: Error attempting to access on-chain data (in the case of Ink smart contracts, there could also be issues communicating with Subscan).
  * **UnableToWatchTransactionOnChain**: Occurs when the Worker tries to watch, but the maximum number of attempts has already been reached.
  * **LockedTimeOut**: Occurs when a Locked has been In Progress or Waiting For Worker status for too long.

  
A Tracking in the Pending phase can have different states:
  * **WaitingForWorker**: Awaiting a Worker/Account to take charge.  
  * **InProgress**: A Worker/Account is checking the on-chain data.   
  * **Done**: The Pending phase is complete.  
  * **Error**: The maximum number of attempts have been reached due to errors.  
  * **Excluded**: If WaitingForResult is active, then the tx will never end up in Pending because the result will be awaited and controlled directly by the generator. In this case the Tx in Pending will have this value.
  
### Registry 
  
The TrackingRegistry contains all the complete records of the Trackings and will never be deleted as it serves as a historical record. It can also be considered a step, as all Trackings that have completed the Pending phase can be considered either Completed or Registry status. During this phase, the data from Triage/Pool/Pending is set as Completed and can be deleted.  
  
The TransactionStep field indicates the status of the Tracking in question:  
  * **Triage**
  * **Pool** 
  * **Pending** 
  * **Completed**   
  
While the RegistryStatus provides detailed information about the current status at the Registry level:  
  
  * **InProgress**: The Tracking is ongoing and passing through various steps (refer to TransactionStep to understand which one it is in).  
  * **SuccessfullyCompleted**: The Tracking has been successfully completed.  
  * **Error**: We are currently in error due to reaching the maximum number of attempts.  
  * **CanceledDueToError**: It has been decided to cancel due to errors that we cannot resolve (so the operation is considered completed).  
  * **Aborted**: Operation aborted (to be implemented in future releases, but in this case, the operation is considered completed).  
  * **WaitingToReTry**: The Tracking is waiting to be reprocessed after an error, and we are waiting for it to move to InProgress.  
  * **WaitingToCancel**: The Tracking has been set to be canceled, and we are waiting for it to move to CanceledDueToError.  
  
When a Tracking ends in an Error due to the maximum number of attempts (whether it's in the Pool or Pending), we need to manage this situation manually and choose whether to retry the transaction or mark it as permanently in error. For example, if we understand from the error that it is due to an endpoint problem or insufficient gas, we will proceed to fix the issue and then reprocess the Tracking in error, which will succeed. Otherwise, if we realize that the transaction can never be completed, we will be forced to cancel it, and this is where some of the statuses we saw earlier come into play.  
Through the WebApp in "Admin Tools" in the "Tracking Error" section, all Trackings stuck in Error are listed. From here, we can decide on the action. If you want to retry the transaction, it will move from Error to WaitingToRetry. At that point, when the Transaction Failed Worker processes the Tracking, it will resume the process from where it left off. Here are some examples:  
    
  * If the error occurred in the Pending phase due to TransactionNotFound, it will return to the Pool phase and attempt to insert the transaction OnChain again.
  * If the error occurred in the Pending phase due to GetTransactionReceiptException, it will resume the watching phase to read the on-chain status of the executed transaction.
  * If the error occurred in the Pending phase due to UnableToWatchTransactionOnChain, one of the two cases mentioned above will be chosen.
  * If the error occurred in the Pool phase, it will attempt to insert the transaction OnChain again.
  
Manual unlocking from the "Tracking Error" section will reset the error counter for the step it ended in Error, allowing the process to proceed again.  
  
Note that the Tracking Registry also has its own error counter, as it is possible to configure a maximum number of times for a Tracking to end up in Tracking Error. Once that number is exceeded, the transaction will automatically move to WaitingToCancel.  
  
### TransactionMonitor Worker  
  
This service groups together the workers responsible for reprocessing transactions in "Tracking Error," unlocking Locked transactions, removing Completed Trackings from Triage/Pool/Pending, and generating summary reports.