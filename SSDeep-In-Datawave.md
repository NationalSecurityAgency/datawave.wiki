In 2015, Brian Wallace from Cylance published the paper ["Optimizing ssDeep for use at scale"](https://www.virusbulletin.com/virusbulletin/2015/11/optimizing-ssdeep-use-scale). In 2023 an approach inspired by this work has been submitted to Datawave in [PR #2085](https://github.com/NationalSecurityAgency/datawave/pull/2085). Read the original paper and you will know almost everything you need to know to understand the Datawave PR.

This feature assumes you have an index created in Accumulo already and provides the Datawave query logic to query that index. The code to generate this index will possibly make its way into Datawave in the future, however all of the building blocks are present in this PR. The code itself is well commented. Stay tuned for further high level documentation.

## SSDeep Accumulo Table Structures 

There are multiple rowId indexing schemes implemented for SSDeep hash ngrams. 

One indexing scheme will partition the hashes based on their prefix, with the idea that the alphabet of possible 
prefixes will be evenly distributed across partitions. We have not empirically evaluated that this is indeed the case. 

The second indexing scheme adds a bucket and chunk size prefix to 
the rowId, each a single character in length. Ngrams are assigned to a bucked based of a hash of the original hash from
which the ngram was derived. The chunk size bucket is based on a notion called the chunk index.

SSDeep hashes have a fixed set of chunk sizes that generally follow the form `3 * 2^n`, where `n` is the the chunk 
index. In other words, a chunk index of '0' corresponds to a chunk size of 3, a chunk index of '1' corresponds to a 
chunk size of '6' and a chunk index of '12' corresponds to a chunk size of 12,228.

Including a bucket allows us to partition the search space for paralel query execution, while incluing the chunkIndex
allows us to constrain the scan range to chunk sizes of interest.

### SSDeep Table Structure (flat/non bucketed)

This table structure puts the ngram in the rowId, the chunk size in the column family and the original ssdeep hash in 
the column qualifier

| Table       | Purpose   | Row           | Column Family | Column Qualifier | Value |
| ----------- | --------- | ------------- | ------------- |------------------|-------|
| ssdeepIndex | Index Row | SSDeep Ngram  | Chunk Size    | SSDeep Hash      | Empty |

### SSDeep Table Structure (bucketed)

This table structure introduces the concept of buckets to partition ngrams further than they would be normally. The 
numeric bucket id is derived from a hash of the original ssdeep hash and encoded as two characters by default. The 
chunk size of the original hash is also encoded as a single character. This three character prefix is prepended to 
the rowId and used to partition ngrams into several partitions (or buckets). All the ngrams for a given hash will
appear in the same bucket.

| Table       | Purpose   | Row                                                | Column Family       | Column Qualifier | Value |
| ----------- | --------- | -------------------------------------------------- | ------------------- |------------------|-------|
| ssdeepIndex | Index Row | Encoded Bucket, Encoded Chunk Index, SSDeep Ngram  | Encoded Chunk Index | SSDeep Hash      | Empty |

Bucket and chunk are encoded as single characters, so Row ID's will be ngram size + 2.

The encoded chunk index is included a second time in the column family for isolation (if we want to take advantage of this).