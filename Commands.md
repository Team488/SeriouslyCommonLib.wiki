```mermaid
flowchart TD
    s[[start]]--> i["initialize()"]
    i --> if{"boolean isFinished()"}
    if -->|false| e["execute()"]
    e --> if
    if --> |true|en["end()"]
    en-->d[[done]]
  