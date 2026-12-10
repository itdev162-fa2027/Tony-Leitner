# Domain\Domain.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 0
- **Dependants**: 3
- **Number of Files**: 6
- **Number of Files with Incidents**: 1
- **Lines of Code**: 131
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depended on by (3)** — projects that reference this one:

- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\API\API.csproj](../projects/API.md)
- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Application\Application.csproj](../projects/Application.md)
- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Persistence\Persistence.csproj](../projects/Persistence.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (3)"]
        P2["<b>📦&nbsp;Application.csproj</b><br/><small>net9.0</small>"]
        P3["<b>📦&nbsp;Persistence.csproj</b><br/><small>net9.0</small>"]
        P4["<b>📦&nbsp;API.csproj</b><br/><small>net9.0</small>"]
        click P2 "../projects/Application.md"
        click P3 "../projects/Persistence.md"
        click P4 "../projects/API.md"
    end
    subgraph current["Domain.csproj"]
        MAIN["<b>📦&nbsp;Domain.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/Domain.md"
    end
    P2 --> MAIN
    P3 --> MAIN
    P4 --> MAIN

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 156 |  |
| ***Total APIs Analyzed*** | ***156*** |  |

