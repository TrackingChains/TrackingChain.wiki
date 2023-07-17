This table contains the records of all smart contracts. 
Currently, only support for EVM is available. In the future, support for Ink is also planned!

* Id: (auto-increment field)
* Address: Address of the smart contract to be used.
* ChainId: ID of the blockchain on which the smart contract is deployed. (For EVM, you can refer to [ChainList](https://chainlist.org/)).
* ChainType: 0 indicates EVM, 1 indicates Substrate.
* Currency: The name of the currency used to pay gas fees (this field will only be displayed in the frontend).
* Name: The name of the smart contract (this field will only be displayed in the frontend).
