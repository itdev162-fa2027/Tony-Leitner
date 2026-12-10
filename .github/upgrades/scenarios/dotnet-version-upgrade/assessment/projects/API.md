# API\API.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** AspNetCore
- **Dependencies**: 3
- **Dependants**: 0
- **Number of Files**: 7
- **Number of Files with Incidents**: 1
- **Lines of Code**: 524
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (3)** — projects this one references:

- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Application\Application.csproj](../projects/Application.md)
- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Domain\Domain.csproj](../projects/Domain.md)
- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Persistence\Persistence.csproj](../projects/Persistence.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["API.csproj"]
        MAIN["<b>📦&nbsp;API.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/API.md"
    end
    subgraph downstream["Dependencies (3)"]
        P2["<b>📦&nbsp;Application.csproj</b><br/><small>net9.0</small>"]
        P1["<b>📦&nbsp;Domain.csproj</b><br/><small>net9.0</small>"]
        P3["<b>📦&nbsp;Persistence.csproj</b><br/><small>net9.0</small>"]
        click P2 "../projects/Application.md"
        click P1 "../projects/Domain.md"
        click P3 "../projects/Persistence.md"
    end
    MAIN --> P2
    MAIN --> P1
    MAIN --> P3

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 933 |  |
| ***Total APIs Analyzed*** | ***933*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| Microsoft.AspNetCore.OpenApi | 9.0.20 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.EntityFrameworkCore | 9.0.10 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.EntityFrameworkCore.Sqlite | 9.0.10 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

