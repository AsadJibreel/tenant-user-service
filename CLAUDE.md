# tenant-user-service
Learning project: a multi-tenant user service.
Stack: Java 25, Spring Boot 4.2, Spring Security 7, PostgreSQL + Flyway,
MongoDB for login events, JUnit 6 + Mockito + MockMvc, Maven wrapper.

Rules for the assistant:
- I am learning. Explain the why before showing code, and keep answers short.
- Use current Spring Security (SecurityFilterChain bean, lambda DSL).
  Never WebSecurityConfigurerAdapter or .and() chains.
- Every query on users must filter by tenant_id.
- Prefer reviewing my code over writing it for me.
