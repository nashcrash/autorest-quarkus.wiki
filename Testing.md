# Testing

`autorest-quarkus-test` is a small test engine that lets you write REST (and Kafka) integration tests for a generated API purely by **declaring YAML test cases** — no per-endpoint test method to write, no boilerplate REST-assured code per case. Source: `io.github.nashcrash.autorest.testengine` (main) and the worked example under `autorest-quarkus-test/src/test`.

## Goal

For a typical CRUD resource generated via [`@ResourceAPI`](ResourceAPI-Annotation), you'd otherwise write a JUnit method per scenario (get, find, create, update, patch, delete, ...), each with its own REST-assured `given()/when()/then()` chain and JSON fixture wiring. This module inverts that: you write **one** `@QuarkusTest` class (with almost no code) plus a list of test cases in YAML, each case describing a request and the expected response. The engine (`AbstractTestEngine`) turns that list into a single parameterized-style JUnit test that iterates and executes every case.

## Setup: adding the dependency

Add `autorest-quarkus-test` as a test-scope dependency. The module itself brings in (mirrored from its `pom.xml`; entries marked `provided` do **not** reach your project, add them yourself with test scope):

- `io.quarkus:quarkus-junit5` — `@QuarkusTest` support
- `io.rest-assured:rest-assured` — the HTTP client used to fire requests
- `io.quarkus:quarkus-config-yaml` — lets Quarkus/SmallRye Config read `.yaml` config files (the test-case YAML fragments)
- `io.quarkus:quarkus-jdbc-h2` (`provided` scope) — in-memory H2 database for SQL-backed entities
- `io.quarkus:quarkus-mongodb-client` / `quarkus-mongodb-panache` — Mongo client/Panache support
- `io.smallrye.reactive:smallrye-reactive-messaging-in-memory` (`provided` scope) — in-memory channels; **always required**, even without messaging, because `AbstractTestEngine` always injects the `InMemoryConnector`
- `de.flapdoodle.embed:de.flapdoodle.embed.mongo` (`provided` scope) — embedded MongoDB used by `EmbeddedMongoReplicaSetTestResource`
- `com.fasterxml.jackson.dataformat:jackson-dataformat-yaml` — used internally to parse `import-mongo.yaml`
- also: `jackson-datatype-jsr310`, `org.mockito:mockito-core`, `microprofile-metrics-api`

Since 1.5.17 the test module no longer brings Hibernate ORM: SQL projects declare `quarkus-hibernate-orm-panache` (or the reactive variant) themselves, as they already need it for their entities.

## `AbstractTestEngine` reference

Your test class extends `AbstractTestEngine`. In the current version you typically don't call `init(...)` at all — see [Auto-discovery of test-case properties](#auto-discovery-of-test-case-properties-testengineproperties) below — but the method still exists, in three overloads, for cases where you want to bypass auto-discovery:

```java
public abstract class AbstractTestEngine {
    protected List<TestCasesProperties> testCasesProperties;

    public void init();
    public void init(List<TestCasesProperties> testCasesProperties);
    public void init(TestCasesProperties... testCasesProperties);

    @Test
    public void runConfiguredTests() throws Exception;

    protected void singleTest(TestCasesProperties testCasesProperties, String testName) throws Exception;
    protected void propertiesTest(TestCasesProperties testCasesProperties) throws Exception;
    protected void runTest(TestCasesProperties.TestCase testCase) throws Exception;

    protected void prepareMocks(TestCasesProperties.TestCase testCase);
    protected void beforeTest(TestCasesProperties.TestCase testCase);
    protected void executeTest(TestCasesProperties.TestCase testCase) throws Exception;
    protected void afterTest(TestCasesProperties.TestCase testCase);
}
```

