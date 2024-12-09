## Overview

All Spring Data modules are inspired by the concepts of “repository”, “aggregate”, and “aggregate root” from Domain Driven Design. 

> An aggregate is a group of entities that is guaranteed to be consistent between atomic changes to it. 

聚合是一组实体，保证在对其的原子更改之间保持一致。

> A classic example is an Order with OrderItems. A property on Order (for example, numberOfItems is consistent with the actual number of OrderItems) remains consistent as changes are made.

> References across aggregates are not guaranteed to be consistent at all times. They are guaranteed to become consistent eventually.

> Each aggregate has exactly one aggregate root, which is one of the entities of the aggregate. The aggregate gets manipulated only through methods on that aggregate root. These are the atomic changes mentioned earlier.

每个聚合只有一个聚合根，它是聚合的实体之一。聚合只能通过该聚合根上的方法进行操作。这些是前面提到的原子更改。

> A repository is an abstraction over a persistent store that looks like a collection of all the aggregates of a certain type. For Spring Data in general, this means you want to have one Repository per aggregate root.

存储库是对持久存储的抽象，看起来像是某种类型的所有聚合的集合。对于一般的 Spring Data，这意味着您希望每个聚合根都有一个存储库


抽象:
* Repository
* CrudRepository

## Spring Data JPA
规范 Java Persistence API

* Entity
* Identity

## FAQ
### N+1 Question