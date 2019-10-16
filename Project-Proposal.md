## 100-word Draft

Large software projects often employ multiple data storage systems in order to take advantage of different access patterns. Each one of them could be providing some consistency model (i. e strong consistency), but often no guarantees are given out of the box when they are combined together. The "Online Event Processing" paradigm proposed by Martin Kleppmann et al. provides an eventually consistent solution for this problem. My project will build on the latter and explore ways to provide stronger consistency guarantees. In particular, snapshot isolation would be a valuable addition to the heterogeneous distributed storage systems used in large-scale software products.


## Modifications after overseers' response

### Relation with the OLEP paper

The project will implement the core ideas behind the OLEP paper, and also build on it to provide snapshot isolation. At the end of section "Disadvantages of the OLEP Approach", the paper reads:

> "... At present, the OLEP approach does not provide isolation for read requests that are sent directly to data stores (rather than being serialized through the log). Hopefully, future research will enable stronger isolation levels such as snapshot isolation across data stores that are updated from a log."

which is part of the research project I am proposing. 
As means of providing snapshot isolation the project will investigate both serializing the reads through the log, and ways to achieve correctness by sending them directly to the storage systems. The performance of the two will be compared and the trade offs explained.


### Design scenarios and a strong implementation component

I plan to implement a few different approaches for providing snapshot isolation and discuss the trade offs between them. In order to do that, I will also build a toy application which needs multiple storage systems with snapshot isolation across them. The storage systems I have in mind are PostreSQL and Lucene, and some of the approaches might require modifications to their code, for example exposing the MVCC in PostreSQL or similar versioning functionality in Lucene.
The toy application could be a messaging platform with full-text search functionality, which will require the message store and the search index to be in sync.
As an extension, I will try to come up with a more abstract specification and implementation so that it could be used in more general cases too, possibly with other storage systems.


### Quantitative results, evaluation, and success criteria

I will test the correctness and compare the performance of the different approaches for achieving snapshot isolation. This will also include comparison with existing solutions (e.g X/Open XA for distributed transactions) where applicable. The tests will include various failure modes too (e.g failure of some of the components)
The project will be deemed successful if it provides snapshot isolation across different storage systems by employing the event processing approach. The toy application will be used as a PoC.


### Viability of the project

The project will touch on ubiquitous technologies like Apache Kafka, PostgreSQL, Lucene and possibly extend them. It will also provide a more general model for handling distributed transactions. As such it has the depth to be a viable part ii project. Given that most large software projects employ storage systems from different vendors, it could even give grounds for further research which could be useful for the industry.