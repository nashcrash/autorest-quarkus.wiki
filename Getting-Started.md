# Getting Started

This page covers the Maven setup needed to use Autorest Quarkus in a project, and walks through a minimal end-to-end example: one entity, one DTO, one annotation.

## Maven coordinates

Autorest Quarkus is split into two artifacts:

- `autorest-quarkus-api` — the runtime library: base entity/DTO classes, the `@ResourceAPI` annotation and friends, `ContextBean`, `IdUtils`, exception handling, etc. Your code compiles against this as a normal dependency.
- `autorest-quarkus-processor` — the annotation processor that reads `@ResourceAPI` at compile time and generates the Repository/Mapper/Service/Resource classes. It is **not** a runtime dependency; it must be registered as an `annotationProcessorPath` on `maven-compiler-plugin`, alongside Lombok's and MapStruct's processors.

The wiring below is based on the reference test module, `autorest-quarkus-test`, plus `lombok-mapstruct-binding` on the processor path (`C:\prj\lutech\autorest\autorest-quarkus-test\pom.xml`):

```xml
<properties>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
    <lombok.version>1.18.38</lombok.version>
    <lombok-mapstruct.version>0.2.0</lombok-mapstruct.version>
    <projectlombok.version>1.18.38</projectlombok.version>
    <autorest-quarkus-api.version>(last autorest-quarkus version)</autorest-quarkus-api.version>
</properties>

<dependencies>
    <dependency>
        <groupId>io.github.nashcrash.autorest</groupId>
        <artifactId>autorest-quarkus-api</artifactId>
        <version>${autorest-quarkus-api.version}</version>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>${projectlombok.version}</version>
        <scope>compile</scope>
    </dependency>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>${mapstruct.version}</version>
    </dependency>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>${mapstruct.version}</version>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.11.0</version>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>${lombok.version}</version>
                    </path>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok-mapstruct-binding</artifactId>
                        <version>${lombok-mapstruct.version}</version>
                    </path>
                    <path>
                        <groupId>io.github.nashcrash.autorest</groupId>
                        <artifactId>autorest-quarkus-processor</artifactId>
                        <version>${autorest-quarkus-api.version}</version>
                    </path>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${mapstruct.version}</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

The order of annotation processors matters: Lombok must run before the Autorest processor (so `@SuperBuilder`-generated code and getters/setters already exist), `lombok-mapstruct-binding` makes MapStruct wait for Lombok's generated accessors and builders (recommended by MapStruct with Lombok 1.18.16 and later), and MapStruct's processor must run so the generated abstract `Mapper` classes get their `Impl` bodies. The order shown above is Lombok, lombok-mapstruct-binding, autorest-quarkus-processor, mapstruct-processor.

**Note — MongoDB-only projects on 1.5.14–1.5.16.** Since 1.5.14 the shared root class `AbstractEntity` is annotated `@jakarta.persistence.MappedSuperclass`, but those versions get `jakarta.persistence-api` only through the Hibernate dependencies, which `autorest-quarkus-api` declares as `provided` and therefore does not pass on, so a project without Hibernate ORM/Reactive fails in `javac` with `cannot access jakarta.persistence.MappedSuperclass`. From 1.5.17 `autorest-quarkus-api` brings `jakarta.persistence-api` itself, so nothing needs to be added. On 1.5.14–1.5.16, add it as a workaround (the version is managed by the Quarkus BOM):

```xml
<dependency>
    <groupId>jakarta.persistence</groupId>
    <artifactId>jakarta.persistence-api</artifactId>
    <scope>provided</scope>
