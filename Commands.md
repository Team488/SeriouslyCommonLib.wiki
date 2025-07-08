## Command State Machine
When a command is kicked off (for example, by a controller button, or being run in a command group, etc.) it runs through its code in the following state machine:

```mermaid
flowchart TD
    s[[start]]--> i["initialize()"]
    i --> if{"boolean isFinished()"}
    if -->|false| e["execute()"]
    e --> if
    if --> |true|en["end(boolean isInterrupted)"]
    en-->d[[done]]
```

## Command Groups

TODO