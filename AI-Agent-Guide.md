# Using Autorest Quarkus with an AI coding agent

AI coding assistants left to their own devices will happily hand-write a `ProductRepository`, a `ProductService` and a `ProductResource` for you — exactly the code this library generates. Worse, naming a hand-written class `ProductService` silently suppresses generation of the real one (see the override mechanism in [Core Concepts](Core-Concepts)), so the result compiles conceptually but breaks the stack.

This page provides a ready-made instruction file that makes an AI agent use the library the way it is meant to be used.

## Download

**[`autorest-quarkus-AGENTS.md`](autorest-quarkus-AGENTS)** — the full instruction file (readable directly in this wiki).

Download the raw file:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/wiki/nashcrash/autorest-quarkus/autorest-quarkus-AGENTS.md
```

## Where to put it

Drop it in the root of your Quarkus project, renamed to whatever your assistant reads as project instructions:

| Assistant | Filename |
|---|---|
| Claude Code | `CLAUDE.md` |
| Agents following the AGENTS.md convention | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Cursor | `.cursor/rules/autorest.md` |

No other setup is needed: the agent reads the file at the start of the session and follows it for the rest of the project.

## What it makes the agent do

| Area | Rule enforced |
|---|---|
| Requirements | Ask the user up front: MongoDB or SQL, historical entities, reactive, REST client, messaging, and the business key of each entity |
| CRUD | Never hand-written — always generated from `@ResourceAPI` |
| Naming | `Resource`/`Service`/`Repository`/`Mapper`/`Client` are reserved for generated classes; hand-written code uses `Controller`, `BusinessService`, `CustomMapper`, `CustomRepository` |
| Architecture | MVC layering everywhere (Controller → Service → Repository), Model and DTO always separate, MapStruct for every conversion |
| Specific endpoints | Go in a `*Controller`, delegating to a `*BusinessService` or to the generated service |
| Errors | [`CustomException`](Exception-Handling-and-Strategy) instead of raw exceptions or manual error responses |
| Headers | [`ContextBean`](Context-and-Headers) instead of `@HeaderParam` plumbing |
| Queries | [`QueryBuilder`](Querying-and-Filtering) instead of string-concatenated filters |
| Branching logic | [`@Strategy`](Exception-Handling-and-Strategy) instead of `if/else` chains |
| Reporting endpoints | [`@Aggregate`](Aggregate-Pipelines) proposed wherever grouped data is requested (MongoDB) |
| Identifiers | [`businessKeyFields` / `IdUtils`](Identifiers) instead of custom id generation — and the technical `id` (one version) kept distinct from the `businessKey` (the stable reference) |
| Business keys & historization | Cross-entity references store `businessKey`, never `id`; `id`, `businessKey`, `startValidityDate` and `endValidityDate` are never set by hand; historical records are closed by business key, never physically deleted; no hand-written uniqueness check |
| REST client | Generated only by [`@ResourceClient(configKey)`](Reactive-and-Client) — the `generate()` flags cover `resource`, `service`, `mapper` and `repository` only |
| Validation | Per-verb [validation groups](Validation) — a plain `@NotNull` blocks a POST but *not* a PATCH — plus `@CheckNotNullFields` and `@MultipleDateTimeFormat` on top of standard Bean Validation |
| Tests | YAML cases via [`autorest-quarkus-test`](Testing), covering the hand-written endpoints only — never the generated CRUD |
| Dependencies | Test-scope `smallrye-reactive-messaging-in-memory` (always: the engine injects the `InMemoryConnector`) plus `de.flapdoodle.embed.mongo` / `quarkus-jdbc-h2` as needed, since the test module declares them `provided` |

It also carries a `pom.xml` template (annotation processors in the correct order), the MongoDB runtime setup (replica set, `quarkus.mongodb.enabled=true`), a definition-of-done checklist, and an anti-pattern table the agent can self-check against.

## Customising it

The file is a starting point — edit it to match your team's conventions before committing it. Common adjustments:

- **Naming**: if you prefer `*ApiController` or `*DomainService`, change the naming table in §3; keep the rule that no hand-written class may collide with a generated name.
- **Version pinning**: replace `LIBRARY_VERSION` in the `pom.xml` template with the version your team standardises on. The file is written for **2.0.0**, a breaking release: if your project is still on 1.x (the last published is 1.5.17), delete or rewrite the business-key sections — `businessKeyFields` was called `idFields` there, the `/businessKey/{businessKey}` endpoints do not exist, and `DELETE {base}/{id}` still does. MongoDB-only projects pinned to 1.5.14–1.5.16 also need the `jakarta.persistence-api` workaround described in §8 of the file; 1.5.17 and later do not.
- **Scope**: if a project only ever uses MongoDB, delete the SQL branches so the agent has fewer decisions to make.
- **Extra rules**: append your own sections (logging, security, package layout). Rules stated as tables and checklists are followed more reliably than prose.

## See also

- [Getting Started](Getting-Started) — the same setup, explained for a human reader
- [Core Concepts](Core-Concepts) — what the processor generates, and the override mechanism
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation) — including `generate()` to disable specific layers
- [Testing](Testing) — the YAML test engine in full
