# Application\Application.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net9.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 2
- **Dependants**: 1
- **Number of Files**: 1
- **Number of Files with Incidents**: 1
- **Lines of Code**: 6
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (2)** — projects this one references:

- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Domain\Domain.csproj](../projects/Domain.md)
- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\Persistence\Persistence.csproj](../projects/Persistence.md)

**Depended on by (1)** — projects that reference this one:

- [C:\Users\tmlj2\OneDrive\Documents\code\matc\itdev162\Tony-Leitner\API\API.csproj](../projects/API.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (1)"]
        P4["<b>📦&nbsp;API.csproj</b><br/><small>net9.0</small>"]
        click P4 "../projects/API.md"
    end
    subgraph current["Application.csproj"]
        MAIN["<b>📦&nbsp;Application.csproj</b><br/><small>net9.0</small>"]
        click MAIN "../projects/Application.md"
    end
    subgraph downstream["Dependencies (2)"]
        P1["<b>📦&nbsp;Domain.csproj</b><br/><small>net9.0</small>"]
        P3["<b>📦&nbsp;Persistence.csproj</b><br/><small>net9.0</small>"]
        click P1 "../projects/Domain.md"
        click P3 "../projects/Persistence.md"
    end
    P4 --> MAIN
    MAIN --> P1
    MAIN --> P3

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 0 |  |
| ***Total APIs Analyzed*** | ***0*** |  |

