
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
