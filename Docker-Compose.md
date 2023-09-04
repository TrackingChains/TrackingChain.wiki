```yaml
version: '3.9'

services:
  trackingdb:
    image: fedec87p/trackingdb:devm2
    ports:
      - "5532:1433"
    networks:
      - mynetwork
  triage:
    image: fedec87p/triageapi:latest
    ports:
      - "5000:80"
      - "5001:443"
    depends_on:
      - trackingdb
    networks:
      - mynetwork
  webapp:
    image: fedec87p/trackingchainwebapp:latest
    ports:
      - "12345:12345"
    depends_on:
      - triage
    networks:
      - mynetwork
  aggregator-pool:
    image: fedec87p/aggregatorpoolworker:latest
    depends_on:
      - webapp
    networks:
      - mynetwork
  transaction-generator:
    image: fedec87p/transactiongeneratorworker:latest
    depends_on:
      - aggregator-pool
    networks:
      - mynetwork
  transaction-watcher:
    image: fedec87p/transactionwatcherworker:latest
    depends_on:
      - transaction-generator
    networks:
      - mynetwork
networks:
  mynetwork:

```    
To create the ready-to-use docker just copy the configuration shown in a docker-compose.yml file and then run  
```bash
docker-compose up -d
```
  In some cases the workers may start up too fast and fail to login to the sql server. In that case some login failure logs will be shown for a few seconds. In the next versions a checker will be inserted to wait for the complete loading of the sql server.  
  
By launching this configuration you will have a pre-populated dataset at your disposal. To access the WebApp open the browser and type http://localhost:12345