</dependency>
```

## Prerequisite: `@SuperBuilder`, not `@Builder`

If your entity or DTO extends a non-`Object` superclass (which is always the case here, since they extend one of the abstract base classes described in [Entities and DTOs](Entities-and-DTOs)), it must be annotated with `lombok.experimental.SuperBuilder`, not plain `lombok.Builder`.

This is enforced at compile time by `AutoRestProcessor.checkLombokBuilder(TypeElement element)` (`C:\prj\lutech\autorest\autorest-quarkus-processor\src\main\java\io\github\nashcrash\autorest\processor\AutoRestProcessor.java`). For both the entity and the DTO, it inspects the annotation mirrors on the class: if the class has a non-`Object` superclass and is annotated with `lombok.Builder` but not `lombok.experimental.SuperBuilder`, the processor emits a compile error:

```
Error in [<ClassName>]: Class extends '<superclass>' but uses @Builder. For MapStruct to work correctly with inheritance, you must use @SuperBuilder, as in the father class.
```

The reason is structural: MapStruct's generated mapper implementation calls `.toBuilder()`/builder chains across the inheritance hierarchy, which plain `@Builder` cannot produce (it only builds the fields declared in the exact class it's placed on). `@SuperBuilder` is required on every class in the chain, including the abstract base classes (which already carry it) and your own entity/DTO.

## Minimal example: a `Product` entity

Below is a complete, minimal MongoDB-backed entity/DTO pair. It follows the same shape as the reference example in `autorest-quarkus-test` (`io.github.nashcrash.autorest.entity.Entity` / `EntityDTO`).

**`Product.java`** — the entity, extending `AbstractEntityMongo` (`C:\prj\lutech\autorest\autorest-quarkus-api\src\main\java\io\github\nashcrash\autorest\common\entity\AbstractEntityMongo.java`):

```java
package com.example.catalog;

import io.github.nashcrash.autorest.api.ResourceAPI;
import io.github.nashcrash.autorest.common.entity.AbstractEntityMongo;
import io.quarkus.mongodb.panache.common.MongoEntity;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.NoArgsConstructor;
import lombok.experimental.FieldNameConstants;
import lombok.experimental.SuperBuilder;

@ResourceAPI(
        basePath = "/products",
        dto = ProductDTO.class
)
@Reactive
@MongoEntity(collection = "product")
@Data
@EqualsAndHashCode(callSuper = true)
@NoArgsConstructor
@AllArgsConstructor
@FieldNameConstants
@SuperBuilder(toBuilder = true)
public class Product extends AbstractEntityMongo {
    private String sku;
    private String name;
    private Double price;
}
```

**`ProductDTO.java`** — the DTO, extending `AbstractDTO` (`C:\prj\lutech\autorest\autorest-quarkus-api\src\main\java\io\github\nashcrash\autorest\common\entity\AbstractDTO.java`):

```java
package com.example.catalog;

import io.github.nashcrash.autorest.common.entity.AbstractDTO;
import io.quarkus.runtime.annotations.RegisterForReflection;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.NoArgsConstructor;
import lombok.experimental.FieldNameConstants;
import lombok.experimental.SuperBuilder;

