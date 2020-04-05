## Connections in PostgreSQL
* PSQL has a limit on the number of open connections : org.postgresql.util.PSQLException: FATAL: sorry, too many clients already
* ```sql
  SHOW max_connections;
   max_connections 
  -----------------
   100
  (1 row)
  ```

## Metrics

I decided to export and graph metrics in order to observe the performance of the system in real time.

With Concurrent reads database:
1. Lucene is slower, achieveing about 15 confirmations/sec, whereas postgres does 20 (for POST_MESSAGE only)
2. The performance of the system with POST_MESSAGE only is significantly faster (18 ops/s) than when including all requests. The confirmation rates of the latter are about 1-2 per second. --- that was because I wasn't counting responses towards confirmations. HOWEVER post only is still better rates
    * 8 operations/second for both (because they wait for each other??) uniform distribution (without DELTEs)
    * 21 ops/s for PSQL and 16 ops/s for Lucene
UPDATE: That was because I was using blocking calls to wait for answers. I changed them to futures, and this significantly improved ops/s to around 50 for both. This caused PSQL to reach around 100 sessions (for 2 mins of running) and contact wait times to reach about 8 seconds.

## Design patterns
* The database one
* Observers (e.g. kafka consumer callbacks)
* Strategy for load fakers

## Multiplexing threads and connections
* There are two types of resources being split - threads and connections (in PSQL).
* My main goal was to make it so that the concurrent reads design allows for queries to progress even when some are super slow. This is a problem when the super slow ones take a snapshot of a limited number of snapshots.
* I introduced an artificial delay in GET_ALL_MESSAGES (was slowest anyways), and observed that the productivity of the whole system decreases when the slow requests consume all connections. 

#### Simple OLEP is twice as fast as Serialize-everything