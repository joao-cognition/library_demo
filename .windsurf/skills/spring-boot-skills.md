# Spring Boot Development Skills

## Skill: Multi-Context Application Configuration

### Capabilities:
- **Context Isolation**: Configure separate Spring contexts for bounded contexts
- **Parent-Child Contexts**: Set up hierarchical context relationships
- **Web Configuration**: Configure servlet and non-web contexts appropriately
- **Bean Management**: Define explicit bean configurations without component scanning

### Implementation Patterns:
```java
new SpringApplicationBuilder()
    .parent(LibraryApplication.class)
    .child(LendingConfig.class).web(WebApplicationType.SERVLET)
    .sibling(CatalogueConfiguration.class).web(WebApplicationType.NONE)
    .run(args);
```

## Skill: Spring Data JDBC Expertise

### Capabilities:
- **Repository Design**: Create repositories without JPA overhead
- **Custom Queries**: Implement SQL queries with @Query annotations
- **Entity Mapping**: Handle domain-to-database object mapping
- **Transaction Management**: Manage transaction boundaries effectively

### Practical Applications:
- CrudRepository extensions for basic operations
- Custom query methods for complex business logic
- JdbcTemplate for direct SQL operations
- Database schema management without ORM

## Skill: REST API Development with HATEOAS

### Capabilities:
- **Resource Design**: Create RESTful endpoints following HATEOAS principles
- **DTO Management**: Design request/response objects for API contracts
- **Hypermedia**: Implement resource links and navigation
- **Error Handling**: Create proper HTTP status responses

### Implementation Strategies:
- Keep controllers thin and focused on HTTP concerns
- Use Spring Hateoas for resource representation
- Implement validation at controller level
- Handle exceptions gracefully with proper status codes

## Skill: Database Integration

### Capabilities:
- **H2 Configuration**: Set up development and test databases
- **Connection Pooling**: Configure database connection management
- **Schema Management**: Handle database initialization and migrations
- **Performance Optimization**: Optimize database operations

### Database Patterns:
- In-memory H2 for unit tests
- File-based H2 for integration tests
- JdbcTemplate for direct SQL operations
- Manual mapping without ORM complexity

## Skill: Event Handling with Spring

### Capabilities:
- **Domain Events**: Publish domain events using ApplicationEventPublisher
- **Event Listeners**: Create handlers for inter-aggregate communication
- **Async Processing**: Handle asynchronous event processing
- **Event Ordering**: Manage event processing sequence

### Event Patterns:
- Immediate consistency with synchronous events
- Eventual consistency with scheduled publishing
- Event storage for replay capabilities
- Cross-context event communication

## Skill: Application Monitoring

### Capabilities:
- **Actuator Setup**: Configure Spring Boot Actuator endpoints
- **Metrics Collection**: Implement custom business and system metrics
- **Health Checks**: Create application and dependency health indicators
- **Performance Monitoring**: Track response times and throughput

### Monitoring Implementation:
- Micrometer integration for Prometheus metrics
- Custom metrics for business operations (holds, checkouts)
- Health checks for database and external services
- Performance profiling and bottleneck identification

## Skill: Testing with Spring Boot

### Capabilities:
- **Test Configuration**: Set up Spring Boot test contexts effectively
- **Web Layer Testing**: Test REST endpoints with MockMvc
- **Repository Testing**: Test data access layer with @DataJdbcTest
- **Integration Testing**: Create comprehensive integration tests

### Testing Strategies:
- @SpringBootTest for full application tests
- @WebMvcTest for controller isolation
- @DataJdbcTest for repository testing
- TestContainers for database integration tests

## Skill: Security Implementation

### Capabilities:
- **Authentication**: Implement token-based authentication systems
- **Authorization**: Create role and attribute-based access control
- **Data Protection**: Handle encryption and secure data storage
- **Audit Trail**: Implement security event logging

### Security Patterns:
- Spring Security configuration for endpoint protection
- JWT token management for stateless authentication
- Role-based access for different patron types
- Secure credential handling and validation

## Skill: Performance Optimization

### Capabilities:
- **Caching Strategies**: Implement application-level caching
- **Connection Management**: Optimize database connection usage
- **Async Processing**: Handle background operations efficiently
- **Resource Management**: Optimize memory and CPU usage

### Optimization Techniques:
- Spring Cache abstraction for query results
- Connection pool configuration for databases
- @Async for non-blocking operations
- Monitoring and profiling for bottlenecks

## Skill: Configuration Management

### Capabilities:
- **Profile Management**: Handle different environment configurations
- **Property Management**: Organize application properties effectively
- **External Configuration**: Integrate with external configuration sources
- **Validation**: Validate configuration at startup

### Configuration Patterns:
- Environment-specific profiles (dev, test, prod)
- @ConfigurationProperties for type-safe configuration
- Environment variable integration
- Configuration validation and error handling
