## 11 Feb 2020
Things:
* Could we argue that OLEP is a cheaper alternative for atomic commit because it leaves the disk writes to another system? 
  * A: In other words, you are asking where does the speed up come from. It's a bunch of things:
    * Batching amortizes the cost of disk writes - Kafka could be set up to batch producer messages, or maybe when to persist them. Be careful tho - hypothetically there is the scenario in which PSQL consumes something, Kafka dies and loses a non-replicated record, and then Lucene is left на сухо (but this shouldn't happen in reality with Kafka)
    *  The responsibility to persist transactions is shifted to Kafka. In this way, both the producer and the consumer don't have to persist stuff.
    * The disk writes in this case are sequential - which might not be the case with 2PC
* I think I'm not doing OLEP, but Event sourcing (for now). Discuss
  * Event sourcing vs OLEP - it's more in the intent: Event sourcing's focus is on easier interpretation of system updates. 6 updates to different storage systems is way more cryptic than "a student has enrolled to a course". OLEP on the other hand uses it for atomicity and ordering guarantees
* Evaluation
  * Could think about evaluating in the cloud - there are some cases in which storage systems & kafka could slow each other down, because they are both using the OS disk pages, and writes will be slower
  * A third storage system could be used for read/unread message flag. This would require a new type of event to be added to the system.
* It's expected that writing will be difficult - better now than in April

## 4 Feb 2020

Things:

* What is meant by "At present, the Online Event Processing approach does not provide isolation for read requests that are sent directly to data stores"? Is it that state in the middle of a transaction could be exposed (e.g multi-object updates in a database that don't support them)? Or is it that changes might not be reflected in all databases - this looks more like a linearizability.
   * A: Depends on whether you look at transactions as single-object (because you are touching different view of the same data - in this case is linearilizability), or multi-object (now we are talking about transactions).

* Adding timestamps to requests so that, consecutive requests know which snapshot to read from and achieve linearizability, even if a system is behind. It's a way to keep track of what portion of the data has been observed already, so that a single transaction is linearizable.

## 28 Jan 2020
Things:

* Evaluation
  * Testing on 1 machine vs many - storage systems slow down each other
    * A: Could do, so they don't slow each other down mutually. Think about it later, when you know how much "free" time you will have.
  * There are many different variations of the project, all in different folders. Would it be worth spending time to unify everything (e.g making global interfaces that specific implementations implement)
    * A: Yes. Especially for code copying. It would be cool to write about it in the text too
* Read past dissertations
  * I feel my project is not at the right stage for me to begin writing. The dissertations I read described great project in a simple & clear way, whereas I'm trying to make my project sound harder.
    * A: The reason for that might be that you don't have a clear enough picture in your head. What I'm implementing is as challenging as understanding where the project fits. It could be expected that writing will exacerbate my lack of understanding it.
* At what stage are we right now, and what would be the right goals to set
  * Am I ready to begin writing - it didn't feel like it
    * A: Maybe not completely, but that doesn't mean you can't write the things you know currently. It is a good drive for what the project needs too! Combining one with the other seems like a good plan, otherwise you get tired easily anyways.
  * In terms of implementation, how much more should I aim for in order for it to constitute a decent dissertation
    * A: Martin said he is not worried about the implementation - more about the write up.

Some things after the meeting:

* "Most people fall down because of the quality of their write up"
* To put it mildly, my write up has "quite a lot of potential" (add diagrams)
* Gaps in my understanding - main issue in writing
  * His book would be the main source, as well as the references it cites
  * Existing ways to make transactions serializable: 
    * 2PL, going hand in hand with 2PC
    * Actually executing them serially (or at least those that can cause races) - HStore, VoltDB. Could argue that mine is similar too (although snapshots go into OCC)
    * OCC + serializability check - FoundationDB & PostgreSQL
  * I don't need to read every word of every paper - it's enough to skim, jump around and get the gist of things
  * If I have questions, I should email him
* Could make a big deal comparing with XA transactions (2PC + actually making them serial)


## 21 Jan 2020
Things:
* Discussion of the current design --- total order on updates, partial order on reads (with as many threads as I want for read executors)
  * A: Cool. Yes, can keep as many threads as you want. But keep in mind that PostgreSQL opens a new  UNIX process for every Connection (tho need to check in Google again), so not too many
* I want to introduce something more complicated - unprepared communication between the storage systems, requiring a particular snapshot
  * A central module that keeps track of each system's progress and discard sessions accordingly, so that even the system which is the slowest could access a snapshot of the data from that time at other system
  * Keep a fixed number of the last snapshots (say, 100)
  * Keep fixed number of equally spaced snapshots, and if something in between is needed, apply updates from the log (not possible with Lucene currently - can't write to the snapshot. could be possible with copying?)
  * Keep 1st, 2nd, 4th, 8th, 16th ... snapshot, so that the further away it is, the slower it will be to recover it
    * A: It's alright to try and implement any one of those, as long as the underlying storage system supports it. Lucene, in our case, doesn't (afaik), and PostgreSQL, as it turns out, uses a combination of MVCC **AND LOCKS** to minimize the number of failed transactions. Even if it's a read-only transaction, it will do that.
    * A: An idea is to introduce a third, in-memory persistent store, that can have as many snapshots as you want (because every transaction results in a new snapshot). This also introduces a new storage system, which is good since it shows that the architecture is extendable. Look into "Java functional data structures", and specifically VAVR (only looked at it briefly)  
* Evaluation
  * A: Design tests and test settings with a certain story in mind. Could compare vanilla OLEP, serialized reads and concurrent serialized reads for performance, for example
  * HTTP API requests to StorageAPI vs invoking methods from code (leaning towards the latter)
    * A: No need to add another layer of indirection for the testing.
  * Is it worth implementing 2PC (and possibly Sagas), in order to evaluate them together with the OLEP architecture
    * A: As it turns out, both 2PC and Sagas are not exactly convenient implementations of polyglot persistence. This is because 2PC only solves the atomicity problem (and has problems with reordering and deadlocks), whereas the Saga pattern is too broadly defined and is actually application-specific (to implement the compensating transactions) 
  * Is it worth installing this architecture on multiple servers and running evaluation like that?
    * A: Didn't ask :(
* Progress report - his thoughts on what I should mention & anything to get done by then
  * A: You will figure it out; no need to put too much effort into it.
* Recommendations for clear (scientific) writing tutorials
  * A: There is a course for scientific writing for graduates (or postgrads)
  * A: Keep the reader in mind. You are trying to introduce them to a graph of topics, so pick a sequential ordering (topsort)
  * A: Try to be as straightforward as possible - no passive for example; mainly present tense ...
* Dissertations to read (apart from Jack's)
  * A: Top dissertations at the lab (could be found from the CL page), but nothing specifically
* Cursor Stability vs. Snapshot Isolation vs. Repeatable Read
  * A: Cursor Stability you don't care about, but it's mainly - the things you read won't change. That is, nothing will change under the cursor.
  * A: Snapshot Isolation still has problems in the face of phantoms and search predicates (e.g trying to enforce the uniqueness of a user - impossible with plain snapshot isolation)
  * A: Repeatable Read is defined for database implementations using locks, and that is, hold a lock of something which you've read or written until the end. This and SI are subtly different (but both might exhibit rejected transactions)

## 14 Jan 2020

- How related are the following terms to what I'm building:

  1. Polyglot persistence
     - Yes, if it's comprised of many smaller storage systems
  2. Heterogeneous database system
     - here "system" is used in a more coarse-grained sense than we want
  3. Federated database system
     - Like above
  4. Distributed database
     - Usually this is associated with homogeneous storage technologies
  5. An implementation of distributed transactions
     - Yes. Although OLEP is phrased as an "alternative to transactions", I am trying to provide transactional guarantees, although not using the old transaction implementation

- Polyglot persistence and distributed transactions often arise in microservice architecture. I think it would be cool to discuss this in my dissertation too. Thoughts?

  - They have commonalities, but
  - With microservices there's virtually no data redundancy, whereas in OLEP one of the main use cases is storing the same data in different forms
  - That said, SOA and microservices are still widely used, so it would be good to mention and use them

- Thoughts on scrum for my project (in order to mention in the dissertation & actually stay more organised):

  1. Weekly sprints with weekly retros & next sprint plannings
  2. On each meeting discuss what I've done from the sprint goals
  3. On each meeting agree on goals for the next week

  - Fine, as long as it works for me

- Retro

  - I felt I haven't done enough research, so I focused on that (see Resources wiki) - okay
  - Didn't do that much implementation, but tried to not completely ditch it - okay
  - Starting the writing was, I feel, good as it's making me think of the large picture, and I actually need to do it, so better if I start early - will see

- Next week sprint:

  1. New design in which long reads don't slow down writes.
     - Suggested implementation is serialize writes & read requests, but perform actual reads concurrently - Cool, no need to make a separate read log
     - Requires both systems to take a snapshot of the data. How do I do that with Lucene? - Will need some research into how exactly Lucene handles updates. If it is through making new index files for each update, and each index file being immutable, then we could do some copying with hard links
  2. Diss writing goals
     - Will see

## 27 Dec 2019

After:

1. The main problem is formalizing and modelling the problem with logic. I could think about this. Mathematical properties of serializability:

   - There exists a serial order of execution which leads to the same result

   This is trivial in the serializing everything through the log because I actually have a serial order

   In the Snapshot Isolation case it could be interesting - I will have 2 queues, a read and a write one, so I need to prove that there is a serial execution

2. Multiple Storage System framework

   - So in this hypothetical case, evaluation should also cover the power of description that my system provides - how do I prove it is usable for many (but.. how much) of the cases
   - Having a third storage system is a good extension - it makes the problem more general
   - At the core of my desire for this framework is not the framework itself, but more like the contribution and the purpose of the dissertation.
     - My contribution is a survey into various methods of employing different storage systems, so that many people can borrow from the idea.
     - It would be good if the work shows performance and ease of implementation measures.

3. It's a well-designed API; it's benefits include composing multiple stream processors; giving each stream processor local state; and aggregation?

4. Time-invariant tests (determinism) is a good ideal to aspire to - don't want a test to fail in 1 in 1000 cases. That said, in my case testing isn't the main part of the dissertation - they are just to convince myself that the system performs correctly so I can move on with the meat of it

5. Additional: Similar designs & How people implement multiple storage systems together so far

   - **Change data capture** - extract the CRUD stream to a database, and channel a copy to another storage system, for example an analytics system (this is well established and frequently used. might be worth researching it)
   - **Event sourcing** - seems very similar to what we do. The focus is a bit different - the log is used for accountability or partial application of the events, not really for the consistency/isolation properties.
   - People manage multiple storage systems badly - they don't care that much
     - Do independent writes (e.g HTTP requests)
     - They could be reordered which is a problem
     - Martin might have mentioned this in the book (last chapter?); he also did some talks

6. NEXT MEETING 14th of Jan (Tue), 11 am in the Computer Lab

Before :

1. Could we use automated theorem prover for consistency/isolation guarantees
2. Add an extension: portable approach for handling multiple storage systems with predefined event/query format
3. Thoughts on using `KafkaStreams` over `while(true) { poll }`
4. Difficulties when testing - StorageAPI is inherently multithreaded because of the asynchronous read results. 

## 2 Dec 2019

After:

1. Yes. Could implement both, since I will have more things to talk about in the diss.
   - Synchronisation
     - (General knowledge) Event loop - subscribe to things, and check for actions to be performed on every iteration of the loop
     - Could communicate with message passing. That is - use `java.util.concurrent `, e.g `ArrayBlockingQueue` 
       - When PSQL sees a `Search&GetDetails`, it does a `.take()` until the HTTP server listening for Lucene requests posts in this queue
       - `ConcurrentHashMap` is the way to manage state between threads
   - Discuss event log vs. rpc/api requests
     - consensus on ordering
     - durability
2. - Yes, that's what my project is about
   - Yes, we a re doing that on the 27th at 10 am London Time
   - Focus on:
     1. implementation & trying things out. core logic, pipelines
     2. Write the **Introduction** and **Preparation** - you have the knowledge for them
     3. Read the [marking](<https://www.cl.cam.ac.uk/teaching/projects/PartIIProjectMarkingGuidelines3.pdf>)
3. It's worth making the dissertation your main effort throughout the holidays.

Before:

1. Implementation

   - Two different problems with search & get details query:
     - If there are no modification queries - immutable data. In this case the problem is that one of the systems processes things faster than the other, hence we should just wait until
     - There has been a mutation between the search & get details
       - Block & wait for the other storage system. But if it is an HTTP server, then it will be in another thread. Hence some thread sync will be needed. Are there cleaner ways to do it?
   - Async results back
     - Open HTTP endpoint in the StorageAPI for each read query, to which Lucene & PSQL will connect and send the results back

2. Logistics

   - What my project is about: I want a notion of "read transaction" having a consistent view of the data, across all storage systems

   - Could we sync up on my progress after the 20th of December
   - What should I aim to do over the vacation

## 25 Nov 2019

After:

1. Implementation
   - Could use a Kafka mock-up for testing. That way we won't care about timing distortions.
   - No need to add screenshots for the ui.. it's ugly anyways :)
   - Play around a bit with what you have - there are some bugs around + you will get a better feel of it
2. In general
   - Moments in which you are unsure how to do something are exactly the ones producing value for the dissertation text - it's worth writing few sentences down

## 18 Nov 2019

Topics to discuss:

1. His thoughts on what I currently have
2. How to get a unique ID for messages from Kafka? I'm not using any key currently
3. Logging library to use
4. How will the testing application look like
   - Console application or UI for nice pictures
5. Tests
   - Focus on correctness tests for now, and evaluate performance after implementing serialized reads
   - Will slow down PSQL on purpose
     - ManualConsumer - failing test
     - Seconds delay consumer - to use in the application
6. Build
   - there must be a cleverer way to build the 3 components in order (tasks?)
   - Is it worth it to start Kafka through the build

After:

1. Fine, but work harder
   - The ad hoc ser de is fine ish for now. Not great, but fine.
2. Different consumer groups + record.offset()
3. SLF4J is the specification, look it up in gradle (substitute testCompile with compile/implementation)
4. Simple UI is good for pics, yes, but don't put too much effort into it
5. Yes, focus on correctness. It's worth including them in the build.
   - [self] Use the time to learn Gradle - it's a good skill to have!
   - Could use JUnit for tests
6. Could do, not necessarily, but [self] do it (if you have time)

aside: idea + fail + contracting + idea + start up seems like a plan



## 11 Nov 2019

Topics to discuss:

1. Gradle + IntelliJ headaches
   - His thoughts on the current state of the build
   - Is it a bad idea to modify the build through the terminal and modify the code & run it through IntelliJ
   - Should I spend more time on learning Gradle or should I hack something together and focus on writing the code
2. What things should I be keeping track of as I'm working in order to mention in the dissertation (agile burndown charts, all the pivot points in the project)

After:

1. The integration could be problematic, yes
   - Your main focus should be writing code - flatten things out, or do any other quick hack and start writing the main code
   - Build through the terminal, write through IntelliJ - works
   - Don't spend time on learning Gradle
2. Nothing is mandatory, but think of what would be useful for when you start to write the dissertation
   - [reflection] Could make a list of things to talk about - build, agile burndown... 
   - Could start writing the **Introduction** and the **Motivation** chapters now. This has several bonuses:
     - You are getting work done early - you will have enough time to polish them
     - This will set the direction from the beginning. You know what you are working on and why. This way you are keeping your goal clear

## 04 Nov 2019

Topics to discuss:

1. The simple OLEP design
   - Storage API -> modifications log -> consumer X -> executor X -> storage system X
   - Different kind of consumers for testing purposes (SpinningConsumer & ManualConsumer)
   - Read requests directed to the executors (RPC, Java RMI?)
     - So I can keep the high level requests (like post message)
2. Build
   - Separate into components:
     - StorageAPI
     - Storage systems (built together?)
     - Kafka?? Could be started from the terminal at this point
3. Run
   - Run Kafka
     - Zookeeper
     - Kafka itself
   - Initialise the storage systems
     - Initialise the connection with Kafka (as consumers)
   - Initialise the StorageAPI component
     - Connect it to Kafka (as a producer) 
     - Connect it to the storage systems (How? )

After:

1. It's good, do that
2. Yes, separate components, then link them together on run time.
   - Also separate separate storage systems in different components - logically they could be running on a different machine
   - Have some shared library on which they all depend - put code like classes or spinningconsumers
3. All good, could pass addresses as command line arguments - no need for clever discovery

## 21 Oct 2019

Topics to discuss:

1. Possible implementations of snapshot isolation - achievable goals with enough depth
   1. Can I have a snapshot isolation implementation which just sequences read transactions through the event log as the MVP, or is that too little? (it's basically an uncreative OLEP implementation)
   2. Discuss designs you have in mind
2. Quantitative evaluation & testability
   1. What dimensions should the tests include (e.g number of transactions, number of machines, number and frequency of failing nodes)
   2. Are there any industry-standard ways of testing those transactions, which would be a good fit & his ideas on testability
3. His thoughts on the current state of the proposal
4. Single communication thread chat application with search functionality



After:

1. Good projects usually have simple core, with a lot of extensions around it, which looks like the case here, so try to exploit that.

   1. Yes, that's good! (Here, long running read transactions will block writes and reads ofc)
   2. The second design with multiple queues (and versions to go back) looks promising for now. Don't need to go in a loot of details in the proposal - just mention it with a few words. 

   - Messages could be tagged with a unique id, which kafka actually provides. This could be used as their version number across the systems. 
   - Keep in mind that you can substitute the event logs with RPC at some places.

   3. A hybrid between the first 2 is a good idea too
   4. Could also open read threads every X transactions/seconds, and rejects reads which don't have access to a consistent version of the data

   In general, focus on providing snapshot isolation in read-only transactions, with no updates which are conditional on reads from other databases, as the core of the project.

2. Tailor tests to specific usage. You don't want concurrency in tests (as discussed previously) - need to be able to set the system in a specific state.

   1. A good feature is the length of a single transaction. In long-running ones like backups or analytics, the simple implementation will choke, which will show how good the second one (hopefully) is. 
      - This could also be used when comparing with Open A/XA 2PC + 2PL solution, which will be sloooooow (expectedly). This test could be implemented with 2 PostgreSQL databases (since Lucene doesn't have a X/Open XA support), and it will be smashing it.
   2. Ummmmmmm idk actually :/ Doesn't look like it from the nature of the project, but let's come back to this once we have implemented something

3. It's alright. I can change the following things, and then send it to him for re-evaluation:

   1. Think of better names for implementation 1 and 2.
   2. Don't specify Redis explicitly - we are not sure it has versions control. In theory it could be implemented, but substitute that for "in-memory-cache"
   3. Milestone 6 is in general optional (X/Open XA and more tests), but that's a good time to start and write the dissertation
   4. I will be judged on the dissertation, not the code, so no need to polish to code
   5. Major part of the dissertation should be discussing the trade-offs and the options. Back up any choices made. Everything should be a logical consequence of the other things, like a story.
   6. Specify when you will write which chapters of the dissertation.

4. The chat idea is fine. We can add other features to it like deleting messages (which we can't from the log). In general, it shouldn't be a proper application - just to expose the basic functionality. Could add some metadata to the messages which will only be stored in PostgreSQL (unread flag in a message/date and time when the message was sent)

## 15 Oct 2019

- He had a previous student who implemented OLEP
  - Used TPCC - a standard database test
  - He didn't focus on the heterogeneous data storage systems tho, so ultimately his project is quite different
- We aim to implement snapshot isolation with heterogeneous database systems
  - Aim to use one relational database. And possibly a search index - could be Lucene (but ElasticSearch wouldn't provide the version functionality)
  - Requirements:
    - Reads see a consistent snapshot of all the databases
    - Extra - readers do not slow writers and vice versa
- Make a concrete app which will be at the core of my project:
  - A chat app which allows searching. It needs a search index (Lucene)
  - Analytics software which needs to sample from a consistent snapshot of the data. But I will need to use multiple storage systems in the analytics queries 
  - Backup? But which uses all storage systems
- Technologies include:
  - Java
  - PosgreSQL
    - Play with interactive sessions and different isolation levels
  - Lucene
    - Explore the functionality (versions explicitly)
  - Kafka
    - Will need to have a crash course on it & play with it
- Implementation details - Kafka <3
  - Could put reads in the log, but this way they will slow down writers
  - Could put a read marker, which will open an interactive session; a transaction block (which will access a consistent snapshot of the data)
    - A wrapper/proxy for every database used. Logically single threaded, but might need multiple threads for opening multiple interactive sessions. An HTTP server (and an API?)?
- Testing
  - First correctness, then performance
  - Design for testing - unit tests from the beginning; testable code
  - In general, aim to remove non-determinism in distributed systems tests. No flaky tests. 
- Proposal (3 A4 pages long)
  1. Overview
  2. Existing solutions & what I will aim to add on them
  3. Implementation details
  4. Success Criteria + Evaluation
  5. Timetable (1 page)