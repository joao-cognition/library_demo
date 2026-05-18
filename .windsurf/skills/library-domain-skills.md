# Library Domain Modeling Skills

## Skill: Domain-Driven Design Implementation

### Capabilities:
- **Bounded Context Design**: Create clear context boundaries with package organization
- **Aggregate Modeling**: Design aggregates that protect business invariants and handle consistency
- **Domain Event Design**: Create immutable events that reflect business language
- **Ubiquitous Language**: Model code that speaks the same language as domain experts

### Proficiency Levels:
- **Beginner**: Understand basic DDD concepts and terminology
- **Intermediate**: Design aggregates and value objects for simple domains
- **Advanced**: Implement complex domain rules with event-driven communication
- **Expert**: Architect multi-context systems with proper context mapping

## Skill: Functional Programming with Vavr

### Capabilities:
- **Monad Usage**: Apply Option, Either, and Try monads for error handling
- **Immutable Design**: Create immutable domain objects using Vavr collections
- **Pattern Matching**: Use Vavr's Match API for clean conditional logic
- **Functional Composition**: Build pipelines for business processes

### Practical Applications:
- Replace null checks with Option monad
- Handle operations that can fail with Either
- Create type-safe state transitions
- Implement pure functions for business logic

## Skill: Library Domain Expertise

### Business Domain Knowledge:
- **Book Lifecycle**: Model AvailableBook → BookOnHold → CheckedOutBook transitions
- **Patron Management**: Handle Regular vs Researcher patron types and their permissions
- **Hold Management**: Implement open-ended vs closed-ended hold durations
- **Branch Operations**: Manage library branch restrictions and operations

### Business Rules Implementation:
- Maximum 5 holds for regular patrons (unlimited for researchers)
- Restricted books only available to researchers
- Overdue checkout restrictions (max 2 overdue checkouts)
- Hold expiration policies for closed-ended holds

## Skill: Hexagonal Architecture

### Architecture Capabilities:
- **Port Definition**: Design clean interfaces for domain operations
- **Adapter Implementation**: Create infrastructure adapters for technical concerns
- **Dependency Inversion**: Keep domain layer independent of frameworks
- **Testability**: Design architectures that are easy to unit test

### Implementation Patterns:
- Separate domain logic from Spring Boot infrastructure
- Create repository interfaces in domain layer
- Implement database adapters in infrastructure layer
- Use functional interfaces for domain operations

## Skill: Event Storming to Code

### Translation Capabilities:
- **Event to Code**: Convert event storming sticky notes to domain events
- **Command Implementation**: Create command handlers from user story mappings
- **Policy Implementation**: Encode business policies as pure functions
- **Aggregate Design**: Design aggregates from design-level event storming

### Practical Workflow:
1. Analyze event storming outcomes
2. Identify aggregates and bounded contexts
3. Create domain events and commands
4. Implement business rules as policies
5. Build read models for queries

## Skill: Type System Design

### Advanced Type Modeling:
- **State Types**: Model each domain state as separate class (AvailableBook, BookOnHold)
- **Type Safety**: Use compiler to enforce business rules
- **Function Signatures**: Design functions that make invalid states impossible
- **Domain Primitives**: Create value objects for domain concepts (BookId, PatronId)

### Benefits:
- Compile-time error detection
- Self-documenting code
- Reduced need for runtime validation
- Clearer business flow representation

## Skill: Repository Pattern Implementation

### Data Access Capabilities:
- **Spring Data JDBC**: Implement repositories without JPA
- **Custom Queries**: Write SQL queries with JdbcTemplate
- **Domain Mapping**: Convert between domain and database models
- **Transaction Management**: Handle transaction boundaries appropriately

### Implementation Strategies:
- Repository interfaces in domain layer
- Database-specific implementations in infrastructure
- Event publishing integrated with persistence
- Both immediate and eventual consistency patterns
