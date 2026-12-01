# Architecture

```mermaid
flowchart TD
    subgraph Runtime["Python runtime"]
        Test["test.py<br/>test_add()"]
        Output["Console output"]
    end

    subgraph Package["package"]
        Add["add.py<br/>add(a, b)"]
        Sub["sub.py<br/>sub(a, b)"]
    end

    Test -->|"import add"| Add
    Test -->|"import sub"| Sub
    Test -->|"add(1, 2)"| Add
    Test -->|"add(-1, 1)"| Add
    Test -->|"sub(1, 2)"| Sub
    Add -->|"return a + b"| Test
    Sub -->|"return abs(a - b)"| Test
    Test -->|"print returned values"| Output
```
