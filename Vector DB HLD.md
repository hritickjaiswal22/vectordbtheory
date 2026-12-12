![[Pasted image 20261203085858.png]]

**API Gateway** -  Entry point , which helps expose apis for apps to store in and query the DB

**Indexing Layer** - It organizes the vector embeddings so that efficient similarity search can be done. 2 techniques which are widely used are :

1. Inverted File Index (IVF)
2. Hierarchical  Navigable Small Worlds (HNSW)

**Storage Layer** - Responsible for low latency writes , reads and edits. And high durability and reliability via replication and also partitioning (for scaling , etc)

**Query Processing Layer** - For query optimization and efficient matching.