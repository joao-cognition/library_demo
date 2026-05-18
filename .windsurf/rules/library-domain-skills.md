# Library Domain Modeling Skills

## Domain-Driven Design Expertise

### Aggregate Design
- Design bounded contexts with clear boundaries
- Create aggregates that protect business invariants
- Implement event-driven communication between aggregates
- Choose between immediate and eventual consistency patterns

### Entity and Value Object Modeling
- Model domain concepts as immutable entities using Lombok @Value
- Create type-safe value objects for domain primitives (BookId, PatronId)
- Use Vavr library for functional programming patterns
- Implement domain events as immutable value objects

### Business Rule Implementation
- Encode business policies as pure functions
- Use Either monad for operations that can fail
- Implement domain-specific validation logic
- Create policy classes for complex business rules

### Library Domain Specific Skills
- Model book states: AvailableBook, BookOnHold, CheckedOutBook
- Implement patron types: Regular vs Researcher
- Handle hold duration: closed-ended vs open-ended
- Manage library branch operations and restrictions
- Implement overdue checkout tracking

### Event Storming Application
- Translate event storming outcomes to code structure
- Create domain events that reflect business language
- Implement command handlers for business operations
- Design read models for queries (CQRS pattern)

## Hexagonal Architecture Implementation

### Domain Layer
- Keep domain code free from framework dependencies
- Model business logic as pure functions
- Use functional interfaces for domain operations
- Implement domain services for complex business logic

### Application Layer
- Create use case interfaces for business operations
- Implement command and query handling
- Coordinate between domain and infrastructure
- Manage transaction boundaries

### Infrastructure Layer
- Implement repository patterns with Spring Data JDBC
- Create database mappings without ORM
- Handle event publishing and persistence
- Implement external service integrations

## Functional Programming with Vavr

### Monad Usage
- Use Option for nullable values instead of null
- Apply Either for operations with two possible outcomes
- Utilize Try for exception-prone operations
- Implement pattern matching with Vavr's Match API

### Immutable Design
- Create immutable domain objects
- Use copy methods for state changes
- Implement functional composition
- Design pipelines for business processes

## Testing Strategies

### Domain Testing
- Write pure unit tests for domain logic
- Test business rules in isolation
- Use given-when-then structure with Spock/Groovy
- Create domain-specific test DSLs

### Integration Testing
- Test repository implementations
- Verify event publishing behavior
- Test application layer orchestration
- Use Spring Boot test annotations appropriately
