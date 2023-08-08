This table contains the records of all smart contracts.   
  
**Id:** (auto-increment field)  
**Address:** Address of the smart contract to be used.  
**ChainNumberId:** ID of the blockchain on which the smart contract is deployed. (For EVM, you can refer to [ChainList](https://chainlist.org/), For substrate youcan see [Subscan](https://www.subscan.io/)), this field is only an information used to show on froent-end.  
**ChainType:** 0 indicates EVM, 1 indicates Substrate.  
**Currency:** The name of the currency used to pay gas fees (this field will only be displayed in the frontend).  
**ExtraInfo:** Contains the extra info mandatory for specific smart contract.  
**Name:** The name of the smart contract (this field will only be displayed in the frontend).  
  
Example of extra info used for Shibuya chain
```JSON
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
**InsertTrackSelectorValue:** value is take from .json smartcontratc (ABI)  
**WaitingSecondsForWatcherTx:** It's the time to wait after a transaction generated, (usually this value must be at least equal to the time taken by the chain before finalizing the block), but it is usually set to 90 seconds by default.    
**SupportedClient:** The supported values are those present in [here](https://github.com/TrackingChains/TrackingChain/blob/main/src/TrackingChain.Common/Enums/SupportedClient.cs)  
**ProofSize, RefTime, BasicWeight, ByteWeight:** Refer to this [guide](https://github.com/TrackingChains/TrackingChain/wiki/Ink-SmartContract-Configuration)