- `init()` (no-arg) — the auto-discovering entry point (new). Runs `ClasspathTestPropertiesScanner.discover(...)`, fails with `IllegalStateException("No @TestEngineProperties mappings found on the classpath")` if nothing is found, otherwise resolves every discovered interface as a SmallRye `@ConfigMapping` and populates `testCasesProperties` from all of them. See below for the full mechanism.
- `init(List<TestCasesProperties>)` / `init(TestCasesProperties...)` — the explicit overloads: store exactly the mappings you pass in, bypassing classpath scanning entirely. Useful if you want one test class to run only a hand-picked subset of suites.
- `runConfiguredTests()` — the **single** `@Test` method inherited by every subclass. If `testCasesProperties` is still `null` — i.e. nothing called `init(...)` explicitly — it calls the no-arg `init()` itself first. It then loops over every `TestCasesProperties` in the (now populated) list, and for each one, over every `TestCase` returned by `cases()`, calling `runTest(testCase)`. This is the only JUnit test method that ever runs — one method covers an arbitrary number of YAML-declared cases, whether resolved automatically or supplied explicitly.
- `singleTest(...)` / `propertiesTest(...)` — helper methods for running a single named case, or all cases of one `TestCasesProperties`, outside of `runConfiguredTests()` (e.g. from a custom test method). If overridden, they must stay `public` and parameterless per-call convention noted in the source comments (they are invoked directly by name, not through JUnit's test discovery).
- `runTest(testCase)` — the fixed pipeline for one case: `prepareMocks(testCase)` → `beforeTest(testCase)` → `executeTest(testCase)` → `afterTest(testCase)`. All four are `protected` and meant to be overridden in your subclass when you need extra behavior beyond the defaults.
  - `prepareMocks(...)` — no-op by default; override to set up Mockito mocks (e.g. `@InjectMock` REST clients) per test case, typically inspecting `testCase.mocks()` (a list of `Mock { type(), name(), config() }` entries you interpret yourself).
  - `beforeTest(...)` — default behavior switches any channel named in `testCase.inputChannels()` to in-memory via `InMemoryConnector.switchIncomingChannelsToInMemory(topic)`, and any channel in `testCase.outputChannels()` via `switchOutgoingChannelsToInMemory(topic)`. This is what makes the Kafka branch (below) work without a real broker.
  - `executeTest(...)` — the core of the engine; see the two execution branches below.
  - `afterTest(...)` — default behavior clears in-memory channels (`InMemoryConnector.clear()`) and sleeps 100ms, to avoid one case's leftover messages interfering with the next.

### Two execution branches: REST vs KAFKA

`executeTest(testCase)` branches on `testCase.type()` (case-insensitive):

**`"KAFKA"`**: 
- For each entry in `testCase.toSendMessages()`, it gets an `InMemorySource` for the given `channel()` and sends a message — either raw string data (`mockMessage.data()`), or, if `clazz()` is set, an instance of that class deserialized from `data()` (inline JSON) or `fileData()` (a classpath JSON file), via Jackson.
- For each entry in `testCase.expectedMessages()`, it gets an `InMemorySink` for `channel()` and waits (`waitFor(...)`, polling every 100ms) up to `maxWaitingMillisecondForMessages()` for at least as many messages as expected. If `clazz()` is set, expected and received payloads are compared as deserialized objects (via the lenient `jsonMatcher`, see below); otherwise `data()` is treated as a comma-separated list of raw strings compared with plain `assertEquals` against each received payload, in order.

**Anything else (default `"GET"`, or `POST`/`PUT`/`PATCH`/`DELETE`/...)**: a plain REST-assured call.
- Builds the request with `given().headers(...).queryParams(...)`, optionally `.contentType(...)`, and a body from either `testCase.body()` (inline string) or `testCase.fileBody()` (classpath file, read via `readFile(...)`).
- Invokes `.request(testCase.type(), testCase.url().get())`.
- Asserts, only for whichever of these the case actually declares: `expectedStatus()` (exact status code), `expectedContentType()` (exact content type), `expectedBody()` / `expectedFileBody()` (via `jsonMatcher`, inline string or classpath file respectively), `expectedHeaders()` (each declared header must equal the actual header value).

### The lenient partial-JSON `jsonMatcher`

`jsonMatcher(expectedValue)` returns a Hamcrest `Matcher<String>` that parses both the expected and actual bodies as Jackson `JsonNode` trees and compares them recursively (`checkNode(...)`) with these rules:

- **Objects**: every key present in the **expected** object must exist in the actual object with an equal (recursively-checked) value. Keys present in the actual object but **not** in the expected object are ignored.
- **Arrays**: compared element by element, in order, **up to the number of elements in the expected array** — if the expected array has fewer elements than the actual one, only that prefix is checked; if the actual array has fewer elements, the match fails.
- **Scalars**: text compared as text, numbers compared with `asDouble()` equality, booleans compared as booleans; a `null` in expected must match a `null` in actual and vice versa; type mismatches (e.g. expected text vs. actual number) fail.

This is why your fixtures don't need to spell out every server-generated field (like an id, `businessKey`, `insertionDate`, or `lastModifiedDate`) unless you actually want to assert on it — you can omit a field entirely from the expected JSON and any actual value (including one that changes between test runs) is accepted. See below where `expected_create.json` deliberately **omits** `id`, `businessKey` and the audit fields, while `expected_patch.json` asserts real values (`"MTAwMDU1"`, `"TEST"`) for the fields that are known up front.

### No response capture, no chaining between cases

A `TestCase` is a pure request/assert declaration: look at `TestCasesProperties.TestCase` (`name`, `type`, `url`, `query`, `body`/`fileBody`, `headers`, `contentType`, the `expected*` keys, and the Kafka-only keys) and you'll find **no key that stores part of a response**. `executeTest(...)` matches that: it builds the REST-assured request, fires it, runs the declared assertions on the `ValidatableResponse`, and drops it. Nothing is extracted, saved, or substituted into a later case's `url` or `body`.

The practical consequence for 2.0.0: **a test cannot reuse a server-generated identifier.** A `POST` returns a document whose `id` is a fresh random ULID and — unless the key is derived — whose `businessKey` is a fresh random ULID too, and no later case can reference either. Three ways to work with that:

1. **Declare `businessKeyFields`** on the test entity, as the reference `Entity` does. The business key then becomes a pure function of the request body (`Base64("100055")` → `MTAwMDU1`), so you can write it as a constant in the YAML and immediately exercise `GET`/`DELETE {base}/businessKey/{...}` on a record you just created.
2. **Work against preloaded fixtures**, whose `_id`/`businessKey` you chose yourself in `import-mongo.yaml` — this is what the `get`, `patch`, `update` and `delete` cases do.
3. **Assert only on fields you control** (the lenient `jsonMatcher` lets you omit `id`/`businessKey` entirely) and keep the created record out of later cases.

If you genuinely need chaining — create, read the generated id back, then use it — write an ordinary JUnit test method, or override `beforeTest(...)`/`afterTest(...)` in your subclass, where you have the full REST-assured and repository API available.

## Auto-discovery of test-case properties: `@TestEngineProperties`

You no longer need to `@Inject` each `TestCasesProperties` mapping into your test class and call `init(...)` yourself. Annotate every `@ConfigMapping` interface that extends `TestCasesProperties` with the marker annotation `@TestEngineProperties`, and the engine finds it automatically at runtime.

### `@TestEngineProperties`

Source: `io.github.nashcrash.autorest.testengine.TestEngineProperties`.

```java
@Inherited
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface TestEngineProperties {
}
```

A bare marker annotation (no members), placed directly on the `@ConfigMapping` interface itself — not on the test class:

```java
@ConfigMapping(prefix = "entity-test")
@TestEngineProperties
public interface EntityTestProperties extends TestCasesProperties {
}
```

### `ClasspathTestPropertiesScanner`

Source: `io.github.nashcrash.autorest.testengine.ClasspathTestPropertiesScanner`. Its `discover(ClassLoader classLoader)` method finds every interface on the classpath that is (a) assignable to `TestCasesProperties` and (b) annotated `@TestEngineProperties`:

- It builds the set of classpath roots by walking the `URLClassLoader` parent chain (reading each level's `getURLs()`) **and** by splitting the `java.class.path` system property — so it covers both `target/test-classes`-style directories and jar files.
- For every `.class` file found under those roots (`scanDirectory` for directories, `scanJar` for jars), it first does a **raw byte-array search** for the JVM annotation descriptor `Lio/github/nashcrash/autorest/testengine/TestEngineProperties;` inside the unparsed `.class` bytes. A class is only actually loaded (`Class.forName(...)`) and reflectively inspected if that descriptor is present in its bytes — this keeps a large classpath scan fast, since most classes are rejected without ever being loaded by the classloader.
- A class only ends up in the discovered set once loaded if `clazz.isInterface()`, `TestCasesProperties.class.isAssignableFrom(clazz)`, and `clazz.isAnnotationPresent(TestEngineProperties.class)` are all true. Results are deduplicated and returned sorted by class name, for deterministic ordering.

### Narrowing the scan: `autorest.testengine.scan-package`

This is a plain **JVM system property**, not a Quarkus/MicroProfile Config property — the scanner reads it with `System.getProperty("autorest.testengine.scan-package", "")`, so setting it in `application.properties`/`application.yaml` has **no effect**.

Maven Surefire (and Failsafe) run tests in a **forked JVM** by default, and that forked JVM does not automatically inherit either the Maven build's own `-D` flags or `<properties>` values — a system property only reaches the test JVM if it's explicitly declared under `<systemPropertyVariables>` in the plugin's `<configuration>`. The recommended way to wire this up is a Maven property with a default, referenced from `systemPropertyVariables` via `${...}`, so it can still be overridden per-invocation from the command line:

```xml
<project>
    <properties>
        <!-- ... -->
        <autorest.testengine.scan-package>com.example.catalog</autorest.testengine.scan-package>
    </properties>

    <build>
        <plugins>
            <plugin>
                <artifactId>maven-surefire-plugin</artifactId>
                <configuration>
                    <systemPropertyVariables>
                        <!-- ... any other system properties you already set ... -->
                        <autorest.testengine.scan-package>${autorest.testengine.scan-package}</autorest.testengine.scan-package>
                    </systemPropertyVariables>
                </configuration>
            </plugin>
            <!-- If you also run *IT integration tests via Failsafe, it forks its own JVM too,
                 so the same block must be repeated in its configuration: -->
            <plugin>
                <artifactId>maven-failsafe-plugin</artifactId>
                <configuration>
                    <systemPropertyVariables>
                        <autorest.testengine.scan-package>${autorest.testengine.scan-package}</autorest.testengine.scan-package>
                    </systemPropertyVariables>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

With this in place:

- `mvn test` (no flags) uses the default declared in `<properties>` (`com.example.catalog` above).
- `mvn test -Dautorest.testengine.scan-package=com.other.package` overrides the Maven property, which then flows through `${autorest.testengine.scan-package}` into the forked test JVM's system properties — no need to touch `systemPropertyVariables` itself to override it per-run.

(Writing a literal value directly inside `systemPropertyVariables` instead of `${...}` also works, but loses the ability to override it from the command line without editing the pom.)

The value is used as a **single string prefix**, matched against each candidate's fully-qualified class name (`className.startsWith(basePackage)`) — it is not a comma-separated list of multiple packages, just one prefix. Left unset or empty, every `@TestEngineProperties`-annotated interface on the whole classpath is considered. Narrowing it speeds up the scan on large classpaths/multi-module builds, since directories and jars that can't possibly contain a match are skipped faster.

### What this replaces

With auto-discovery, the test class itself needs no wiring at all:

```java
@QuarkusTest
@TestProfile(TestEngineProfile.class)
@QuarkusTestResource(EmbeddedMongoReplicaSetTestResource.class)
public class EngineTest extends AbstractTestEngine {
}
```

No `@Inject`, no `@BeforeEach`, no explicit `init(...)` call. `runConfiguredTests()` calls the no-arg `init()` automatically the first time it runs (since `testCasesProperties` starts out `null`), which in turn calls `ClasspathTestPropertiesScanner.discover(...)`, registers every discovered interface as a SmallRye `@ConfigMapping`, and resolves+populates `testCasesProperties` from all of them.

If you'd rather not rely on classpath scanning — for example, to run only a specific subset of suites from a given test class — the explicit `init(TestCasesProperties...)` / `init(List<TestCasesProperties>)` overloads described above remain available as an opt-out.

## `TestCasesProperties` / `TestCase` YAML schema

`TestCasesProperties` is a SmallRye `@ConfigMapping`-friendly interface; your project extends it once per resource/entity, and each extension is bound to its own config prefix.

```java
public interface TestCasesProperties {
    List<TestCase> cases();

    interface TestCase {
        String name();
        @WithDefault("GET") String type();
        Optional<String> url();
        Optional<String> query();
        Optional<String> body();
        Optional<String> fileBody();
        Optional<String> headers();
        Optional<String> contentType();
        Optional<Integer> expectedStatus();
        Optional<String> expectedContentType();
        Optional<String> expectedBody();
        Optional<String> expectedFileBody();
        Optional<String> expectedHeaders();
        Optional<List<Mock>> mocks();
        Optional<List<String>> inputChannels();
        Optional<List<String>> outputChannels();
        Optional<List<MockMessage>> toSendMessages();
        Optional<List<MockMessage>> expectedMessages();
        @WithDefault("5000") Long maxWaitingMillisecondForMessages();

        interface Mock {
            String type();
            Optional<String> name();
            Map<String, String> config();
        }

        interface MockMessage {
            String channel();
            Optional<String> data();
            Optional<String> fileData();
            Optional<String> clazz();
        }
    }
}
```

Field reference (YAML keys use kebab-case, e.g. `expected-status` for `expectedStatus()`, per SmallRye Config's default mapping):

| YAML key | Java accessor | Meaning |
|---|---|---|
| `name` | `name()` | Unique case name (used by `singleTest(...)` lookup, and printed in test output). |
| `type` | `type()` | HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, ...) — default `GET` — or `KAFKA` to switch to the Kafka branch. |
| `url` | `url()` | Request URL (REST branch only). |
| `query` | `query()` | Raw query string, e.g. `key1=val1&key2=val2`, parsed into query params. |
| `body` | `body()` | Inline request body string. |
| `file-body` | `fileBody()` | Classpath path to a file used as the request body. |
| `headers` | `headers()` | Raw header string, same `key=value` parsing as `query`. |
| `content-type` | `contentType()` | Request `Content-Type`. |
| `expected-status` | `expectedStatus()` | Expected HTTP status code. |
| `expected-content-type` | `expectedContentType()` | Expected response `Content-Type`. |
| `expected-body` | `expectedBody()` | Inline expected JSON body, checked with the lenient `jsonMatcher`. |
| `expected-file-body` | `expectedFileBody()` | Classpath path to the expected JSON body file. |
| `expected-headers` | `expectedHeaders()` | Expected response headers, same `key=value` parsing. |
| `mocks` | `mocks()` | List of `{ type, name, config }` — interpreted by your own `prepareMocks(...)` override; not used by the base engine. |
| `input-channels` | `inputChannels()` | Channel names to switch to in-memory incoming (Kafka branch setup, `beforeTest`). |
| `output-channels` | `outputChannels()` | Channel names to switch to in-memory outgoing (Kafka branch setup, `beforeTest`). |
| `to-send-messages` | `toSendMessages()` | List of `{ channel, data, fileData, clazz }` messages to publish before assertions (Kafka branch). |
| `expected-messages` | `expectedMessages()` | List of `{ channel, data, fileData, clazz }` messages expected to be received (Kafka branch). |
| `max-waiting-millisecond-for-messages` | `maxWaitingMillisecondForMessages()` | Poll timeout waiting for expected Kafka messages — default `5000` (ms). |

## `TestEngineProfile`: auto-discovery of YAML fragments

```java
public class TestEngineProfile implements QuarkusTestProfile {
    public String getConfigProfile();          // returns "engine-test"
    public Map<String, String> getConfigOverrides();
}
```

(This class was named `EngineTestProfile` in earlier versions of the library; it was renamed to `TestEngineProfile` with no behavior change.)

`TestEngineProfile` activates the `engine-test` Quarkus config profile and scans the test classpath for **every** file matching `application-engine-test*.yaml`. It sorts them so the base `application-engine-test.yaml` comes first, then sets `quarkus.config.locations` to the comma-joined list of discovered files (throwing `IllegalStateException` if none are found).

The practical consequence: adding a new entity's test suite is just **"drop a new `application-engine-test-<name>.yaml` file on the test classpath"** — no code change to `TestEngineProfile` or to the `@TestProfile` annotation is needed; the file is picked up automatically the next time tests run.

## Mongo data preload

For Mongo-backed entities, `@QuarkusTestResource(EmbeddedMongoReplicaSetTestResource.class)` boots an embedded, single-node **replica-set** MongoDB (a real replica set is required because the generated reactive/transactional code paths rely on replica-set-only features) using `de.flapdoodle.embed.mongo`, waits for the node to become PRIMARY, and then loads fixture data via `MongoImportLoader.load(client, "import-mongo.yaml")`. The same requirement applies outside tests: the MongoDB used in dev and production must also be a replica set — see [Getting Started](Getting-Started#mongodb-run-it-as-a-replica-set).

`MongoImportLoader` reads the YAML file with a Jackson `ObjectMapper(new YAMLFactory())`, maps it to a `record ImportSpec(String database, Map<String, List<Map<String, Object>>> collections)`, and inserts each collection's documents with `MongoCollection.insertMany(...)`.

YAML shape (mirroring the reference `src/test/resources/import-mongo.yaml`):

```yaml
database: test

collections:
  entity:
    - _id: "MTAwMDU1"
      businessKey: "MTAwMDU1"
      insertionUser: "TEST"
      lastModifiedUser: "TEST"
      eventCode: "100055"
      transactionType: "BT"
      value: 12.35
      movements:
        - code: "321"
          description: "Label 321"
```

Since 2.0.0 a fixture document must carry **both** identifiers: `_id` (the technical id of that one version) and `businessKey` (the stable identifier the `/businessKey/{businessKey}` endpoints resolve). The reference fixtures happen to use the same value for both, because `Entity` declares `businessKeyFields = {"eventCode"}` and `MTAwMDU1` is `Base64("100055")` — but that is a convenience for readable test data, not a rule: in real data `_id` is a random ULID and only `businessKey` is derived. A document without `businessKey` is loaded fine, but every business-key endpoint and every uniqueness check will behave as if the entity did not exist.

> **Historical fixtures need explicit validity dates.** `MongoImportLoader` does a plain `insertMany(...)` of exactly what the YAML says — the mapper's `@AfterMapping` hook (which normally stamps `startValidityDate`) is never involved on import. So for a historical entity you must write `startValidityDate` (and `endValidityDate`, `null` for the open version) yourself in the fixture; otherwise all versions look open and `findCurrentByBusinessKey` returns whichever one Mongo yields first. Remember the half-open `[startValidityDate, endValidityDate)` convention: a closed version's `endValidityDate` is the next version's `startValidityDate`.

## SQL data preload

For SQL-backed entities, data preload uses the **standard Quarkus/Hibernate mechanism** — `import.sql` (or a configured `data.sql`) on the classpath is executed automatically against the H2 in-memory database when Hibernate ORM starts. This is not a custom feature of this library; it's the normal Quarkus dev/test convention. The reference example module currently only demonstrates the MongoDB path (`Entity` in the worked example is Mongo-backed), but the same `AbstractTestEngine`/YAML-case mechanism works unchanged against a SQL entity — only the data-preload file differs. Illustrative example for a hypothetical SQL entity (`Product`, mapped to table `product`):

```sql
-- src/test/resources/import.sql (illustrative — not present in the reference module)
INSERT INTO product (id, code, name, price) VALUES (1, 'SKU123', 'Widget', 9.99);
INSERT INTO product (id, code, name, price) VALUES (2, 'SKU456', 'Gadget', 19.99);
```

## Full worked recipe

This mirrors the actual example under `autorest-quarkus-test/src/test`, built around the `Entity` class ([`@ResourceAPI(basePath = "/entity", dto = EntityDTO.class, businessKeyFields = {"eventCode"})`](ResourceAPI-Annotation), a Mongo entity — also `@Reactive` and `@ResourceClient(configKey = "microservice")` — with `eventCode`, `transactionType`, `value`, `dataIn`/`dataOut` and a `List<SubEntity> movements`).

**1. Declare a `@ConfigMapping` extension of `TestCasesProperties` per entity, marked `@TestEngineProperties` so it's picked up by auto-discovery:**

```java
@ConfigMapping(prefix = "entity-test")
@TestEngineProperties
public interface EntityTestProperties extends TestCasesProperties {
}
```

**2. Write `application-engine-test-entity.yaml`** — a `constant.entity.*` block of reusable values plus an `entity-test.cases:` list:

```yaml
constant:
  entity:
    entity-name: entity
    entity-base-path: /entity
    test-data:
      id: MTAwMDU1
      business-key: MTAwMDU1
      expected-get: "testdata/entity/expected_get.json"
      expected-find: "testdata/entity/expected_find.json"
      expected-create: "testdata/entity/expected_create.json"
      expected-update: "testdata/entity/expected_get.json"
      expected-patch: "testdata/entity/expected_patch.json"

entity-test:
  cases:
    - name: get-${constant.entity.entity-name}-ok
      type: GET
      url: ${constant.rootPath}${constant.entity.entity-base-path}/${constant.entity.test-data.id}
      expected-status: 200
      expected-file-body: ${constant.entity.test-data.expected-get}
    - name: create-${constant.entity.entity-name}-ok
      type: POST
      headers: x-custom-username=TEST
      url: ${constant.rootPath}${constant.entity.entity-base-path}
      content-type: application/json
      file-body: "testdata/${constant.entity.entity-name}/new.json"
      expected-status: 201
      expected-file-body: ${constant.entity.test-data.expected-create}
    - name: patch-${constant.entity.entity-name}-ok
      type: PATCH
      headers: x-custom-username=TEST
      url: ${constant.rootPath}${constant.entity.entity-base-path}
      content-type: application/json
      body: '{"id":"MTAwMDU1","eventCode":"100055","value":12.36}'
      expected-status: 200
      expected-file-body: ${constant.entity.test-data.expected-patch}
    - name: get-by-business-key-${constant.entity.entity-name}-ok
      type: GET
      url: ${constant.rootPath}${constant.entity.entity-base-path}/businessKey/${constant.entity.test-data.business-key}
      expected-status: 200
      expected-file-body: ${constant.entity.test-data.expected-patch}
    - name: delete-${constant.entity.entity-name}-ok
      type: DELETE
      headers: x-custom-username=TEST
      url: ${constant.rootPath}${constant.entity.entity-base-path}/businessKey/${constant.entity.test-data.business-key}
      expected-status: 204
    - name: delete-${constant.entity.entity-name}-unknown-business-key
      type: DELETE
      headers: x-custom-username=TEST
      url: ${constant.rootPath}${constant.entity.entity-base-path}/businessKey/UNKNOWN
      expected-status: 404
```

(the reference file also declares a `find` and an `update`/`PUT` case in the same style, plus a `application-engine-test.yaml` base fragment that just holds `constant.rootPath: ""`.)

Three things to note about the 2.0.0 case list:

- the constants block now carries a `business-key` next to `id`, because the two are used on different URLs: `id` on `GET {base}/{id}` and in the `PATCH` body, `business-key` on `GET`/`DELETE {base}/businessKey/{...}`;
- the **delete case targets the business-key path** — `DELETE {base}/{id}` no longer exists in the generated API (see [Reactive APIs and REST Clients](Reactive-and-Client)), so a case pointing at it now fails with `405`/`404` instead of deleting anything;
- the cases run **in declaration order within one suite**, which is why `get-by-business-key` asserts `expected_patch.json` (the preceding `PATCH` case already changed `value` to `12.36`) and why the `delete` cases come last. Ordering is the only form of coupling between cases the engine offers — see below.

**3. Provide JSON fixtures** under `testdata/entity/` — e.g. `expected_get.json` (full document as returned by `GET /entity/{id}`), `new.json` (the POST body), `expected_create.json` (expected response to the create), `expected_patch.json` (expected response after the PATCH).

**4. Preload Mongo data** in `import-mongo.yaml`, and write the test class — with `@TestEngineProperties` auto-discovery, no injection or setup method is needed:

```java
@QuarkusTest
@TestProfile(TestEngineProfile.class)
@QuarkusTestResource(EmbeddedMongoReplicaSetTestResource.class)
public class EngineTest extends AbstractTestEngine {
}
```

(The real example also declares a second and third suite, `SubEntityTestProperties` and `InternalEntityTestProperties`, each with its own `@ConfigMapping` prefix and `@TestEngineProperties` marker. `runConfiguredTests()` picks up all three automatically in a single run — adding a new suite to this test class means writing its `@ConfigMapping` interface and YAML fragment, nothing else.)

### How `x-custom-username` flows into the response

The `create`, `update`, `patch` and `delete` cases above set `headers: x-custom-username=TEST`. This custom header is read by the generated resource's context/audit handling (see [Context and Headers](Context-and-Headers)) and used to populate the entity's audit fields — `insertionUser`/`lastModifiedUser` — on [`AbstractDTO`](Entities-and-DTOs). The fixtures illustrate this well: `expected_create.json` simply **omits** `id`, `businessKey` and the audit fields altogether (thanks to the lenient `jsonMatcher`, an omitted expected field is never checked, which is convenient since a freshly-generated id can't be predicted ahead of time), while `expected_patch.json` explicitly asserts the real audit values populated from the header:

```json
{
  "id": "MTAwMDU1",
  "insertionUser": "TEST",
  "lastModifiedUser": "TEST",
  "eventCode": "100055",
  "transactionType": "BT",
  "value": 12.36,
  "movements": [ ... ]
}
```

Because `jsonMatcher` is lenient about extra/omitted actual fields but strict about the fields it does check, this fixture only needs to declare the fields you actually want to assert — `movements` is checked in full here because the fixture includes it, but nothing stops you from omitting fields you don't care about in a given case.

### What `MTAwMDU1` actually is

`MTAwMDU1` is `Base64("100055")`, i.e. `IdUtils.generateId("100055")` applied to the `eventCode` of the first preloaded document. Since 2.0.0 it is the **business key** of that entity, not a derived id: `Entity` declares `businessKeyFields = {"eventCode"}`, and the generated mapper override feeds `businessKey` — the Mongo `_id` is always a random ULID (see [Identifiers](Identifiers)).

It still appears as an `id` in the fixtures and in the `GET {base}/{id}`/`PATCH` cases only because `import-mongo.yaml` deliberately preloads documents whose `_id` **and** `businessKey` are both set to that same readable value:

```yaml
- _id: "MTAwMDU1"
  businessKey: "MTAwMDU1"
  eventCode: "100055"
```

That is a test-data convenience that keeps one constant usable on both URL shapes. A record created through `POST` behaves differently and is the honest case: its `_id` is a random ULID, while its `businessKey` is still `MTAwMDU1`-style, derived from the `eventCode` in the request body — which is exactly why declaring `businessKeyFields` is the recommended way to get a predictable handle in an engine that cannot capture a response (see [No response capture, no chaining between cases](#no-response-capture-no-chaining-between-cases)).

## See also

- [Getting Started](Getting-Started)
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation)
- [Context and Headers](Context-and-Headers)
- [Entities and DTOs](Entities-and-DTOs)
