# Data Access, Persistence, and Messaging

## Repository APIs and projections

### Repository Value Expression migration

**spring-data-2025.0.0:** Migrate custom repository evaluation code to the Value Expressions API. `QueryMethodEvaluationContextProvider`, its reactive variants, and `SpelEvaluator` are deprecated for removal in the next major release.

### Interface projection nullability

**spring-data-2025.0.0:** When nullability constraints are enabled, a projection getter declared non-null throws an exception if the backing value is null. Declare a getter nullable when the projection can legitimately receive null.

### JPA DTO constructor expressions

**spring-data-2025.0.0:** Spring Data JPA can rewrite a string-based JPQL query for a DTO return type into a constructor expression. An entity selection uses the DTO constructor parameter names, while a multi-select supplies the selected expressions in their original order.

```java
record UserDto(String firstname, String lastname) {}

interface UserRepository extends Repository<User, Long> {
    @Query("select u from User u")
    List<UserDto> findAllAsDto();

    @Query("select u.firstname, u.lastname from User u")
    List<UserDto> findNamesAsDto();
}
```

### Negative KeyValue query keywords

**spring-data-2025.0.0:** Map-backed Spring Data KeyValue repositories can derive queries with `Not`, `NotIn`, and `NotLike`, such as `findByFirstnameNotIn(List<String> names)`.

### Vector domain values

**spring-data-2025.0.0:** Declare embedding properties as Spring Data's `Vector` in modules that support vector mapping. Wrap an embedding with `Vector.of(embedding)` so the domain type can stay the same across stores.

### Persistence exception-translation property

**4.0.0:** Move `spring.dao.exceptiontranslation.enabled` to `spring.persistence.exceptiontranslation.enabled`.

### Auto-configured transaction manager customization

