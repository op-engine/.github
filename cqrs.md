## CQRS: Command Query Responsibility Segregation

CQRS is an architectural pattern that separates read and write operations into distinct models. Instead of a single data model handling both, commands (writes) and queries (reads) use independent, optimized paths.

### Core principle

In most applications, read and write workloads have different characteristics. Reads often outnumber writes 10-to-1. Queries need low latency. Writes need consistency guarantees. A unified model forces compromise between these constraints.

CQRS decouples them. Writes go through a command model optimized for consistency and validation. Reads go through a query model optimized for access patterns and speed. An event stream or message bus keeps them synchronized.

### When to use CQRS

CQRS adds complexity and is worth it when:

- **Read and write patterns diverge.** Your queries need aggressive caching or denormalization, but your writes need strict validation.
- **Scale requirements differ.** Read load spikes independently of write load. You need to scale databases separately.
- **Event sourcing fits the domain.** Changes are naturally modeled as events. Audit trails and temporal queries are important.
- **Temporal consistency is acceptable.** Reads may lag writes by milliseconds or seconds. This is fine for most user-facing applications.

CQRS is not worth the overhead when reads and writes are balanced, latency is critical end-to-end, or the domain doesn't naturally decompose into commands and queries.

### The mechanics

Commands enter through a command model. They are validated, applied to the write store, and emit events. Those events flow through a synchronization layer (event log, message bus, or streaming platform) to update the read cache.

Queries bypass the write path entirely. They hit a read-optimized cache or database, return immediately.

The synchronization layer can be:

- **Synchronous**: Events applied to read model before command returns. Adds latency to writes.
- **Asynchronous**: Read model updated eventually. Lower write latency, eventual consistency.
- **Hybrid**: Critical reads sync immediately, non-critical reads eventual.

### Trade-offs

**Advantages**: Independent scaling, optimized read and write paths, natural fit for event-driven systems, clear separation of concerns.

**Disadvantages**: Added operational complexity, eventual consistency to manage, debugging across two models, synchronization overhead.

### Implementation patterns

**Event sourcing**: Store only events, derive state on demand. Read model becomes a projection of the event log.

**Materialized views**: Write model uses a traditional database. Read model is a denormalized cache (Redis, Elasticsearch, PostgreSQL).

**Eventual consistency**: Accept that reads may lag writes. Use versioning or timestamps to manage expectations.

### Avoid these pitfalls

- Treating the read cache as a "second copy" instead of a projection. Differences are expected.
- Tight coupling between command and query schemas. They should evolve independently.
- Synchronous updates to both models. Defeats the performance benefit.
- Ignoring failure modes when synchronization lags. What does the application do if the cache is stale?

### Further reading

Martin Fowler's CQRS essay explores this pattern in depth, including when not to use it. Greg Young's work on event sourcing covers the complementary pattern that often pairs with CQRS.
