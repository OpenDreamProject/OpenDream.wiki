This is a general roadmap on the general flow of compiler support we're working on.

Keep in mind this is a general guideline. **We offer no guarantees, this is a volunteer project.** People can work on fixing what they want to.

```mermaid
%%{init: {'themeVariables': { 'fontSize': '3em'}}}%%
graph LR
    Z[OpenDream Roadmap]
    A>stddef.dm] --> B
    B["OpenSS13 (Fixed)"] --> C
    C["NTStation (Fixed)"] --> D
    D[Paradise] --> E
    E[TG & Modern Downstreams] --> F
    F[Modern Baycode & Old TG Downstreams] --> G
    G[Old Baycode] --> H
    H[Goonstation & Cursed Code]
    
    style A stroke:green
    linkStyle 0 stroke:green;

    style B stroke:green
    click B "https://github.com/wixoaGit/OpenDream/milestone/1" _blank
    linkStyle 1 stroke:green;

    style C stroke:green
    click C "https://github.com/wixoaGit/OpenDream/milestone/2" _blank
    linkStyle 2 stroke:green;

    style D stroke:green
    linkStyle 3 stroke:green;

    style E stroke:green,stroke-width:4px,stroke-dasharray:6 9;
```