```yaml
version: '3.9'

services:
  trackingdb:
    image: fedec87p/trackdb:m2
    environment:
      MSSQL_SA_PASSWORD: YourStrong@Passw0rd
      ACCEPT_EULA: Y
    ports:
      - "5532:1433"
    networks:
      - mynetwork
  triage:
    image: fedec87p/triage:m2
    ports:
      - "5000:5000"
      - "5001:5001"
    depends_on:
      - trackingdb
    networks:
      - mynetwork    
    entrypoint: [ "dotnet", "Triage.API.dll" ]
  webapp:
    image: fedec87p/webapp:m2
    ports:
      - "5002:80"
      - "5003:443"
    depends_on:
      - triage
    networks:
      - mynetwork    
    entrypoint: [ "dotnet", "TrackingChain.WebApp.dll" ]
  aggregator-pool:
    image: fedec87p/aggregatorpool:m2
    depends_on:
      - triage
    networks:
      - mynetwork    
    entrypoint: [ "dotnet", "AggregatorPool.Worker.dll" ]
  transaction-generator:
    image: fedec87p/generator:m2
    depends_on:
      - triage
    networks:
      - mynetwork    
    entrypoint: [ "dotnet", "TransactionGenerator.Worker.dll" ]
  transaction-watcher:
    image: fedec87p/watcher:m2
    depends_on:
      - triage
    networks:
      - mynetwork    
    entrypoint: [ "dotnet", "TransactionWatcher.Worker.dll" ]
networks:
  mynetwork:

```