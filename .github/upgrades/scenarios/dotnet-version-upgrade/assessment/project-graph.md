# Projects Relationship Graph

[← Back to the assessment index](../assessment.md)

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>📦&nbsp;Domain.csproj</b><br/><small>net9.0</small>"]
    P2["<b>📦&nbsp;Application.csproj</b><br/><small>net9.0</small>"]
    P3["<b>📦&nbsp;Persistence.csproj</b><br/><small>net9.0</small>"]
    P4["<b>📦&nbsp;API.csproj</b><br/><small>net9.0</small>"]
    P2 --> P1
    P2 --> P3
    P3 --> P1
    P4 --> P2
    P4 --> P1
    P4 --> P3
    click P1 "projects/Domain.md"
    click P2 "projects/Application.md"
    click P3 "projects/Persistence.md"
    click P4 "projects/API.md"

```

