## Preface  
  
Currently, every transaction is initiated by calling a specific smart contract and is then placed in a 'Pending' state, awaiting the 'Watcher' to verify the positive or negative outcome of the transaction. However, with our latest addition, it is now possible to further customize this process through the 'WaitingForResult' option.

With the 'WaitingForResult' option enabled, the transaction generator will remain in a waiting state until the block is finalized. This eliminates the 'Pending' phase and immediately marks the transaction as 'Completed' or 'Error,' depending on the outcome. This innovative option offers greater flexibility and customization to the transaction management process.

This customization provides a significant advantage because a transaction that remains open until the outcome is completed not only keeps a channel open but also provides immediate feedback. This deviates from the traditional 'Watcher' and 'Pending' approach. In short, you can now choose between these two modes based on specific requirements, ensuring greater control and a better user experience.  
  
This option opens a socket during Tx generation and listens until the block is finalized. It is a feature available exclusively for INK SmartContracts.
  

You can use the [docker-compose](https://github.com/TrackingChains/TrackingChain/blob/main/docker-compose.yml) to run all services. (Note that this time, with the TrageAPI, I ensured that it automatically populates the database with a seed of data ready to run the test. However, some services may encounter errors until the seed is completed. In such a case, simply restarting the container that encountered the error should allow it to start correctly.)  
  
```BASH
docker-compose up
```
  
Below are the steps to demonstrate how to use WaitingForResult mode.
  
### FrontEnd SmartContract Configuration
  
In the WebApp through the ToolAdmin, it is now possible to configure the SmartContract with the "WaitingForResult" mode: 
  
![SmartContractConfig](https://github.com/TrackingChains/TrackingChain/assets/58514549/ea1365fe-bfe0-4435-bb2f-7f30ce982e65)
  
### Generate Tx from WebApp  
  
![GenerateTX_WebAPP](https://github.com/TrackingChains/TrackingChain/assets/58514549/04c61d5f-1275-462c-a897-764aa8d93974)
  
### Generation Tx Worker Logs  
    
After a few seconds, you can check the state within the block where it was inserted in the Tx Generator logs.  
  
![Tx_Generated_Finalized](https://github.com/TrackingChains/TrackingChain/assets/58514549/f2ddea63-53de-457f-8ddf-a36ffa7044ad)
  
### View Database Data  
  
From the database, you can observe that the "TransactionPendings" entry is in Status == 4 (Excluded), while IsCompleted is True. This indicates that the transaction was completed directly by the Tx Generator as soon as the block was finalized. As further evidence, the "TransactionRegistries" shows that the transaction was successfully completed (TransactionStep == 3). You can also notice that the PendingDate in the TransactionRegistries table is set to 0001-01-01 00:00:00.0000000 because that step was excluded.
  
![Database](https://github.com/TrackingChains/TrackingChain/assets/58514549/fe0e461a-e427-4dd3-90aa-f621f8c5547c)
