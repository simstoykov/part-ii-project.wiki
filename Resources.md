* [OLEP](https://queue.acm.org/detail.cfm?id=3321612)
* [Talk](https://www.youtube.com/watch?v=v2RJQELoM6Y) and a [paper](https://queue.acm.org/detail.cfm?id=3321612) by Martin on Kafka & my project
* [Consistency in Distributed Systems](http://www.eurecom.fr/en/publication/5172/download/data-publi-5172.pdf) paper that discusses a declarative framework for description of consistency in distributed systems, among tools for consistency verification
* [Wikipedia: Distributed transactions](https://en.wikipedia.org/wiki/Distributed_transaction)
* [Command & QueRy Separation (CQRS)](https://martinfowler.com/bliki/CQRS.html)
* [Event Sourcing in Confluent](https://www.confluent.io/blog/event-sourcing-cqrs-stream-processing-apache-kafka-whats-connection/) - I especially like the difficulties explanation, as a generalized system would solve them
* [Polyglot Persistence - critique and OLEP-like suggestion](https://www.harperdb.io/blog/polyglot-persistence) The holistic view of the data is actually the log
* [Netflix uses polyglot persistence](https://www.infoq.com/articles/polyglot-persistence-microservices/)
* [Some paper on Polyglot persistence which might have useful references](https://www.mdpi.com/2078-2489/10/4/141/pdf)
* [Critique](https://blog.yugabyte.com/why-distributed-sql-beats-polyglot-persistence-for-building-microservices/) for the polyglot persistence (mainly difficulty of maintenance)
* [LeanXcale transaction manager](http://lsd.ls.fi.upm.es/publications/transactional-processing-for-polyglot-persistence/at_download/file) - "Ultra scalable, full SQL, full ACID database". Could be worth exploring and comparing with, if that's possible
* [Apache Calcite](https://en.wikipedia.org/wiki/Apache_Calcite) - SQL parser that LeanXcale uses
* [Kafka Benchmark](https://engineering.linkedin.com/kafka/benchmarking-apache-kafka-2-million-writes-second-three-cheap-machines) - I'm utilizing Kafka's scalability capabilities which outperform databases' ones
* [Debezium Connector](https://debezium.io/documentation/reference/1.0/connectors/postgresql.html) - data capture for PostgreSQL
* [Wikipedia: Federated Database System](https://en.wikipedia.org/wiki/Federated_database_system) - what I'm building!
* [Federated Database & Polyglot Persistence](https://facility9.com/2011/03/building-our-own-federated-database/) discussion
* [PostgreSQL's `PREPARE TRANSACTION`](https://www.postgresql.org/docs/current/sql-prepare-transaction.html) - for doing 2PC
* [Medium article: How to do distributed transactions](https://medium.com/swlh/handling-transactions-in-the-microservice-world-c77b275813e0) (XA and SAGA, which is similar to mine) with cool links like [microservices.io](https://microservices.io/patterns/data/event-driven-architecture.html). Main focus is on Microservices, which is a good idea for my diss too
* [XA transactions on top of LIXA](https://dzone.com/articles/microservices-and-distributed-transactions) - using 2PC and stuff. Could be nice to compare performance with
* [Deadlocks](https://softwareengineering.stackexchange.com/questions/290917/what-is-the-most-accepted-transaction-strategy-for-microservices) are a problem with 2PC and synchronous resolution of distributed transactions
* [Ways to integrate multiple resources into a global transaction, using already established frameworks](http://blog.maxant.co.uk/pebble/2015/08/11/1439322480000.html)
* [Stackoverflow discussion](https://stackoverflow.com/questions/30213456/transactions-across-rest-microservices) on how to implement distributed transactions (in the microservices world)
* [Compensating transactions pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction) by Microsoft, to use in a world of Ponies and Fairy Tales
* Microsoft's **good** [Data Consistency article](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/dn589800(v=pandp.10)?redirectedfrom=MSDN)
* Microsoft's [Building a Polyglot System article](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/dn313279%28v%3dpandp.10%29)
* [Idempotency patterns](https://blog.jonathanoliver.com/idempotency-patterns/) and an [article](https://blog.jonathanoliver.com/extending-nservicebus-avoiding-two-phase-commits/) for implementing distributed transactions with event messages 0'0
* [History of Databases](https://www.quickbase.com/articles/timeline-of-database-history)
* [Kafka - don't fear the filestytem](https://kafka.apache.org/documentation/#design_filesystem)
* [Kafka config docs](https://kafka.apache.org/documentation/#producerconfigs) - Check the "retries" one. It describes a case in which messages could be reordered.
* [Postgres docs - process per connection](https://www.postgresql.org/docs/current/connect-estab.html)
* [HAT not CAP](http://www.bailis.org/papers/hat-hotos2013.pdf)
* Martin's book p. 360 at the mid-bottom shortly mentions homogeneous vs heterogeneous distributed transactions
* Martin's book: "Distributed transactions thus have a tendencey of amplifying failures, which runs counter to our goal of building fault-tolerant systems."
* Transactions old article: https://www.microsoft.com/en-us/research/people/philbe/?from=https%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fpeople%2Fphilbe%2Fccontrol.aspx