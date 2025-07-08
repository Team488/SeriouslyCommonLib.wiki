
# 🧱 Basic Types of CommandGroups 

This will walk you through the different CommandGroup classes.

---

## 1. `SequentialCommandGroup`

Runs commands one after another. Each command must finish before the next starts.

```java
new SequentialCommandGroup(
    new DriveForwardCommand(2.0),
    new TurnToAngleCommand(90),
    new ShootCommand()
);
```

---

## 2. `ParallelCommandGroup`

Runs all commands at the same time. The group finishes when **all commands** have finished.

```java
new ParallelCommandGroup(
    new DriveForwardCommand(3.0),
    new SpinShooterCommand()
);
```

---

## 3. `ParallelRaceGroup`

Runs all commands at the same time. The group finishes when **any one command** finishes. Remaining commands are interrupted.

```java
new ParallelRaceGroup(
    new WaitCommand(5),
    new IntakeCommand()
);
```

---

## 4. `ParallelDeadlineGroup`

Runs all commands at the same time. The group finishes when the **"deadline" command** finishes. Other commands are interrupted.

```java
new ParallelDeadlineGroup(
    new WaitCommand(3), // deadline command
    new IntakeCommand(),
    new ConveyorCommand()
);
```

---

# Builder syntax

In addition to creating the command group classes like above, there's also an elegant builder pattern syntax that you can use to achieve the same thing but with less code.

These methods are available on any `Command` and allow for concise chaining of behaviors without explicitly creating `CommandGroup` classes.

---

## 1. `.andThen(...)`

Runs one command **after** another, in sequence.

```java
driveForwardCommand
    .andThen(turnCommand)
    .andThen(intakeCommand);
```

Equivalent to:

```java
new SequentialCommandGroup(
    driveForwardCommand,
    turnCommand,
    intakeCommand
);
```

---

## 2. `.alongWith(...)`

Runs multiple commands **in parallel**. The resulting command ends when **all** commands finish.

```java
driveCommand.alongWith(shootCommand);
```

Equivalent to:

```java
new ParallelCommandGroup(driveCommand, shootCommand);
```

---

## 3. `.raceWith(...)`

Runs multiple commands **in parallel**, but ends when **any** of the commands ends. The rest are interrupted.

```java
intakeCommand.raceWith(new WaitCommand(3));
```

Equivalent to:

```java
new ParallelRaceGroup(intakeCommand, new WaitCommand(3));
```

---

## 4. `.deadlineWith(...)`

Runs all commands in parallel, but the group ends when the **original (caller) command** finishes. The others are interrupted.

```java
new WaitCommand(3).deadlineWith(intakeCommand, conveyorCommand);
```

Equivalent to:

```java
new ParallelDeadlineGroup(
    new WaitCommand(3),
    intakeCommand,
    conveyorCommand
);
```

---

## 💡 Tip: Mixing Patterns

These builder methods can be chained together to build readable and powerful routines:

```java
shootCommand
    .alongWith(indexCommand)
    .andThen(driveCommand)
    .raceWith(new WaitCommand(10));
```

---

## 🔄 Important Notes

- Each of these methods returns a new `Command` — they don’t mutate the original.
- You can store chained commands in variables just like any other command:

```java
Command auto = intakeCommand
    .raceWith(new WaitCommand(5))
    .andThen(driveForwardCommand);
```

- Chained commands can be passed directly to `schedule()` or added to a command group.

---