@Data
@EqualsAndHashCode(callSuper = true)
@NoArgsConstructor
@AllArgsConstructor
@FieldNameConstants
@SuperBuilder(toBuilder = true)
@RegisterForReflection
public class ProductDTO extends AbstractDTO {
    private String sku;
    private String name;
    private Double price;
}
```

`@ResourceAPI(basePath, dto)` (`io.github.nashcrash.autorest.api.ResourceAPI`) is the only annotation that triggers code generation. `basePath()` is the JAX-RS base path for the generated REST controller; `dto()` points to the DTO class used for request/response bodies. See [`@ResourceAPI` Annotation](ResourceAPI-Annotation) for the full annotation reference, including the optional `businessKeyFields()` attribute, which declares the business fields the entity's stable `businessKey` is derived from (see [Identifiers](Identifiers)). When it is left out — as in the example above — the business key is still assigned, once, at creation, as a random ULID.

## What gets generated

At compile time, `AutoRestProcessor` picks up the `@ResourceAPI`-annotated `Product` class and generates, in the same package:

- `ProductRepository` — a Panache repository (`PanacheMongoRepository`/`PanacheRepositoryBase`, depending on the database type).
- `ProductMapper` — an abstract MapStruct mapper (`ProductMapper` extends `AbstractEntityMapper<Product, ProductDTO>`); MapStruct's own processor fills in `ProductMapperImpl`.
- `ProductService` — the service layer wrapping the repository and mapper with CRUD logic.
- `ProductResource` — the JAX-RS controller exposing the CRUD endpoints under `/products`.

Nothing is written back into your source tree — these classes land in `target/generated-sources/annotations` and are compiled as part of the build. For the full generation mechanism (validation steps, the override/skip behavior, and the companion annotations `@Reactive`, `@ResourceClient`, `@Aggregate`, `@Consumer`), see [Core Concepts](Core-Concepts).

## Running it

With Quarkus dev mode:

```bash
mvn quarkus:dev
```

Once the application starts, `ProductResource` is live under the `basePath` you declared (`/products` in this example), exposing the standard CRUD endpoints: create (`POST /products`), get one version by technical id (`GET /products/{id}`), get the current version by business key (`GET /products/businessKey/{businessKey}`), list/query (`GET /products`, `POST /products/find`, `POST /products/findAndCount`), upsert (`PUT /products`), partial update (`PATCH /products`) and delete by business key (`DELETE /products/businessKey/{businessKey}`).

Two things changed in 2.0.0 and are worth knowing before you call the API: there is **no `DELETE /products/{id}`** any more — deletion goes through the business key, so that a historical entity is logically closed instead of being destroyed (`deleteById` is still available on the generated service if you need to expose it from your own controller) — and `PUT` resolves the record to update by `businessKey`, not by `id`.

See [`@ResourceAPI` Annotation](ResourceAPI-Annotation) for the exact endpoint list and request/response shapes, [Identifiers](Identifiers) for the `id` vs `businessKey` distinction, and [Querying and Filtering](Querying-and-Filtering) for the list/search endpoint's query parameters.

### MongoDB: run it as a replica set

Since 1.5.14 the generated blocking Mongo service performs its writes (`create`, `upsert`, `patch`, `deleteById`, `deleteByBusinessKey`) inside a transaction (`@Transactional`) — and the reactive one wraps `create`, `upsert`, `patch` and `deleteByBusinessKey` in `Panache.withTransaction` — while MongoDB supports transactions only on a replica set. This applies to dev and production, not only to tests: against a standalone `mongod` every write fails, and the driver reports a misleading error (`This MongoDB deployment does not support retryable writes. Please add retryWrites=false to your connection string.`) — adding `retryWrites=false` does not fix it; `PATCH` reports `Transaction numbers are only allowed on a replica set member or mongos` instead. A single-node replica set is enough:

```bash
mongod --replSet rs0 --dbpath <data-dir>
mongosh --eval "rs.initiate()"
```

```properties
quarkus.mongodb.database=<db-name>
quarkus.mongodb.connection-string=mongodb://localhost:27017/?replicaSet=rs0
# alternatively: mongodb://localhost:27017/?directConnection=true
```

`directConnection=true` talks to that single node without replica-set member discovery, which helps when the host name recorded by `rs.initiate()` is not resolvable from the application (e.g. `mongod` running in a container). `quarkus.mongodb.database` is required: Panache ignores the database segment of the connection string. Quarkus Dev Services for MongoDB (Docker, no connection string configured) also start a single-node replica set. In tests, `EmbeddedMongoReplicaSetTestResource` already starts a single-node replica set (see [Testing](Testing#mongo-data-preload)).

Mongo-backed applications should also set `quarkus.mongodb.enabled=true`, otherwise the built-in duplicate-key → `409 Conflict` mapping is not active — see [Exception Handling and Strategy](Exception-Handling-and-Strategy#enabling-mongowriteexceptionstrategy).

## The generated OpenAPI document

Quarkus automatically exposes the OpenAPI document for every JAX-RS resource — generated or hand-written — at `/q/openapi`, with an interactive Swagger UI at `/q/swagger-ui`. No OpenAPI annotation is written anywhere in `Product.java` or `ProductDTO.java`; everything below comes from the generated `ProductResource`.

The document below was exported from this exact example and is checked into this wiki as [`products.swagger.yaml`](products.swagger.yaml). It is a **generated artifact**, not a specification: treat it as a snapshot and regenerate it from a running application (`curl http://localhost:8080/q/openapi -o products.swagger.yaml`) whenever the entity, the DTO or the library version changes — the authoritative endpoint list is always the one in [`@ResourceAPI` Annotation](ResourceAPI-Annotation).

<details>
<summary><code>products.swagger.yaml</code> (click to expand)</summary>

