This is a general roadmap on the general flow of compiler support we're working on.

Keep in mind this is a general guideline. **We offer no guarantees, this is a volunteer project.** People can work on fixing what they want to.

```mermaid
%%{init: {'themeVariables': { 'fontSize': '1.5em'}}}%%
graph LR
    subgraph OpenDream Roadmap
      direction LR
      start1[ ] --->|Completed| stop1[ ]
      style start1 height:0px;
      style stop1 height:0px;
      start2[ ] --->|In Progress| stop2[Codebase]
      style start2 height:0px;
      style stop2 stroke:green,stroke-width:4px,stroke-dasharray:6 9;
    end
    A>stddef.dm] --> B
    B["OpenSS13 (Fixed)"] --> C
    C["NTStation (Fixed)"] --> D
    D[Paradise] --> E
    E[TG & Modern Downstreams] --> F
    F[Modern Baycode & Old TG Downstreams] --> G
    G[Old Baycode] --> H
    H[Goonstation & Cursed Code]
    

    linkStyle 0 stroke:green;
    linkStyle 1 stroke:green;

    style A stroke:green
    linkStyle 2 stroke:green;

    style B stroke:green
    click B "https://github.com/wixoaGit/OpenDream/milestone/1" _blank
    linkStyle 3 stroke:green;

    style C stroke:green
    click C "https://github.com/wixoaGit/OpenDream/milestone/2" _blank
    linkStyle 4 stroke:green;

    style D stroke:green
    linkStyle 5 stroke:green;

    style E stroke:green,stroke-width:4px,stroke-dasharray:6 9;
```