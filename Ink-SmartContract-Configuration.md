Questi passaggi sono necessari per ricavare dei valori da inserire nel database utilizzato dall'applicativa per fare le transazione massivamente.

# Ottenere i valori necessari per la configurazione

![SmartContract_07_BasicParamiters](https://github.com/TrackingChains/TrackingChain/assets/58514549/a8a4f02a-745b-4058-8444-82e19faad585)

Compila lo smartcontract con i dati mostrati nella foto  
  
* Code: 0x0000000000000000000000000000000000000000000000000000000000000000
* DataValue: 0x
* Closed: false
  
Dopo aver inserito questi valori segnati i valori dei campi:  
  
* RefTime Limit: 4.793.859.072
* ProofSize Limit: 125.952
  
![SmartContract_08_DepositLimitBasic](https://github.com/TrackingChains/TrackingChain/assets/58514549/e3a0fe2e-57b5-4e30-99c4-83f1957990f5)

Non è necessario firmare la transazione, ma questo servirà ad annotarsi i valori  
  
* StorageDepositLimit: 6.682.666.644


![SmartContract_09_DataValueParamiters](https://github.com/TrackingChains/TrackingChain/assets/58514549/1b98071b-547c-4aa6-a245-41c9936ad581)

Adesso modifica il campo ValueData da "0x" al valore: "0x00" e clicca nuovamente su "Call contract" in modo da far aprire il PolkadotJS per la firma della  transazione  

![SmartContract_10_DepositLimitDataValue](https://github.com/TrackingChains/TrackingChain/assets/58514549/433c0bf8-4ea9-48e4-bc4e-444c9ab93208)

Anche in questo caso non sarà necessario firmare la transazione, basterà annotare nuovamente il campo:  
  
* StorageDepositLimit: 6.682.999.977

# Calcolo dei valori di configurazione

Ricapitolando abbiamo salvato diversi parametri

* RefTime Limit: ****4.793.859.072
* ProofSize Limit: ****125.952
* StorageDepositLimit_1: 6.682.666.644   (con il valore 0x)
* StorageDepositLimit_2: 6.682.999.977   (con il valore 0x00)
  
Da questi dati dovremo ricavare alcuni parametri necessari alla configurazione del database di anagrafica del sistema.
  
1. **BasicWeight**: StorageDepositLimit_1 = **6.682.666.644**  
1. **ByteWeight**: StorageDepositLimit_2 - StorageDepositLimit_1 = **333.333**  
1. **RefTime**: RefTime Limit = **4.793.859.072**  
1. **ProofSize**: ProofSize Limit = **125.952**    


