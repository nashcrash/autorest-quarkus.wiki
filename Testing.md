# Testing

`autorest-quarkus-test` is a small test engine that lets you write REST (and Kafka) integration tests for a generated API purely by **declaring YAML test cases** — no per-endpoint test method to write, no boilerplate REST-assured code per case. Source: `io.github.nashcrash.autorest.testengine` (main) and the worked example under `autorest-quarkus-test/src/test`.

## Goal

For a typical CRUD resource generated via [`@ResourceAPI`](ResourceAPI-Annotation.md), you'd otherwise write a JUnit method per scenario (get, find, create, update, patch, delete, ...), each with its own REST-assured `given()/when()/then()` chain and JSON fixture wiring. This module inverts that: you write **one** `@QuarkusTest` class (with almost no code) plus a list of test cases in YAML, each case describing a request and the expected response. The engine (`AbstractTestEngine`) turns that list into a single parameterized-style JUnit test that iterates and executes every case.

## Setup: adding the dependency

Add `autorest-quarkus-test` as a test-scope dependency. The module itself brings in (mirrored from its `pom.xml`):

- `io.quarkus:quarkus-junit5` — `@QuarkusTest` support
- `io.rest-assured:rest-assured` — the HTTP client used to fire requests
- `io.quarkus:quarkus-config-yaml` — lets Quarkus/SmallRye Config read `.yaml` config files (the test-case YAML fragments)
- `io.quarkus:quarkus-jdbc-h2` — in-memory H2 database for SQL-backed entities
- `io.quarkus:quarkus-mongodb-client` / `quarkus-mongodb-panache` — Mongo client/Panache support
- `io.smallrye.reactive:smallrye-reactive-messaging-in-memory` — in-memory channels for the Kafka-style test branch
- `de.flapdoodle.embed:de.flapdoodle.embed.mongo` (`provided` scope) — embedded MongoDB used by `EmbeddedMongoReplicaSetTestResource`
- `com.fasterxml.jackson.dataformat:jackson-dataformat-yaml` — used internally to parse `import-mongo.yaml`
- also: `quarkus-hibernate-orm-panache`, `jackson-datatype-jsr310`, `org.mockito:mockito-core`, `microprofile-metrics-api`

## `AbstractTestEngine` reference

Your test class extends `AbstractTestEngine` and calls `init(...)` with one or more `TestCasesProperties` instances (typically injected `@ConfigMapping` beans):

```java
public abstract class AbstractTestEngine {
    protected List<TestCasesProperties> testCasesProperties;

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

- `init(TestCasesProperties...)` — stores the list of `TestCasesProperties` sources this engine instance will run. Call it once, typically from a `@BeforeEach` setup method.
- `runConfiguredTests()` — the **single** `@Test` method inherited by every subclass. It loops over every `TestCasesProperties` passed to `init(...)`, and for each one, over every `TestCase` returned by `cases()`, calling `runTest(testCase)`. This is the only JUnit test method that ever runs — one method covers an arbitrary number of YAML-declared cases.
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

This is why your fixtures don't need to spell out every server-generated field (like an id, `insertionDate`, or `lastModifiedDate`) unless you actually want to assert on it — you can omit a field entirely from the expected JSON and any actual value (including one that changes between test runs) is accepted. See below where `expected_create.json` deliberately includes `"insertionUser": null, ...` fields alongside real ones, and `expected_patch.json` asserts real values (`"TEST"`) for the same fields once they are populated.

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

## `EngineTestProfile`: auto-discovery of YAML fragments

```java
public class EngineTestProfile implements QuarkusTestProfile {
    public String getConfigProfile();          // returns "engine-test"
    public Map<String, String> getConfigOverrides();
}
```

`EngineTestProfile` activates the `engine-test` Quarkus config profile and scans the test classpath for **every** file matching `application-engine-test*.yaml`. It sorts them so the base `application-engine-test.yaml` comes first, then sets `quarkus.config.locations` to the comma-joined list of discovered files (throwing `IllegalStateException` if none are found).

The practical consequence: adding a new entity's test suite is just **"drop a new `application-engine-test-<name>.yaml` file on the test classpath"** — no code change to `EngineTestProfile` or to the `@TestProfile` annotation is needed; the file is picked up automatically the next time tests run.

## Mongo data preload

For Mongo-backed entities, `@QuarkusTestResource(EmbeddedMongoReplicaSetTestResource.class)` boots an embedded, single-node **replica-set** MongoDB (a real replica set is required because the generated reactive/transactional code paths rely on replica-set-only features) using `de.flapdoodle.embed.mongo`, waits for the node to become PRIMARY, and then loads fixture data via `MongoImportLoader.load(client, "import-mongo.yaml")`.

`MongoImportLoader` reads the YAML file with a Jackson `ObjectMapper(new YAMLFactory())`, maps it to a `record ImportSpec(String database, Map<String, List<Map<String, Object>>> collections)`, and inserts each collection's documents with `MongoCollection.insertMany(...)`.

YAML shape:

```yaml
database: test

