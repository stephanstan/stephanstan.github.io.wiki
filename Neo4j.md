Create Neo4j instance with docker

[docker-run-neo4j/](https://neo4j.com/developer/docker-run-neo4j/)

````
docker run \
--name testneo4j \
-p7474:7474 -p7687:7687 \
-d \
-v $HOME/neo4j/data:/data \
-v $HOME/neo4j/logs:/logs \
-v $HOME/neo4j/import:/var/lib/neo4j/import \
-v $HOME/neo4j/plugins:/plugins \
--env NEO4J_dbms_connector_https_advertised__address="localhost:7473" \
--env NEO4J_dbms_connector_http_advertised__address="localhost:7474" \
--env NEO4J_dbms_connector_bolt_advertised__address="localhost:7687" \
--env NEO4J_AUTH=neo4j/test \
neo4j:latest
````

````
docker run --name testneo4j -p7474:7474 -p7687:7687 -d -v $HOME/neo4j/data:/data -v $HOME/neo4j/logs:/logs -v $HOME/neo4j/import:/var/lib/neo4j/import -v $HOME/neo4j/plugins:/plugins --env NEO4J_dbms_connector_https_advertised__address="localhost:7473" --env NEO4J_dbms_connector_http_advertised__address="localhost:7474" --env NEO4J_dbms_connector_bolt_advertised__address="localhost:7687" --env NEO4J_AUTH=neo4j/test neo4j:latest
````

````
docker ps
````

````
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED        STATUS         PORTS                                                      NAMES
23605d07e070   neo4j:latest   "/sbin/tini -g -- /d…"   12 hours ago   Up 8 seconds   0.0.0.0:7474->7474/tcp, 7473/tcp, 0.0.0.0:7687->7687/tcp   testneo4j
C:\workspace
````

 we can stop the container (without destroying it) using the command. 
````
docker stop testneo4j 

```` 
To start it again, we can execute 
````
docker start testneo4j
````

we can destroy the old container (after stopping it) using the 
````
docker rm testneo4j
````

in a browser window and enter the url
````
 localhost:7474
````