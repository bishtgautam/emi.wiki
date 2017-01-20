Host models are going to have a bunch of one-off glue code that can't really be abstracted because of the unique data structures for each host.

The common connection point between the hosts is:

* Shared EMI Data structure that is passed into the external models.

* Indexing into the l2e and e2l arrays.