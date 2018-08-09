# What are incremental analyses?

Software product lines allow efficient development of software by reusing assets across a range of similar configured products. Analyses aim to aid development and to provide insight about a software product. However, because a software product line can represent a multitude of products, different possibilities for combining and configuring assets need to be considered. Therefore analyses on software product lines  come with significant computational cost.  When changes are introduced during development, the analysis has to be repeated with similar computational cost - even if only a  part of the assets within the product line changed.

The concept of incremental analyses aims to reduce the computational effort for analyzing such changes. An incremental analysis then uses change information to determine whether and on what parts the analysis has to run. Currently, our incremental infrastructure supports block based analyses such as the Dead Code Analysis as performed by [Undertaker](https://dl.acm.org/citation.cfm?doid=1966445.1966451).

# What are the benefits?

Our implementation of an incremental version of the Dead Code Analysis is able to compute results in about 10-20% of the time that the otherwise identical non-incremental version needs. Furthermore, 80-90% of analyses finish within a couple of seconds whereas the non-incremental execution usually requires more than half an hour. A more detailed description can be found in the context of a master thesis which is made available [here](https://github.com/moritzfl/sse-master-thesis/releases).
