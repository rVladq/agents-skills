---
name: dotnet-project-setup
description: Initialize a new non-ASP.NET Core C#/.NET class-library project using the user's engineering conventions, or adapt an existing project or update its guidelines only when explicitly requested. Never use for routine development, maintenance, reviews, or refactoring of existing projects.
---

# .NET Project Setup

## Applicability
- Use only for new project initialization, explicitly requested adoption of these conventions in an existing project, or explicitly requested guideline updates.
- Never automatically apply these conventions to an existing project. A routine feature, fix, refactoring, review or test request is not authorization to migrate it.
- If explicitly invoked on an existing project without a clear requested operation, ask whether to adopt the conventions or update guidelines only before modifying anything. Do not treat invocation alone as authorization for restructuring.
- Once installed, the repository's guidelines govern subsequent development; this skill is not required for routine work.

## Determine the project
- Use the current working directory as the repository root unless specified otherwise. Use the supplied project name, existing main project name, or infer a suitable name from the directory for a new project.
- Inspect the target directory and existing instructions before changes. For an existing repository, inspect its solution, projects, and working tree as relevant; preserve user changes and project-specific requirements.
- For scaffolding or adoption, inspect installed SDKs (`dotnet --list-sdks`). Respect existing SDK pins, target frameworks and requested versions; for a new project otherwise use a suitable installed stable SDK/framework. Do not install SDKs without permission. Report missing prerequisites and skipped work.

## Install guidelines
- Read and follow `assets/AGENTS.md` for the setup, consulting companion assets when relevant. Resolve asset paths relative to this skill directory. Do not modify the skill assets.
- Install `assets/AGENTS.md` as `AGENTS.md` at the repository root, and `assets/ERROR-HANDLING.md` and `assets/TEST-DATA.md` as `.agents/ERROR-HANDLING.md` and `.agents/TEST-DATA.md` respectively. Create `.agents/` if needed. Substitute the literal project name `VirtTail` with the selected project name in the destination files. Keep relative links and code examples intact; integration and domain examples are illustrative, not required features. The companion files are ordinary Markdown guidelines read on demand as directed by `AGENTS.md`, not Skills or automatically loaded instruction files.
- For new projects, preserve conflicting existing files and report conflicts. For explicitly requested adoption or guideline updates, reconcile existing guidelines with the templates, preserving project-specific requirements and avoiding duplicate or contradictory rules. Report unresolved conflicts rather than silently discarding requirements.
- During explicitly requested adoption or guideline updates, migrate legacy root-level `ERROR-HANDLING.md` and `TEST-DATA.md` to `.agents/` if they exist. Reconcile their contents with the templates and any existing destination files, preserving project-specific instructions; update affected references. Remove legacy copies only after their contents and references have been safely reconciled. Preserve and report unresolved conflicts. Leave unrelated `.agents/` files untouched.
- Do not assume newly copied `AGENTS.md` will be reloaded automatically in the current session; follow its contents explicitly.

## Bootstrap a new project
- Create a solution at the root and a .NET class library at `src/<ProjectName>/<ProjectName>.csproj`. Use the installed SDK's supported `dotnet new` templates and solution commands.
- Organize the production project into Domain (including Config), Application, Infrastructure and Host as applicable; do not invent business logic, integrations or placeholder classes merely to populate directories. Keep the main project a class library. If executable hosting is requested, keep the entry point in a separate host project and register dependencies/options/logging there. Do not add ASP.NET Core.
- Create xUnit projects `tests/<ProjectName>.UnitTests/` and `tests/<ProjectName>.IntegrationTests/`, and a shared class library `tests/<ProjectName>.TestData/` with Factories and Scenarios directories. Add all projects to the solution; reference production code from tests and shared test data where appropriate, and reference TestData from both test projects. Avoid dependencies from production to tests.
- Add or maintain a .NET-appropriate `.gitignore` and remove only untouched template-generated sample classes/tests if unnecessary. Initialize Git if this is a new repository and the user has not requested otherwise; do not commit or configure remotes.
- Use Generic Host, Host-configured Serilog, injected `ILogger<T>`, strongly typed options and User Secrets when implementing features that need them. Do not create a speculative database context, sample business features, error abstractions or scenario implementations simply because examples appear in the guidelines. Preserve a minimal scaffold.
- Do not invent configuration values or secrets. If creating README.md, limit it to a Development section documenting any actual environment settings; preserve existing README restrictions.

## Adapt an existing project (explicit request only)
- Inspect existing instructions, architecture, project layout, dependencies, configuration, logging, error handling and testing as relevant. Identify deviations from the installed conventions and determine the scope of the requested adaptation.
- Install/reconcile guidelines as above. Make only changes needed for the requested adoption: organize production/test projects and architectural layers, create missing projects and references where needed, and adapt implementation conventions where applicable.
- Preserve existing functionality, public contracts, project-specific requirements, framework versions and user changes. Do not remove features, data or unrelated files. Preserve existing application types unless explicitly requested to change them. Bootstrap application-type defaults do not apply to existing projects.
- Reuse existing components and avoid duplicate projects, dependencies and configuration entries. Update affected references, namespaces, solution entries and other necessary paths when moving files. Keep changes focused; leave compliant components unchanged.
- If a material conflict prevents a safe adaptation, report it and leave the affected area unchanged unless the user resolves it.

## Update guidelines only (explicit request only)
- Install/reconcile the three Markdown files as above, including the guideline relocation if needed. Do not otherwise change project structure, source code, solution, dependencies or configuration. Report any conflicting project-specific rules.

## Verify and report
- Verify `AGENTS.md`, `.agents/ERROR-HANDLING.md` and `.agents/TEST-DATA.md` exist, their relative links resolve, and all template examples remain intact apart from project-name substitution. Check that any legacy copies were safely reconciled and their references updated. For existing projects, ensure project-specific rules have been preserved and report any intentional differences or unresolved conflicts.
- For bootstrap or adoption, verify project names, paths, solution membership and references; build affected projects and run relevant tests (full suite when practical). Do not add meaningless tests merely to report passing tests. Report failures, missing prerequisites and cases where no tests exist.
- For guideline-only updates, verify the documentation changes without modifying or building the source projects unnecessarily.
- Summarize changes, assumptions, skipped steps and conflicts. Never claim verification that was not performed.
