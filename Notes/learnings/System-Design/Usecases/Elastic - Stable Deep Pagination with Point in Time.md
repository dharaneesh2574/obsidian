# Elastic - Stable Deep Pagination with Point in Time

## The Core Problem

Illustrative scenario: an analyst exports matching security events while new records arrive. Repeating searches against changing index contents can shift page boundaries. Large offsets also become expensive: each shard loads both the requested hits and preceding hits. Distributing a query through [[Parallel Processing]] does not eliminate that per-shard work.

Elasticsearch combines a point in time (PIT) with `search_after` to address these separate consistency and pagination problems. This case covers the public search protocol, not undocumented coordination internals.

## Architecture & Component Design

**Fix the searchable view.** Open a PIT before searching. It preserves the index view for successive requests, avoiding refresh-driven inconsistencies between pages. Include the PIT in searches rather than specifying the index again. The [PIT API](https://www.elastic.co/docs/api/elasticsearch/operation/operation-open-point-in-time) requires using the most recently returned PIT identifier in subsequent requests; the identifier can change.

**Advance by position, not offset.** Keep the query and sort unchanged. Copy the last hit's complete returned `sort` array into the next request's `search_after`. PIT searches add an implicit `_shard_doc` tie-breaker, which must be included in that continuation tuple. The [pagination guide](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results) documents this traversal and recommends closing the PIT when finished.

**Choose an intentional ordering.** The [sorting guide](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/sort-search-results) explains that fields are considered in sequence: later fields resolve ties in earlier ones. It recommends keyword or numeric fields rather than analyzed text for efficient sorting. Design implication: page state belongs to the complete ordering definition, not just the displayed timestamp.

## Trade-offs & Bottlenecks

PIT retention has a cost. Older segments cannot be deleted while needed by an open PIT, consuming disk space and file handles. Updates and deletions also require tracking which documents were visible, increasing heap requirements. The PIT API's `keep_alive` extends retention; it only needs to cover the wait until the next request, not the entire export duration.

A PIT does not prevent index deletion. Design implication: treat it as a bounded search context, not a durable backup. This protocol describes a data view; it makes no claim to freeze authorization policy.

Index-time sorting can accelerate query-time sorting but adds indexing cost and memory usage, according to the sorting guide. Choosing it is a workload trade-off rather than a prerequisite for PIT pagination.

## Key Takeaway

Design implication: preserve both the view and the continuation position, then release the view promptly. A stable snapshot alone does not make large offsets cheap.

Sources linked inline; reviewed November 29, 2026.
