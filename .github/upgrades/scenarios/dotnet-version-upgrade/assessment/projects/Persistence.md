# Persistence\Persistence.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 1
- **Dependants**: 2
- **Number of Files**: 11
- **Number of Files with Incidents**: 1
- **Lines of Code**: 805
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Domain\Domain.csproj](../projects/Domain.md)

**Depended on by (2)** — projects that reference this one:

- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\API\API.csproj](../projects/API.md)
- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Application\Application.csproj](../projects/Application.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (2)"]
        P2["<b>📦&nbsp;Application.csproj</b><br/><small>net9.0</small>"]
        P4["<b>📦&nbsp;API.csproj</b><br/><small>net9.0</small>"]
        click P2 "../projects/Application.md"
        click P4 "../projects/API.md"
    end
    subgraph current["Persistence.csproj"]
        MAIN["<b>📦&nbsp;Persistence.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/Persistence.md"
    end
    subgraph downstream["Dependencies (1)"]
        P1["<b>📦&nbsp;Domain.csproj</b><br/><small>net9.0</small>"]
        click P1 "../projects/Domain.md"
    end
    P2 --> MAIN
    P4 --> MAIN
    MAIN --> P1

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 1147 |  |
| ***Total APIs Analyzed*** | ***1147*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| Microsoft.EntityFrameworkCore | 9.0.10 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.EntityFrameworkCore.Design | 9.0.10 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.EntityFrameworkCore.Sqlite | 9.0.10 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

