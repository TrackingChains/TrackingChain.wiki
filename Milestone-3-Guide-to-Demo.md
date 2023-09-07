## Preface  
  
Lo scopo di questa milestone è quella di mostrare come ogni servizio è in grado di gestire gli errori che si possono verificare nel tempo e di provare ad auto risolversi. In caso di errori persistenti il Tool Admin fornirà gli strumenti per effettuare interventi manuali al fine di sbloccare le transazioni in errore. Inoltre un Alert Service avrà il compito di generare dei report di tutti gli errori ed anomali al fine da avvisare l'amministratore di sistema (a seconda della configurazione tramite email o creando un file).
  
In order to run Milestone 3 sono necessari tutti e 9 i servizi creati. Per questo motivo la guida è stata rivista per includere l'installazione di tutti i servizi, puoi trovarla a questo link [COMPLETE GUIDE](https://github.com/TrackingChains/TrackingChain/wiki/Configuration-Step-By-Step)
  
### Insert monitor data  
  
Here you will find the [GUIDE](https://github.com/TrackingChains/TrackingChain/wiki/Milestone-2-Guide-to-Demo#insert-monitor-data), questi dati contengono già alcune transazioni andate in errore, e possono essere sfruttate per mostrare come il sistema proverà a gestirle.
  
### Gestione errori  
  
Ogni volta che proviamo a fare un operazione come Inserimento della transazione onchain, verifica 
Gli errori di transazione si possono verificare in diversi punti del sistema quali TransactionPool, TransactionPending e TransactionRegistry. 