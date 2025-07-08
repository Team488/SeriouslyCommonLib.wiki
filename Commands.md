## Command State Machine
When a command is kicked off (for example, by a controller button, or being run in a command group, etc.), the scheduler runs through the command's methods, using the following state machine:

```mermaid
flowchart TD
    s([start])--> i["Run command.initialize()"]
    i --> if{"Check boolean command.isFinished()"}
    if -->|false| e["Run command.execute()"]
    e --> if
    if --> |true|en["Run command.end()"]
    en-->d([done])
```

## Command Groups

TODO