collections:
  entity:
    - _id: "MTAwMDU1"
      eventCode: "100055"
      transactionType: "BT"
      value: 12.35
      movements:
        - code: "321"
          description: "Label 321"
```

## SQL data preload

For SQL-backed entities, data preload uses the **standard Quarkus/Hibernate mechanism** — `import.sql` (or a configured `data.sql`) on the classpath is executed automatically against the H2 in-memory database when Hibernate ORM starts. This is not a custom feature of this library; it's the normal Quarkus dev/test convention. The reference example module currently only demonstrates the MongoDB path (`Entity` in the worked example is Mongo-backed), but the same `AbstractTestEngine`/YAML-case mechanism works unchanged against a SQL entity — only the data-preload file differs. Illustrative example for a hypothetical SQL entity (`Product`, mapped to table `product`):

```sql
-- src/test/resources/import.sql (illustrative — not present in the reference module)
INSERT INTO product (id, code, name, price) VALUES (1, 'SKU123', 'Widget', 9.99);
INSERT INTO product (id, code, name, price) VALUES (2, 'SKU456', 'Gadget', 19.99);
```

## Full worked recipe

This mirrors the actual example under `autorest-quarkus-test/src/test`, built around the `Entity` class ([`@ResourceAPI(basePath = "/entity", dto = EntityDTO.class, idFields = {"eventCode"})`](ResourceAPI-Annotation.md), a Mongo entity with `eventCode`, `transactionType`, `value`, and a `List<SubEntity> movements`).

**1. Declare a `@ConfigMapping` extension of `TestCasesProperties` per entity:**

```java
@ConfigMapping(prefix = "entity-test")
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
```

(the reference file also declares `update` and `delete` cases in the same style, and a `application-engine-test.yaml` base fragment that just holds `constant.rootPath: ""`.)

**3. Provide JSON fixtures** under `testdata/entity/` — e.g. `expected_get.json` (full document as returned by `GET /entity/{id}`), `new.json` (the POST body), `expected_create.json` (expected response to the create), `expected_patch.json` (expected response after the PATCH).

**4. Preload Mongo data** in `import-mongo.yaml`, and write the test class:

```java
@QuarkusTest
@TestProfile(EngineTestProfile.class)
@QuarkusTestResource(EmbeddedMongoReplicaSetTestResource.class)
public class EngineTest extends AbstractTestEngine {
    @Inject
    EntityTestProperties entityTestProperties;

    @BeforeEach
    void setup() {
        init(entityTestProperties);
    }
}
```

(The real example also injects a second `SubEntityTestProperties` and passes both to `init(...)` — `init` accepts a varargs list, so one test class can run cases from multiple entities' YAML fragments in a single `runConfiguredTests()` run.)

### How `x-custom-username` flows into the response

The `create` and `patch` cases above set `headers: x-custom-username=TEST`. This custom header is read by the generated resource's context/audit handling (see [Context and Headers](Context-and-Headers.md)) and used to populate the entity's audit fields — `insertionUser`/`lastModifiedUser` — on [`AbstractDTO`](Entities-and-DTOs.md). The fixtures illustrate this well: `expected_create.json` simply **omits** `id`/`insertionUser`/`lastModifiedUser` altogether (thanks to the lenient `jsonMatcher`, an omitted expected field is never checked, which is convenient since a freshly-generated id can't be predicted ahead of time), while `expected_patch.json` explicitly asserts the real audit values populated from the header:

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

## See also

- [Getting Started](Getting-Started.md)
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation.md)
- [Context and Headers](Context-and-Headers.md)
- [Entities and DTOs](Entities-and-DTOs.md)
