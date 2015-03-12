To generate and insert a social network into Graphity follow these steps:

1. generate a bootstrap request log `bootstrap.log` via `AsyncClient`,

 e.g. 10,000,000 requests using the default write benchmark config.

      $ mvn exec:java -Dexec.args="bootstrap 10000000 src/main/resources/client-write-config.properties"

2. bulk load bootstrap request log into cluster (details below)


After these steps the cluster is filled with data and ready for read benchmarks.

## Bulk load bootstrap request log into cluster
### Neo4j
Graphity@Neo4j has a bootstrap class to bulk load a social network into a single node.
Follow the steps below to have the data available in each cluster node.

1. stop Neo4j on all cluster nodes

2. wipe Neo4j data on all cluster nodes

3. bulk load bootstrap request log via `Neo4jBootstrapper` on master node

        $ mvn exec:java -Dexec.args="../bachelor-thesis/bootstrap.log /media/data/neo4j/graph.db stou"

  Note that you specify the bootstrap log file, the Neo4j database path and the Graphity algorithm you intend to use. Pass "stou" to use the write-optimized Graphity algorithm or "graphity" for the read-optimized version.

4. start cluster nodes, the slaves will receive the data by the master node automatically