```yaml
openapi: 3.1.0
components:
  schemas:
    FindDTO:
      type: object
      properties:
        query:
          type: string
        orderBy:
          type: array
          items:
            type: string
        orderDirection:
          type: array
          items:
            type: string
        page:
          type: integer
          format: int32
        limit:
          type: integer
          format: int32
    Instant:
      type: string
      format: date-time
      examples:
      - 2022-03-10T16:15:50Z
    ProductDTO:
      type: object
      properties:
        id:
          type: string
        businessKey:
          type: string
        insertionUser:
          type: string
        lastModifiedUser:
          type: string
        insertionDate:
          $ref: "#/components/schemas/Instant"
        lastModifiedDate:
          $ref: "#/components/schemas/Instant"
        sku:
          type: string
        name:
          type: string
        price:
          type: number
          format: double
    ResultDTOProductDTO:
      type: object
      properties:
        elements:
          type: array
          items:
            $ref: "#/components/schemas/ProductDTO"
        totalCount:
          type: integer
          format: int64
        page:
          type: integer
          format: int32
        limit:
          type: integer
          format: int32
paths:
  /products:
    put:
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ProductDTO"
        required: true
      responses:
        "200":
          description: Resource updated successfully
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductDTO"
      summary: Upsert a resource
    get:
      parameters:
      - name: limit
        in: query
        schema:
          type: integer
          format: int32
      - name: orderBy
        in: query
        schema:
          type: array
          items:
            type: string
      - name: orderDirection
        in: query
        schema:
          type: array
          items:
            type: string
      - name: page
        in: query
        schema:
          type: integer
          format: int32
      - name: query
        in: query
        schema:
          type: string
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/ProductDTO"
      summary: Search resources with filtering and pagination
    patch:
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ProductDTO"
        required: true
      responses:
        "200":
          description: Resource updated successfully
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductDTO"
      summary: "Update only an existing resource, ignoring null fields"
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ProductDTO"
        required: true
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductDTO"
        "201":
          description: Resource created successfully
      summary: Create a new resource
  /products/businessKey/{businessKey}:
    get:
      parameters:
      - name: businessKey
        in: path
        required: true
        schema:
          type: string
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductDTO"
      summary: "Get a resource by business key: the current version of a historical entity"
    patch:
      parameters:
      - name: businessKey
        in: path
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ProductDTO"
        required: true
      responses:
        "200":
          description: Resource updated successfully
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductDTO"
      summary: "Update only an existing resource, ignoring null fields"
    delete:
      parameters:
      - name: businessKey
        in: path
        required: true
        schema:
          type: string
      responses:
        "204":
          description: No Content
      summary: "Delete a resource by business key: a historical entity is closed, not removed"
  /products/find:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/FindDTO"
        required: true
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/ProductDTO"
      summary: Search resources with filtering and pagination
  /products/findAndCount:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/FindDTO"
        required: true
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ResultDTOProductDTO"
      summary: Search resources with filtering and pagination with totalCount
  /products/{id}:
    get:
      parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductDTO"
      summary: Get a resource by ID
    delete:
      parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
      responses:
        "204":
          description: No Content
      summary: "Delete a resource by id: a historical entity is closed, not removed"
info:
  title: autorest-sample API
  version: 1.0.0-SNAPSHOT
```

</details>

Two things worth noticing when comparing this to the Java source above:

- `ProductDTO`'s schema lists the six fields inherited from `AbstractDTO` (`id`, `businessKey`, `insertionUser`, `lastModifiedUser`, `insertionDate`, `lastModifiedDate`) alongside the three fields actually declared on `ProductDTO` (`sku`, `name`, `price`) — the base fields appear automatically, with nothing extra written in `ProductDTO.java`. `businessKey` is there even though `Product` declares no `businessKeyFields`. See [Entities and DTOs](Entities-and-DTOs).
- The eleven operations over five paths match exactly the endpoint table in [`@ResourceAPI` Annotation](ResourceAPI-Annotation), and the `FindDTO`/`ResultDTOProductDTO` schemas match the objects documented in [Querying and Filtering](Querying-and-Filtering). Note that `PATCH` and `DELETE` each appear twice — once under `/products/{id}` (or in the body, for `PATCH`) and once under `/products/businessKey/{businessKey}` — because addressing a single version and addressing the entity are different operations; see [`@ResourceAPI` Annotation](ResourceAPI-Annotation) for how to choose.
- One inaccuracy to be aware of, inherited from the source: the `summary` of `DELETE /products/{id}` reads *"a historical entity is closed, not removed"*, but that endpoint performs a **physical** delete of one version. The business-key delete is the one that closes.

## See also

- [Core Concepts](Core-Concepts)
- [Entities and DTOs](Entities-and-DTOs)
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation)
- [Identifiers](Identifiers)
