[DockerCompose File](https://github.com/TrackingChains/TrackingChain/blob/main/docker-compose.yml)

To create the ready-to-use docker just copy the configuration shown in a docker-compose.yml file and then run  
```bash
docker-compose up -d
```
  In some cases the workers may start up too fast and fail to login to the sql server. In that case some login failure logs will be shown for a few seconds. In the next versions a checker will be inserted to wait for the complete loading of the sql server.  
  
By launching this configuration you will have a pre-populated dataset at your disposal. To access the WebApp open the browser and type http://localhost:12345  
  
In case of use of Seed data it is recommended (as specified in the detail in the guide to milestone 3) to turn off all services except trackingdb and triage. Enter the SEED SQL data and then start the other services.
