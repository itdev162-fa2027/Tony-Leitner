# .NET 10 Upgrade Plan

## Upgrade Options

| Option | Selected | Why |
|--------|----------|-----|
| Upgrade Strategy | All-at-Once | The assessment found four modern SDK-style projects, a clear dependency graph, no incompatible packages, and no .NET 10 API breaks. |

### Selected Strategy
**All-At-Once** — All projects upgraded simultaneously in a single operation.
**Rationale**: 4 projects, all on .NET 9, with a clear dependency structure and no incompatible packages or API breaks.

## Project Group

Upgrade all solution projects together:

- `Domain\Domain.csproj`
- `Persistence\Persistence.csproj`
- `Application\Application.csproj`
- `API\API.csproj`

### 01-sdk-prerequisites: Verify the .NET 10 SDK and solution toolchain

Verify that the SDK selected by the existing `global.json` is installed and compatible with the .NET 10 target. The working tree already contains an SDK pin to `10.0.400`; preserve that change and the other pre-existing edits. The solution contains four SDK-style projects and no test project was identified.

**Done when**: Running `dotnet --version` from the repository resolves to the configured .NET 10 SDK, and the SDK can target `net10.0`.

### 02-upgrade-solution: Retarget all projects and update framework packages

Retarget all four projects from `net9.0` to `net10.0` in one coordinated change. Update the assessment-recommended `Microsoft.AspNetCore.OpenApi`, `Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.Design`, and `Microsoft.EntityFrameworkCore.Sqlite` references to `10.0.16` in the affected projects. Preserve the existing `SQLitePCLRaw.lib.e_sqlite3` references and all unrelated pre-existing working-tree changes; do not introduce unnecessary package or source changes. The assessment found no incompatible packages or binary, source, or behavioral API breaks.

**Done when**: Every solution project targets `net10.0`, the affected framework packages are aligned to `10.0.16`, restore succeeds, `dotnet build Blogbox.sln` completes without errors, and `dotnet test Blogbox.sln` completes successfully.
