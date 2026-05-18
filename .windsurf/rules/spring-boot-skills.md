# Spring Boot Development Skills

## Application Configuration

### Multi-Context Setup
- Configure multiple Spring application contexts for bounded contexts
- Use SpringApplicationBuilder for parent-child context relationships
- Configure web and non-web contexts appropriately
- Manage context isolation between modules

### Dependency Injection Best Practices
- Use @Configuration classes instead of component scanning
- Define beans explicitly in infrastructure layer
- Keep domain layer free from Spring annotations
- Use constructor injection for testability

### Spring Data JDBC
- Configure Spring Data JDBC without JPA
- Create repository interfaces extending CrudRepository
- Write custom queries with @Query annotations
- Implement domain-to-database mapping manually

## Web Layer Development

### REST API Design
- Create RESTful endpoints following HATEOAS principles
- Use Spring Hateoas for resource representation
- Implement proper HTTP status codes and responses
- Design API contracts aligned with domain language

### Controller Implementation
- Keep controllers thin and focused on HTTP concerns
- Use DTOs for request/response mapping
- Handle validation at the controller level
- Implement proper error handling and exception mapping

### Actuator Integration
- Configure Spring Boot Actuator for monitoring
- Set up health checks for application components
- Expose metrics with Micrometer and Prometheus
- Monitor application performance and business metrics

## Database Integration

### H2 Database Configuration
- Configure H2 for development and testing
- Set up in-memory database for unit tests
- Use file-based H2 for integration tests
- Configure database initialization scripts

### JdbcTemplate Usage
- Use JdbcTemplate for direct SQL operations
- Implement RowMapper for domain object mapping
- Handle database operations without ORM
- Write type-safe SQL queries

### Transaction Management
- Use @Transactional for service layer operations
- Configure transaction boundaries appropriately
- Handle transaction rollback for business exceptions
- Manage read-only transactions for queries

## Event Handling

### Spring Events
- Implement domain events with Spring's ApplicationEventPublisher
- Create event listeners for inter-aggregate communication
- Handle asynchronous event processing
- Configure event ordering and priorities

### Event Sourcing Patterns
- Store events as first-class citizens
- Implement event replay capabilities
- Create event snapshots for performance
- Handle event versioning and migration

## Testing with Spring Boot

### Test Configuration
- Use @SpringBootTest for integration tests
- Configure test profiles and properties
- Use @TestConfiguration for test-specific beans
- Mock external dependencies appropriately

### Web Layer Testing
- Test REST endpoints with MockMvc
- Use @WebMvcTest for controller isolation
- Test JSON serialization/deserialization
- Validate request/response contracts

### Database Testing
- Use @DataJdbcTest for repository testing
- Configure test databases with TestContainers
- Test custom query implementations
- Verify database schema and constraints

## Performance and Monitoring

### Application Performance
- Configure connection pooling for database access
- Implement caching strategies with Spring Cache
- Monitor response times and throughput
- Profile application bottlenecks

### Metrics Collection
- Use Micrometer for custom metrics
- Track business metrics (holds placed, books checked out)
- Monitor system metrics (memory, CPU, GC)
- Set up alerting for critical metrics

### Logging and Debugging
- Configure structured logging with proper levels
- Use correlation IDs for request tracing
- Implement audit logging for business operations
- Set up log aggregation and analysis

## Security Considerations

### Basic Security Setup
- Configure Spring Security for endpoint protection
- Implement authentication for patron access
- Set up authorization based on patron types
- Handle security context propagation

### Data Validation
- Validate input data with Bean Validation
- Implement custom validators for domain rules
- Sanitize user inputs to prevent injection
- Handle validation errors gracefully
