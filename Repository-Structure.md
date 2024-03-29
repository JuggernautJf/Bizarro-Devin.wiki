# Branch Structure
- [`main`](https://github.com/JuggernautJf/Bizarro-Devin/tree/main) is more or less the original fork
- [`compact`](https://github.com/JuggernautJf/Bizarro-Devin/tree/compact) is a one commit branch that is meant to be in pull request
- [`verbose-commits`](https://github.com/JuggernautJf/Bizarro-Devin/tree/verbose-commits) is the branch having all the commits I actually did

```mermaid
sequenceDiagram
    participant Fork
    participant main
    participant verbose-commits
    Fork->>main: Forking original repo
    main ->> verbose-commits: cloning main to verbose-commits
    Fork-->>compact: add Pull request
    loop Implementing My Idea!
        verbose-commits->>verbose-commits: Here I commit <br/> changes one by one
    end
    Note right of verbose-commits: This is where I work
    verbose-commits-->>compact: squash and merge
    compact->>Fork: when the original repository <br/> merges with compact
```