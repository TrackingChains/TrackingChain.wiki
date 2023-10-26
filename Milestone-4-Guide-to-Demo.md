## Preface  
  
Currently, every transaction is initiated by calling a specific smart contract and is then placed in a 'Pending' state, awaiting the 'Watcher' to verify the positive or negative outcome of the transaction. However, with our latest addition, it is now possible to further customize this process through the 'WaitingForResult' option.

With the 'WaitingForResult' option enabled, the transaction generator will remain in a waiting state until the block is finalized. This eliminates the 'Pending' phase and immediately marks the transaction as 'Completed' or 'Error,' depending on the outcome. This innovative option offers greater flexibility and customization to the transaction management process.

This customization provides a significant advantage because a transaction that remains open until the outcome is completed not only keeps a channel open but also provides immediate feedback. This deviates from the traditional 'Watcher' and 'Pending' approach. In short, you can now choose between these two modes based on specific requirements, ensuring greater control and a better user experience.  
  
### FrontEnd SmartContract Configuration  
  
In the WebApp through the ToolAdmin, it is now possible to configure the SmartContract with the "WaitingForResult" mode: 
  
![SmartContractConfig](https://github.com/TrackingChains/TrackingChain/assets/58514549/ea1365fe-bfe0-4435-bb2f-7f30ce982e65)
  
### Logs FrontEnd SmartContract Configuration  
  
