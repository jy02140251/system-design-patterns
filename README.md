# System Design Patterns

Common system design patterns and examples.

## Scalability Patterns

### Horizontal Scaling
Add more machines to handle load.

### Load Balancing
Distribute requests across servers:
- Round Robin
- Least Connections
- IP Hash

### Caching
- Application cache (Redis)
- CDN for static content
- Database query cache

## Data Patterns

### Sharding
Split data across databases:
- Hash-based
- Range-based
- Directory-based

### Replication
- Master-Slave
- Master-Master
- Quorum-based

## Messaging

### Message Queue
Async processing with RabbitMQ, SQS.

### Event Sourcing
Store events instead of state.

### CQRS
Separate read and write models.

## Reliability

### Circuit Breaker
Prevent cascade failures.

### Bulkhead
Isolate components.

### Retry with Backoff
Handle transient failures.