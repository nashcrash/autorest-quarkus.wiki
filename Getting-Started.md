# Getting Started

This page covers the Maven setup needed to use Autorest Quarkus in a project, and walks through a minimal end-to-end example: one entity, one DTO, one annotation.

## Maven coordinates

Autorest Quarkus is split into two artifacts:

- `autorest-quarkus-api` — the runtime library: base entity/DTO classes, the `@ResourceAPI` annotation and friends, `ContextBean`, `IdUtils`, exception handling, etc. Your code compiles against this as a normal dependency.
- `autorest-quarkus-processor` — the annotation processor that reads `@ResourceAPI` at compile time and generates the Repository/Mapper/Service/Resource classes. It is **not** a runtime dependency; it must be registered as an `annotationProcessorPath` on `maven-compiler-plugin`, alongside Lombok's and MapStruct's processors.

The reference test module, `autorest-quarkus-test`, shows the exact wiring (`C:\prj\lutech\autorest\autorest-quarkus-test\pom.xml`):

```xml
<properties>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
    <lombok.version>1.18.38</lombok.version>
    <projectlombok.version>1.18.38</projectlombok.version>
</properties>

<dependencies>
    <dependency>
        <groupId>io.github.nashcrash.autorest</groupId>
        <artifactId>autorest-quarkus-api</artifactId>
        <version>${project.version}</version>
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
                        <groupId>io.github.nashcrash.autorest</groupId>
                        <artifactId>autorest-quarkus-processor</artifactId>
                        <version>${project.version}</version>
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

In `autorest-quarkus-test` (part of the `autorest-quarkus-parent` multi-module build), `${project.version}` resolves both the `autorest-quarkus-api` dependency and the `autorest-quarkus-processor` annotation-processor-path entry to the same reactor version. In a **consumer project** (one that just pulls the released artifacts from a repository), there is no `${project.version}` to inherit — pin both `autorest-quarkus-api` and `autorest-quarkus-processor` to the **same released version number** explicitly, e.g. `1.5.11`. A version mismatch between the API and the processor is not supported.

The order of annotation processors matters: Lombok must run before the Autorest processor (so `@SuperBuilder`-generated code and getters/setters already exist), and MapStruct's processor must run so the generated abstract `Mapper` classes get their `Impl` bodies. The order shown above (Lombok, autorest-quarkus-processor, mapstruct-processor) is the one used by the test module.

## Prerequisite: `@SuperBuilder`, not `@Builder`

If your entity or DTO extends a non-`Object` superclass (which is always the case here, since they extend one of the abstract base classes described in [Entities and DTOs](Entities-and-DTOs.md)), it must be annotated with `lombok.experimental.SuperBuilder`, not plain `lombok.Builder`.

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

`@ResourceAPI(basePath, dto)` (`io.github.nashcrash.autorest.api.ResourceAPI`) is the only annotation that triggers code generation. `basePath()` is the JAX-RS base path for the generated REST controller; `dto()` points to the DTO class used for request/response bodies. See [`@ResourceAPI` Annotation](ResourceAPI-Annotation.md) for the full annotation reference, including the optional `idFields()` attribute.

## What gets generated

At compile time, `AutoRestProcessor` picks up the `@ResourceAPI`-annotated `Product` class and generates, in the same package:

- `ProductRepository` — a Panache repository (`PanacheMongoRepository`/`PanacheRepositoryBase`, depending on the database type).
- `ProductMapper` — an abstract MapStruct mapper (`ProductMapper` extends `AbstractEntityMapper<Product, ProductDTO>`); MapStruct's own processor fills in `ProductMapperImpl`.
- `ProductService` — the service layer wrapping the repository and mapper with CRUD logic.
- `ProductResource` — the JAX-RS controller exposing the CRUD endpoints under `/products`.

Nothing is written back into your source tree — these classes land in `target/generated-sources/annotations` and are compiled as part of the build. For the full generation mechanism (validation steps, the override/skip behavior, and the companion annotations `@Reactive`, `@ResourceClient`, `@Aggregate`, `@Consumer`), see [Core Concepts](Core-Concepts.md).

## Running it

With Quarkus dev mode:

```bash
mvn quarkus:dev
```

Once the application starts, `ProductResource` is live under the `basePath` you declared (`/products` in this example), exposing the standard CRUD endpoints (create, get by id, list/query, update, delete). See [`@ResourceAPI` Annotation](ResourceAPI-Annotation.md) for the exact endpoint list and request/response shapes, and [Querying and Filtering](Querying-and-Filtering.md) for the list/search endpoint's query parameters.

## See also

- [Core Concepts](Core-Concepts.md)
- [Entities and DTOs](Entities-and-DTOs.md)
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation.md)
- [Identifiers](Identifiers.md)
