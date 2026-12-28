# Project Guidelines

## Technology Stack
- C#/.NET; use the .NET Generic Host (`Microsoft.Extensions.Hosting`) for DI, configuration, logging and lifecycle.
- Prefer built-in .NET capabilities over third-party libraries. Maintain `.gitignore` for build outputs and local tooling files.
- Prefer Serilog, configured only in Host. Application components exclusively use injected `ILogger<T>` (`Microsoft.Extensions.Logging`), never provider-specific APIs (`Serilog.ILogger`, `Serilog.Log`, etc.).
- Consume configuration exclusively through strongly typed `IOptions<T>`. Bind, register and validate options in Host; keep configuration classes independent of DI and configuration providers. No direct `IConfiguration` access outside binding/registration or `Environment.GetEnvironmentVariable()` calls.
- Never use .env.example to document ENVs. Instead, do as specified below:
- You may edit only README.md's Development section, solely to maintain environment variable documentation.  Keep it synchronized with added, removed or renamed secrets/settings: name, purpose, required/optional and safe example value.

## Project Structure
- Keep the main project (`src/VirtTail/`) a .NET class library. `src/VirtTail.Http/` is the established ASP.NET Core host and serves the API and frontend. Keep ASP.NET Core dependencies and HTTP server concerns out of the main library. Introduce new web servers, controllers or HTTP endpoints only when explicitly requested.
- Preserve the installed HTTP host's `~/.config/virttail/virttail.ini` configuration source outside Development. Use User Secrets for local development.
- Root: solution, repository configuration and documentation. `src/`: production projects; `tests/`: test projects and shared test data. Follow existing organization.
- Name projects `VirtTail.csproj` and `VirtTail.<Purpose>.csproj` (e.g. `VirtTail.UnitTests.csproj`); directories match filenames without `.csproj`.
- Group related files within their layer (e.g. `Infrastructure/Proxmox/`). Use role subdirectories (`Services/`, `Models/`) when several related files warrant them; otherwise keep files at the feature root.
- Application-wide configuration belongs in `Domain/Config/` (e.g. `VirtualizationConfig` selects the VM backend); integration-specific configuration stays with its client in `Infrastructure/<Integration>/`.
- Prefer one Application service per family of use cases: coordinate infrastructure clients, apply existing business logic and shape use-case results. External API calls belong in infrastructure clients; keep input-based business rules independently testable and invoke them from application services.

## Architecture
Pragmatic Clean Architecture, not rigid ceremony:
- Domain: business logic, models, rules and invariants.
- Application: use cases, orchestration and workflows.
- Infrastructure: persistence, integrations, file system and technical implementations.
- Host: entry point, DI, configuration and lifecycle.
- Keep every business entity in `Domain/` from the start. Give objects with their own business identity or lifecycle a domain type, and keep their invariants in the domain.
- Introduce abstractions, indirection or patterns only for concrete benefits, never hypothetical requirements (including error abstractions).

## Database and Caching

- **Schema decisions require explicit user approval.** Ask the user before choosing a new schema or changing an existing one, and wait for their answer before proceeding. This includes tables and collections, columns and fields, keys, relationships, indexes, constraints, persisted JSON shapes, and migrations. Automatic approvals and preapproved tool permissions do not count as user approval for a schema decision.
- Use Entity Framework Core's `DbContext` for database access. Encapsulate database operations in repositories behind interfaces tailored to the application's needs. Application code should depend on those interfaces.
- Use the `Repository` suffix for classes that implement repository interfaces. Name the primary implementation after its interface, for example `BackupRepository : IBackupRepository`. When database infrastructure such as SQLite connection ownership and locking needs its own component, use it as a repository dependency.
- Expose named, strongly typed repository methods for the reads and writes each workflow needs, such as `SaveSchedule`. Keep callback-based operations such as `Update<T>(Func<BackupState, T>)` out of the repository interface.
- When saving or updating a database record, accept the entire concrete persistence model as input, such as `UpdateBackupState(BackupStateRow row)`. Keep any required read–modify–write operation atomic inside the repository.
- Keep classes that represent database records in `Domain/Models/`.
- Use the `Row` suffix for relational database model classes and the `Entry` suffix for document database model classes.
- If caching is added, implement it as a decorator that implements the same repository interface and wraps the existing repository.

## Development Guidelines
- Inspect existing implementations, follow conventions and extend rather than duplicate components.
- Name variables by contextual meaning; use longer names to disambiguate (e.g. `vmGroupSelector` for the policy selector, `groupMembers` for its members).
- Use explicit, strongly typed return types. Avoid anonymous objects, `object`, `dynamic`, and untyped dictionaries for structured return values.
- Return domain types from domain and application methods when the result represents a business entity or value object. Use scalar return types for simple answers and named result types for methods that return multiple values. Define DTOs where a boundary needs its own contract.
- Represent entities as named, strongly typed C# classes with explicitly typed properties.
- Enforce every domain invariant applicable at creation in the constructor, directly or through a shared validator. A validation method may be public so workflows can check expected invalid input before constructing the object. Validation methods report validation results only. They do not construct the object.
- When an application workflow creates a domain entity, accept a named, use-case-specific command that carries the required inputs, such as `CreatePerson(CreatePersonCommand command)`. The workflow owns creation and calls the domain constructor directly or through a factory.
- Keep each class definition in one file. Do not use `partial` to split a class definition across files.
- Keep short, self-explanatory declarative expressions/LINQ inline; extract helpers to name meaningful rules or enforce shared conventions.
- Keep workflow steps explicit and sequential in coordinating methods; avoid wrapping simple sequences in delegate-based helpers (`Func<...>`).
- Public methods before private helpers; place helpers below their callers, including shared helpers.
- Keep changes task-focused; avoid unrelated refactoring, formatting or renaming. Preserve behavior unless explicitly requested or needed to fix a defect.
- Assume requested changes target an unreleased version. Ask the user before adding migrations, compatibility fallbacks, or other upgrade logic, including for breaking changes.

## Frontend
- Never modify the frontend unless the user explicitly requests frontend changes.
- Preserve existing design styling.

## Error Handling
Read and follow [.agents/ERROR-HANDLING.md](.agents/ERROR-HANDLING.md) before implementing, modifying or reviewing failure handling, including Results, exceptions, error propagation, exposure and exception logging.

## Testing
- Keep all test-specific methods (helpers, assertions, fixtures, data setup) in `tests/`.
- Use separate xUnit projects: `VirtTail.UnitTests` (isolated logic/component behavior) and `VirtTail.IntegrationTests` (component, infrastructure and external dependency interactions). Both reference `VirtTail.TestData`.
- Test observable behavior, not implementation details; avoid excessive mocking.
- Use Arrange-Act-Assert (comments optional when clear); one behavior/outcome per test, descriptive names specifying behavior and expected outcome.
- Tests must be independent and repeatable, without reliance on execution order or leftover data.
- Construct test entities through existing `VirtTail.TestData` factories/scenarios; extend them for new entities/configurations.

## Test Data
Read and follow [.agents/TEST-DATA.md](.agents/TEST-DATA.md) when creating or modifying test entities, factories or scenarios.

## Verification
- Build affected projects; run relevant unit/integration tests and the full suite when practical.
- Add/update tests for observable behavior changes; never weaken tests to accommodate incorrect implementations or suppress errors/warnings merely to pass builds.
- Report verification failures and tests not run.
