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
    
In this section, we will describe in detail all the steps required to take a Transaction from the initial phase (Triage) to the final phase (Completed in Registry), including all possible errors that may occur.  
  
### Triage Step  
  
This phase is the simplest one; a Tracking record remains in Triage until it is set as IsInPool = true. At that point, it means it has been taken over and will be at least in the Pool. When it is instead set as Completed = true, it means it has been processed, and you can proceed to process any subsequent Tracking with the same ProfileGroup and Code (please note that the Code and ProfileGroup pairs advance one after the other and not in parallel to respect the temporal entry order). Completed does not indicate whether it was processed correctly or canceled, only that it has been completely managed. For detailed results, you should refer to the TrackingRegistry. Furthermore, each Completed=True can be removed from the TrackingTriage at any time by the system to free up space and speed up subsequent operations. Triage does not involve error cases to handle since the operations are simple, and the only problem could be an error in sending it to the Pool, leaving IsInPool in a false state. Another issue that might occur is due to incorrect ProfileGroup configuration that has no match with incoming requests. In that case, they would result in errors and would not be saved in the TrackingRegistry table. 

### Pool Step  
  
In this phase, all Trackings are waiting for a Generator Worker Service to insert the Tracking OnChain into the selected SmartContract as defined during the Triage phase. When a worker (associated with an Account) begins processing, it sets Locked = true to prevent concurrent access by other workers/accounts. Several events could occur here, which need to be managed during the Monitor & Recovery phase, such as an unhandled error preventing the onchain transaction from completing but leaving Locked = true forever. In this case, no worker could process the Tracking again. For this reason, "Monitor & Recovery" takes care of unlocking all Trackings with Locked = true that have not had a negative or positive outcome after a configurable amount of time. Another error that might occur is the failure of the onchain transaction due to, for example, issues in reaching endpoints or not having enough gas for fees (or in the worst-case scenario, a blockchain downtime). In all these cases, the transaction will be marked as an error, and an error counter will be incremented. When the error counter reaches the maximum number of errors for the Tracking in the Pool, it will be marked as InError, and no further insertion attempts will be made.  
  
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