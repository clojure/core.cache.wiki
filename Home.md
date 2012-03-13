core.cache
==========

## Table of Topics

* [Including core.cache in your projects](./wiki/Including)
* [Example usages of core.cache](./wiki/Using)
* [Creating custom caches](./wiki/Extending)
* [Building core.cache](./wiki/Building)

## Overview

core.cache is a new Clojure contrib library providing the following features:

* An underlying `CacheProtocol` used as the base abstraction for implementing new synchronous caches

* A `defcache` macro for hooking your `CacheProtocol` implementations into the Clojure associative data capabilities.

* Immutable implementations of some basic caching strategies
  - [First-in-first-out](./wiki/FIFO)
  - [Least-recently-used](./wiki/LRU)
  - [Least-used](./wiki/LU)
  - [Time-to-live](./wiki/TTL)
  - [Naive cache](./wiki/Naive)

* Implementation of an efficient buffer replacement policy based on the *low inter-reference recency set* algorithm (LIRSCache) described in the [LIRS](http://citeseer.ist.psu.edu/viewdoc/summary?doi=10.1.1.116.2184) paper

* Factory functions for each existing cache type

core.cache is based on a library named Clache, found at http://github.com/fogus/clache that is planned for deprecation.

## Places

* [Source code](https://github.com/clojure/core.cache)
* [Ticket system](http://dev.clojure.org/jira/browse/CCACHE)
* [Announcement](http://groups.google.com/group/clojure/browse_frm/thread/69d08572ab265dc7)
* [Examples and documentation](http://github.com/clojure/core.cache/wiki)
