# Memory Requirements

## Multi-Layer Architecture
- **Short-Term Memory**: Low-latency session state caching utilizing Redis.
- **Long-Term Facts**: Persistent historical record storage utilizing PostgreSQL.
- **Episodic & Semantic Memory**: High-dimensional vector contexts utilizing Qdrant.
- **Graph Memory**: Entity relation mapping utilizing Neo4j store.

## Execution Rules
- Only extract and store cleanly structured facts; raw prompt dumping is strictly forbidden.
- **Temporal Decay**: Apply time-based relevance decay coefficients to short-term context.
- **Summarization**: Run background map-reduce summarization loops over transaction logs when session boundaries close.
- **Financial Validation**: Cache validated workflow flags directly inside the state vector to eliminate redundant ledger lookups.