**2026-11-spring-projects-spring-boot-release-notes:** Boot 4.0.10 and 4.1.3 apply `TransactionManagerCustomizers` to auto-configured Pulsar, Kafka, and R2DBC transaction managers. Boot 4.1.3 also applies them to the `MongoTransactionManager` created for Spring Batch, and 4.2.0 includes the Pulsar change. [4.1.3 fixes](https://github.com/spring-projects/spring-boot/releases/tag/v4.1.3)

## JPA and Hibernate

### JPA bootstrap modes

**4.1.0:** With `spring.data.jpa.repositories.bootstrap-mode=deferred`, Boot now requires a suitable `AsyncTaskExecutor` for the auto-configured entity manager factory, and startup fails without one. In `lazy` mode Boot leaves the factory’s bootstrap executor unset by default, and `spring.jpa.bootstrap` lets you configure background initialization explicitly.

### Shared EntityManager injection

**4.0.0-framework-7:** `LocalContainerEntityManagerFactoryBean` exposes the shared `EntityManager` for `@Autowired` or `@Inject` alongside the factory. Use qualifiers to select a persistence unit and remove redundant `SharedEntityManagerBean` definitions.

### Programmatic persistence units

**4.0.0-framework-7:** Pass a JPA 3.2 `PersistenceConfiguration` to `LocalEntityManagerFactoryBean` for standalone setup without `persistence.xml`, or to `LocalContainerEntityManagerFactoryBean` to merge it into the default unit. For custom provider bootstrapping use `SpringPersistenceUnitInfo.asStandardPersistenceUnitInfo()`. `MutablePersistenceUnitInfo` no longer implements the JPA SPI interface and is used by `PersistenceUnitPostProcessor`.

### Native Hibernate integration

**4.0.0-framework-7:** Move supported native Hibernate imports such as `LocalSessionFactoryBean` and `HibernateTransactionManager` from `org.springframework.orm.hibernate5` to `org.springframework.orm.jpa.hibernate`. `LocalSessionFactoryBean` exposes transactional `Session` and `StatelessSession` proxies for injection. Hibernate 7.2 lets Spring derive the latter from the current transactional session.

## JDBC access and connections

### JDBC sequence-generated IDs

**spring-data-2025.0.0:** Put `@Sequence` on an aggregate's ID property and specify the database sequence name to generate IDs from that sequence.

### Streaming JDBC aggregates

**spring-data-2025.0.0:** `JdbcAggregateOperations` offers `Stream`-returning methods for incremental consumption of query results. Close the stream with try-with-resources.

### Kotlin JDBC varargs

**4.0.0-framework-7:** The Kotlin extensions for `JdbcOperations.queryForObject` and `queryForList` now take varargs. Spread an existing arguments array with `*args` at the call site.

### JDBC statement settings

**4.0.0-framework-7:** Set fetch size, maximum rows, and query timeout per `JdbcClient` statement when calls need different settings.

### Lazy JDBC connection acquisition

**4.1.0:** Set `spring.datasource.connection-fetch=lazy` to wrap the auto-configured pooled data source in a `LazyConnectionDataSourceProxy`. It obtains a physical connection from the pool when the first JDBC statement is needed.

### Hikari JMX with lazy JDBC connections

**2026-11-spring-projects-spring-boot-release-notes:** In 4.1.3, Hikari can register its MBeans with JMX enabled and lazy JDBC connection fetching configured. [Hikari MBean registration](https://github.com/spring-projects/spring-boot/pull/52373)

## Spring Batch storage

### MongoDB-backed Spring Batch

**4.1.0:** Boot provides MongoDB-backed Spring Batch auto-configuration in `spring-boot-batch-data-mongo`. Set `spring.batch.data.mongo.schema.initialize=true` to initialize the schema at startup with the built-in schema or a custom newline-delimited JSON script.

### Spring Batch JDBC database type

**2026-11-spring-projects-spring-boot-release-notes:** Boot 4.0.10 and 4.1.3 let you configure the database type for Spring Batch JDBC auto-configuration. Set it explicitly to avoid the startup connection used to detect the type. [Database type configuration](https://github.com/spring-projects/spring-boot/issues/52320)

## MongoDB mapping and queries

### MongoDB vector indexes and search

**spring-data-2025.0.0:** Create a `VectorIndex` through the collection's search index operations. Query it with a `VectorSearchOperation` aggregation stage and use `withSearchScore` to project the similarity score into a result field.

```java
VectorIndex index = new VectorIndex("movie_vectors")
        .addVector("embedding", field -> field.dimensions(1536).similarity(COSINE))
        .addFilter("year");
mongoTemplate.searchIndexOps(Movie.class).createIndex(index);

VectorSearchOperation search = VectorSearchOperation.search("movie_vectors")
        .path("embedding").vector(queryVector)
        .numCandidates(150).limit(10)
        .withSearchScore("score");
mongoTemplate.aggregate(Aggregation.newAggregation(Movie.class, search),
        MovieWithSearchScore.class);
```

### MongoDB Bean Validation callbacks

**spring-data-2025.0.0:** Replace the deprecated `ValidatingMongoEventListener` with `ValidatingEntityCallback` for imperative operations or `ReactiveValidatingEntityCallback` for reactive operations. Reactive validation errors propagate through the operation's error signal.

### Sorted MongoDB replacement and updates

**spring-data-2025.0.0:** On MongoDB 8.0 or later, pass a `Sort` on the `Query` for a replacement or single-document update to choose which matching document to change, for example `query.with(Sort.by("priority").descending())`.

### MongoDB big-number mapping and configuration

**spring-data-2025.0.0:** `BigDecimal` and `BigInteger` still use strings by default in 4.5. Configure `MongoCustomConversions` to use Decimal128 by default, with explicit `@Field(targetType = …)` mappings taking precedence.

```java
MongoCustomConversions.create(adapter ->
        adapter.bigDecimal(MongoCustomConversions.BigDecimalRepresentation.DECIMAL128));
```

**4.0.0:** Set `spring.data.mongodb.representation.big-decimal` to control the representation Spring Data MongoDB uses for both `BigDecimal` and `BigInteger`.

### MongoDB JMX migration

**spring-data-2025.0.0:** Spring Data MongoDB's JMX support is deprecated in 4.5 and scheduled for removal in 5.0. Switch monitoring to Spring Boot Actuator endpoints and expose them over JMX if needed.

## Cassandra mapping and queries

### Cassandra driver upgrade

**spring-data-2025.0.0:** Spring Data Cassandra 4.5 uses driver 4.19 and builds against Cassandra 5.0.

### Cassandra storage-attached indexes

**spring-data-2025.0.0:** Use `@SaiIndexed` to declare storage-attached indexes for text or vector fields. The programmatic schema API can also generate `CREATE INDEX … USING 'sai'`.

### Cassandra vector mapping and search

**spring-data-2025.0.0:** Map embedding fields as `CqlVector` or Spring Data's `Vector` and declare their dimensions with `@VectorType`. Use `VectorSort.ann` to order results by approximate nearest neighbor and project a similarity score with `Columns.select`.

```java
// On the mapped entity
@VectorType(dimensions = 5)
@SaiIndexed
Vector embedding;

// In the query
Columns columns = Columns.empty().include("comment").select("embedding",
        column -> column.similarity(queryVector).cosine().as("similarity"));
Query query = Query.select(columns).limit(3).sort(VectorSort.ann("embedding", queryVector));
```

## Redis topology, listeners, and database selection

### Redis database selection

**3.5.0:** When `spring.data.redis.url` is set, put the database index in that URL, as in `redis://localhost:6379/2`. Boot ignores `spring.data.redis.database` in this case and selects database 0 when the URL has no index.

### Static Redis primary and replica nodes

**4.0.0:** For a static Redis primary and replica topology, list the addresses under `spring.data.redis.masterreplica.nodes`. Boot supports this topology with Lettuce.

```properties
spring.data.redis.masterreplica.nodes=redis-primary:6379,redis-replica:6379
```

### Lettuce cluster topology refresh

**2026-11-spring-projects-spring-boot-release-notes:** In 4.0.10 and 4.1.3, Lettuce cluster refresh settings apply even when the cluster topology is provided outside `spring.data.redis.cluster` configuration. [Cluster refresh fix](https://github.com/spring-projects/spring-boot/pull/52190)

### Redis listener auto-configuration

**4.1.0:** Boot discovers `@RedisListener` endpoints and supplies a default `RedisMessageListenerContainer` when the application has none. Configure it under `spring.data.redis.listener.*` or apply Boot’s defaults to custom containers with `RedisMessageListenerContainerConfigurer`.

## Couchbase, Elasticsearch, and LDAP

### Couchbase Capella certificate trust

**3.5.0:** Capella’s embedded CA now requires an explicit SSL bundle. To keep trusting the bundled certificate, configure it as the bundle’s trust store.

```properties
spring.ssl.bundle.pem.capella.truststore.certificate=classpath:com/couchbase/client/core/env/capella-ca.pem
spring.couchbase.env.ssl.bundle=capella
```

### Elasticsearch API-key authentication

**4.0.0:** To authenticate the auto-configured Elasticsearch client with an API key, set `spring.elasticsearch.api-key=${ELASTICSEARCH_API_KEY}` and provide the key through that environment variable.

### Elasticsearch passwords in connection URIs

**2026-10-spring-projects-spring-boot-release-notes:** Passwords containing a colon now work with authentication configured through `spring.elasticsearch.uris`.

### Embedded LDAPS

**4.1.0:** Set `spring.ldap.embedded.ssl.bundle` to the name of an SSL bundle to enable TLS for the auto-configured embedded LDAP server.

## Pulsar

### Apache Pulsar deprecation

**2026-11-spring-projects-spring-boot-release-notes:** Spring Boot 4.2.0 deprecates its Apache Pulsar integration. [Deprecation](https://github.com/spring-projects/spring-boot/issues/52752)

### Pulsar topic defaults

**3.4.0:** Set `spring.pulsar.defaults.topic.tenant` and `spring.pulsar.defaults.topic.namespace` to qualify short topic names for both producers and consumers. Use `spring.pulsar.defaults.topic.enabled=false` to disable these defaults or supply a `PulsarTopicBuilder` bean to customize how names are resolved.

### Pulsar listener configuration

**3.4.0:** `spring.pulsar.consumer.subscription.name` now also applies to the auto-configured listener container. Set `spring.pulsar.listener.concurrency` for container concurrency and `spring.pulsar.client.threads.io` or `spring.pulsar.client.threads.listener` for the client's broker I/O and listener thread pools.

## JMS and embedded brokers

### JMS client auto-configuration

**4.0.0:** JMS auto-configuration now provides an injectable `JmsClient` alongside `JmsTemplate` and `JmsMessagingTemplate`.

### JMS destination caching

**4.0.0-framework-7:** The default `SimpleDestinationResolver` caches session-resolved queues and topics for `JmsTemplate` and listener containers. Configure a `DynamicDestinationResolver` if each call needs fresh resolution.

### JMS listener idle limits

**3.4.0-framework-6.2:** With the default executor, `DefaultMessageListenerContainer` applies `idleReceivesPerTaskLimit` to surplus consumers above `concurrentConsumers`. Set `maxMessagesPerTask` as well to apply the idle limit to core consumers.

### Simple JMS listener container factory

**4.1.0:** Use Boot’s simple JMS listener container factory configurer to apply Boot’s settings when building a factory for `SimpleMessageListenerContainer`. [JMS container selection](https://docs.spring.io/spring-framework/reference/7.0/integration/jms/using.html#jms-mdp)

### Embedded ActiveMQ Classic broker

**3.4.0:** Add `org.apache.activemq:activemq-broker` to enable embedded broker auto-configuration. The ActiveMQ starter supplies only the client.

### Embedded Artemis temporary directory

**4.0.7:** The temporary directory created by Artemis auto-configuration no longer has a predictable path. Configure the broker's data directory explicitly if you need a fixed location. [CVE-2026-41001](https://spring.io/security/cve-2026-41001)

## RabbitMQ addresses and Streams

### Percent-encoded RabbitMQ addresses

**2026-11-spring-projects-spring-boot-release-notes:** Boot 4.0.10, 4.1.3, and 4.2.0 decode percent-encoded values in RabbitMQ address properties. AMQP URI values are decoded even when the port is omitted. [Address properties](https://github.com/spring-projects/spring-boot/issues/52631) · [URIs without a port](https://github.com/spring-projects/spring-boot/issues/52777)

### RabbitMQ port with TLS enabled

**2026-11-spring-projects-spring-boot-release-notes:** In 4.0.10 and 4.1.3, RabbitMQ addresses with no explicit port use the AMQPS port when TLS is enabled, including when an SSL bundle enables it. [TLS port](https://github.com/spring-projects/spring-boot/pull/52523) · [SSL bundle port](https://github.com/spring-projects/spring-boot/pull/52437)

### RabbitMQ Streams TLS and service connections

**4.1.0:** Set `spring.rabbitmq.stream.ssl.enabled=true` or name an SSL bundle with `spring.rabbitmq.stream.ssl.bundle`. For Testcontainers, expose port `5552` and use `@ServiceConnection(type = RabbitStreamConnectionDetails.class)`. For Docker Compose, publish container port `5552`, with `rabbitmq_stream` enabled in both setups.
