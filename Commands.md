```mermaid
flowchart TD
    start --> i["initialize()"]
    i --> if{"boolean isFinished()"}
    if -->|false| e["execute()"]
    e --> if
    if --> |true|en["end()"]
  