# Cascade Skills for Library Management System

This directory contains structured skills for the Cascade AI agent to effectively work with the library management system built with Domain-Driven Design principles.

## Available Skills

### 🏗️ Library Domain Skills
**File**: `library-domain-skills.md`

Core competencies for working with the library domain model:
- Domain-Driven Design implementation
- Functional programming with Vavr
- Library business domain expertise
- Hexagonal architecture
- Event storming to code translation
- Type system design
- Repository pattern implementation

### 🔧 Spring Boot Skills
**File**: `spring-boot-skills.md`

Technical capabilities for Spring Boot development:
- Multi-context application configuration
- Spring Data JDBC implementation
- REST API design with HATEOAS
- Actuator and monitoring setup
- Database integration with H2
- Event handling with Spring Events
- Security configuration

### 🧪 Testing Skills
**File**: `testing-ddd-skills.md`

Testing expertise for DDD projects:
- Behavior-driven development with Spock
- Domain testing strategies
- Integration testing patterns
- Test architecture organization
- Test data management
- Performance testing

### 🏛️ Architecture Skills
**File**: `architecture-patterns-skills.md`

Architectural design capabilities:
- Hexagonal architecture patterns
- CQRS and event-driven architecture
- Microservices design patterns
- Design pattern implementation
- Architectural testing with ArchUnit
- Performance architecture
- Security architecture

## Skill Structure

Each skill file contains:
- **Capabilities**: What the agent can do with this skill
- **Proficiency Levels**: Different levels of expertise
- **Practical Applications**: Real-world usage examples
- **Implementation Patterns**: Best practices and patterns

## Usage

The Cascade agent will automatically use these skills when:
- Analyzing code in the library system
- Implementing new features
- Debugging issues
- Writing tests
- Making architectural decisions

## Skill Development

To add new skills or enhance existing ones:
1. Follow the established skill structure
2. Include practical examples from the codebase
3. Define clear proficiency levels
4. Provide implementation guidance
5. Update this README accordingly

## Integration with Workflow

These skills complement the existing workflows:
- `/create-pr-api` - Uses testing and architecture skills
- `/debug-setup` - Leverages Spring Boot and domain skills
- `/maven-build` - Applies all technical skills
- `/reset-repo` - Uses architectural understanding
