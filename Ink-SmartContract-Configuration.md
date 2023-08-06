These steps are necessary to obtain the values to insert in the database used by the application to make the transactions massively.

# Get the values you need for your configuration

![SmartContract_07_BasicParamiters](https://github.com/TrackingChains/TrackingChain/assets/58514549/a8a4f02a-745b-4058-8444-82e19faad585)

Fill in the smart contract with the data shown in the photo
  
* Code: 0x0000000000000000000000000000000000000000000000000000000000000000
* DataValue: 0x
* Closed: false
  
After entering these values, mark the values of the fields:
  
* RefTime Limit: 4.793.859.072
* ProofSize Limit: 125.952
  
![SmartContract_08_DepositLimitBasic](https://github.com/TrackingChains/TrackingChain/assets/58514549/e3a0fe2e-57b5-4e30-99c4-83f1957990f5)

It is not necessary to sign the transaction, but this will be used to write down the values
  
* StorageDepositLimit: 6.682.666.644


![SmartContract_09_DataValueParamiters](https://github.com/TrackingChains/TrackingChain/assets/58514549/1b98071b-547c-4aa6-a245-41c9936ad581)

Now change the ValueData field from "0x" to the value: "0x00" and click again on "Call contract" in order to open PolkadotJS for signing the transaction 

![SmartContract_10_DepositLimitDataValue](https://github.com/TrackingChains/TrackingChain/assets/58514549/433c0bf8-4ea9-48e4-bc4e-444c9ab93208)

Also in this case it will not be necessary to sign the transaction, just write down the field again:
  
* StorageDepositLimit: 6.682.999.977

# Calculation of configuration values

In summary, we have saved several parameters

* RefTime Limit: ****4.793.859.072
* ProofSize Limit: ****125.952
* StorageDepositLimit_1: 6.682.666.644   (con il valore 0x)
* StorageDepositLimit_2: 6.682.999.977   (con il valore 0x00)
  
From these data we will have to obtain some parameters necessary for the configuration of the system registry database.
  
1. **BasicWeight**: StorageDepositLimit_1 = **6.682.666.644**  
1. **ByteWeight**: StorageDepositLimit_2 - StorageDepositLimit_1 = **333.333**  
1. **RefTime**: RefTime Limit = **4.793.859.072**  
1. **ProofSize**: ProofSize Limit = **125.952**    


