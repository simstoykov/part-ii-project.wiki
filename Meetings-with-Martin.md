## Questions

* Can I have a snapshot isolation implementation which just sequences read transactions through the event log as the MVP, or is that too little? (it's basically uncreative OLEP implementation)

## 15 Oct 2019

* He had a previous student who implemented OLEP
  * Used TPCC - a standard database test
  * He didn't focus on the heterogeneous data storage systems tho, so ultimately his project is quite different
* We aim to implement snapshot isolation with heterogeneous database systems
  * Aim to use one relational database. And possibly a search index - could be Lucene (but ElasticSearch wouldn't provide the version functionality)
  * Requirements:
    * Reads see a consistent snapshot of all the databases
    * Extra - readers do not slow writers and vice versa
* Make a concrete app which will be at the core of my project:
  * A chat app which allows searching. It needs a search index (Lucene)
  * Analytics software which needs to sample from a consistent snapshot of the data. But I will need to use multiple storage systems in the analytics queries 
  * Backup? But which uses all storage systems
* Technologies include:
  * Java
  * PosgreSQL
    * Play with interactive sessions and different isolation levels
  * Lucene
    * Explore the functionality (versions explicitly)
  * Kafka
    * Will need to have a crash course on it & play with it
* Implementation details - Kafka <3
  * Could put reads in the log, but this way they will slow down writers
  * Could put a read marker, which will open an interactive session; a transaction block (which will access a consistent snapshot of the data)
    * A wrapper/proxy for every database used. Logically single threaded, but might need multiple threads for opening multiple interactive sessions. An HTTP server (and an API?)?
* Testing
  * First correctness, then performance
  * Design for testing - unit tests from the beginning; testable code
  * In general, aim to remove non-determinism in distributed systems tests. No flaky tests. 
* Proposal (3 A4 pages long)
  1. Overview
  2. Existing solutions & what I will aim to add on them
  3. Implementation details
  4. Success Criteria + Evaluation
  5. Timetable (1 page)