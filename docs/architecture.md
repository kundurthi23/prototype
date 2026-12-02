# Architecture

```mermaid
flowchart TD
    Script["test.py: test_add()"]
    Add["package/add.py: add(a, b)"]
    Sub["package/sub.py: sub(a, b)"]
    Console["Console output"]

    Script -->|"calls add twice"| Add
    Script -->|"calls sub once"| Sub
    Add -->|"returns a + b"| Script
    Sub -->|"returns abs(a - b)"| Script
    Script -->|"prints results"| Console
```

The script calls the two functions and prints their results.