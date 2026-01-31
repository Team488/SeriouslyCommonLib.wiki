# Setpoint Subsystem & Maintainer Command Pattern Guide

## What is This Pattern?

The **Setpoint Subsystem with Maintainer Command** pattern is a framework for controlling robot mechanisms that need to:
- Move to specific positions (like an elevator going to a height, or an arm rotating to an angle)
- Stay at those positions automatically
- Allow human control when needed
- Smoothly transition between automatic and manual modes

Think of it like cruise control in a car: you can set a target speed (automatic mode), but you can override it by pressing the gas pedal (manual mode), and when you let go, it returns to maintaining the target speed.

## The Three Main Components

### 1. BaseSetpointSubsystem (The Mechanism)
This represents your physical subsystem (elevator, arm, shooter, etc.). It knows:
- **Where it is now** (`getCurrentValue()`)
- **Where it should be** (`getTargetValue()`)
- **How to move** (`setPower()`)
- **Whether it's calibrated** (knows its true position)

### 2. BaseMaintainerCommand (The Brain)
This command runs continuously in the background. It:
- Checks if a human is controlling the mechanism
- If not, automatically moves the mechanism to its target
- Reports when the target is reached
- Smoothly transitions between human and automatic control

### 3. SetTargetCommand (The Goal Setter)
These are one-time commands that say "go to this position." For example:
- "Move elevator to 1.5 meters"
- "Rotate arm to 90 degrees"

## How They Work Together

```
┌─────────────────────────────────────┐
│   Operator Presses Button           │
│   "Go to high position"              │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│   SetTargetCommand Runs              │
│   Sets target = 1.5 meters           │
│   (then immediately finishes)        │
└────────────┬────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────────────┐
│   MaintainerCommand (always running)             │
│   - Sees target is 1.5m, currently at 0.2m       │
│   - Calculates: need to go UP                    │
│   - Applies power to motor                       │
│   - Repeats until position reached               │
│   - Reports "at goal!"                           │
└──────────────────────────────────────────────────┘
```

## State Machine: How Maintainer Decides What To Do

The maintainer command uses a state machine to decide its behavior each loop:

```
Is human moving joystick?
    YES → HUMAN CONTROL (apply joystick input directly)
    NO  ↓

Did human just let go of joystick?
    YES → COAST (slowly stop or hold position)
    NO  ↓

Is subsystem calibrated?
    NO  → UNCALIBRATED (usually same as human control)
    YES ↓

    → MACHINE CONTROL (use PID to reach target)
```

### State Descriptions:

1. **HUMAN CONTROL**: Operator has the joystick - apply that input directly to motors
2. **COAST**: Operator just let go - smoothly transition (might apply small holding power)
3. **MACHINE CONTROL**: Automatically drive to target using PID or motion profiles
4. **UNCALIBRATED**: Subsystem doesn't know where it is - usually allow manual control only

## Real Example: Elevator System

Let's look at how the elevator uses this pattern:

### ElevatorSubsystem
```java
public class ElevatorSubsystem extends BaseSetpointSubsystem<Distance, Double> {
    private Distance elevatorTargetHeight;
    private boolean isCalibrated;

    @Override
    public Distance getCurrentValue() {
        // Read from sensors (laser + encoders)
        return Meters.of(sensorFusionFilter.calculateFilteredValue(...));
    }

    @Override
    public Distance getTargetValue() {
        return elevatorTargetHeight;
    }

    @Override
    public void setTargetValue(Distance value) {
        elevatorTargetHeight.mut_replace(value);
    }

    @Override
    public void setPower(Double power) {
        // Safety checks (don't go too low/high)
        // Then apply voltage to motor
        masterMotor.setVoltage(Volts.of(power * 12));
    }
}
```

**Key Points:**
- Uses `Distance` for target/current (type-safe, clear units)
- Uses `Double` for power (-1.0 to 1.0)
- Sensor fusion combines multiple sensors for accuracy
- Safety limits prevent damage

### ElevatorMaintainerCommand
```java
public class ElevatorMaintainerCommand extends BaseMaintainerCommand<Distance, Double> {

    @Override
    protected void coastAction() {
        // Hold position against gravity
        elevator.setPower(0.05); // Small upward power
    }

    @Override
    protected void calibratedMachineControlAction() {
        // Use motion profile for smooth movement
        double targetInMeters = elevator.getTargetValue().in(Meters);
        double currentInMeters = elevator.getCurrentValue().in(Meters);

        // Calculate smooth path
        profileManager.setTargetPosition(targetInMeters, currentInMeters, ...);
        var setpoint = profileManager.getRecommendedPositionForTime();

        // Tell motor controller to go there
        elevator.setElevatorHeightGoalOnMotor(setpoint);
    }

    @Override
    protected Double getHumanInput() {
        // Get joystick, apply deadband
        double raw = oi.operatorGamepad.getLeftStickY();
        return constrain(deadband(raw), -0.5, 0.8);
    }

    @Override
    protected double getErrorMagnitude() {
        // How far from target?
        return Math.abs(
            elevator.getTargetValue().in(Meters) -
            elevator.getCurrentValue().in(Meters)
        );
    }
}
```

**Key Points:**
- Coast applies small gravity compensation
- Machine control uses motion profiling for smooth movement
- Human input comes from joystick with safety limits
- Error is calculated in meters

## Step-by-Step: Creating Your Own

### Step 1: Choose Your Types

Decide what types to use for `<TargetT, PowerT>`:

**Common Choices:**
- **Simple subsystem**: `<Double, Double>` → Use `BaseSimpleSetpointSubsystem`
- **Position-based**: `<Distance, Double>` or `<Angle, Double>`
- **Advanced**: `<Angle, Voltage>` or custom types

### Step 2: Create Your Subsystem

```java
@Singleton
public class ArmSubsystem extends BaseSetpointSubsystem<Angle, Double> {

    private Angle targetAngle = Degrees.of(0);
    private boolean isCalibrated = false;

    @Inject
    public ArmSubsystem(/* dependencies */) {
        // Setup motors, sensors, etc.
    }

    @Override
    public Angle getCurrentValue() {
        // Read encoder/sensor
        return Degrees.of(encoder.getPosition());
    }

    @Override
    public Angle getTargetValue() {
        return targetAngle;
    }

    @Override
    public void setTargetValue(Angle value) {
        targetAngle = value;
    }

    @Override
    public void setPower(Double power) {
        // Apply to motor (with safety checks!)
        motor.set(power);
    }

    @Override
    public boolean isCalibrated() {
        return isCalibrated;
    }

    @Override
    protected boolean areTwoTargetsEquivalent(Angle t1, Angle t2) {
        // Are these angles close enough to be "the same"?
        return t1.isEquivalent(t2);
    }
}
```

### Step 3: Create Your Maintainer

```java
public class ArmMaintainerCommand extends BaseMaintainerCommand<Angle, Double> {

    private final ArmSubsystem arm;
    private final OperatorInterface oi;

    @Inject
    public ArmMaintainerCommand(
        ArmSubsystem arm,
        PropertyFactory pf,
        HumanVsMachineDecider.HumanVsMachineDeciderFactory hvmFactory,
        OperatorInterface oi
    ) {
        // Parameters: subsystem, pf, hvmFactory, errorTolerance, timeStableWindow
        super(arm, pf, hvmFactory, 2.0, 0.1);
        //                              ^^^ within 2 degrees = "at goal"
        //                                   ^^^ stable for 0.1 seconds
        this.arm = arm;
        this.oi = oi;
    }

    @Override
    protected void coastAction() {
        // Do nothing when coasting
        arm.setPower(0.0);
    }

    @Override
    protected void calibratedMachineControlAction() {
        // Use PID to reach target
        double error = getErrorMagnitude();
        double power = pidController.calculate(
            arm.getCurrentValue().in(Degrees),
            arm.getTargetValue().in(Degrees)
        );
        arm.setPower(power);
    }

    @Override
    protected Double getHumanInput() {
        // Get joystick
        double raw = oi.operatorGamepad.getRightStickY();
        return deadband(raw, 0.1);
    }

    @Override
    protected double getHumanInputMagnitude() {
        return Math.abs(getHumanInput());
    }

    @Override
    protected double getErrorMagnitude() {
        return Math.abs(
            arm.getTargetValue().in(Degrees) -
            arm.getCurrentValue().in(Degrees)
        );
    }
}
```

### Step 4: Set as Default Command

In `RobotContainer` or subsystem's `setupDefaultCommand()`:

```java
armSubsystem.setDefaultCommand(armMaintainerCommand);
```

### Step 5: Create Position Commands

```java
// Method 1: Use the built-in factory
var goToLowPosition = armSubsystem.createSetTargetCommand(Degrees.of(45));

// Method 2: Create custom command class for complex logic
public class ArmToScoringCommand extends SetTargetCommand<Angle> {
    private final ArmSubsystem arm;

    @Inject
    public ArmToScoringCommand(ArmSubsystem arm) {
        super(arm);
        this.arm = arm;
    }

    @Override
    public void initialize() {
        // Set target based on game state
        Angle target = calculateScoringAngle();
        arm.setTargetValue(target);
    }
}
```

### Step 6: Wait for Goals in Command Groups

```java
// Wait until arm reaches position, then do something else
new SequentialCommandGroup(
    armSubsystem.createSetTargetCommand(Degrees.of(90)),
    new WaitUntilCommand(() -> armSubsystem.isMaintainerAtGoal()),
    new ScoreGamePieceCommand()
)
```

## Important Methods to Remember

### In Your Subsystem:
- `getCurrentValue()` - Where are we now?
- `getTargetValue()` - Where should we be?
- `setTargetValue(value)` - Set new target
- `setPower(power)` - Apply motor power
- `isCalibrated()` - Do we know our position?
- `isMaintainerAtGoal()` - Are we at the target? (call from other commands)

### In Your Maintainer:
- `coastAction()` - What to do when coasting (often: do nothing or light hold)
- `calibratedMachineControlAction()` - How to reach target (PID/motion profile)
- `getHumanInput()` - Read joystick/controls
- `getHumanInputMagnitude()` - How much is human inputting? (for deadband)
- `getErrorMagnitude()` - How far from target?

## Advanced Topics

### Custom "At Goal" Conditions

Sometimes you need extra conditions beyond just position:

```java
@Override
protected boolean additionalAtGoalChecks() {
    // Also check that we're not moving too fast
    boolean notMovingTooFast = arm.getVelocity().lt(DegreesPerSecond.of(5));
    return notMovingTooFast;
}
```

### Collision Avoidance

Check for dangerous positions in machine control:

```java
@Override
protected void calibratedMachineControlAction() {
    // Safety: Don't move arm high if elevator is low
    if (wouldHitRobot(arm.getTargetValue())) {
        // Override to safe position
        arm.setPower(0);
        return;
    }

    // Normal control
    super.calibratedMachineControlAction();
}
```

### Motion Profiling vs Simple PID

**Simple PID** (easier to start):
```java
protected void calibratedMachineControlAction() {
    double power = pidController.calculate(
        arm.getCurrentValue().in(Degrees),
        arm.getTargetValue().in(Degrees)
    );
    arm.setPower(power);
}
```

**Motion Profiling** (smoother, more advanced):
```java
protected void calibratedMachineControlAction() {
    profileManager.setTargetPosition(
        arm.getTargetValue().in(Degrees),
        arm.getCurrentValue().in(Degrees),
        arm.getVelocity().in(DegreesPerSecond)
    );
    var setpoint = profileManager.getRecommendedPositionForTime();
    arm.setGoalOnMotor(Degrees.of(setpoint));
}
```

## Debugging Tips

### "My subsystem never reaches at goal!"
1. Check your error tolerance - is it too small?
2. Check your time stable window - does position oscillate?
3. Add logging: `log.info("Error: " + getErrorMagnitude());`
4. Is `isCalibrated()` returning true?

### "Human control doesn't work!"
1. Check joystick mapping in `getHumanInput()`
2. Check deadband value - is it too high?
3. Verify `getHumanInputMagnitude()` matches your deadband logic

### "It keeps switching between human and auto!"
1. Adjust the human vs machine decider sensitivity
2. Check for noise in joystick input (apply larger deadband)
3. Look at the coast time window

### "Motor runs away / doesn't stop!"
1. Verify PID constants are tuned
2. Add safety limits in `setPower()`
3. Check sensor direction matches motor direction
4. Ensure `coastAction()` actually stops or holds

## File Location Reference

**Base Classes (in SeriouslyCommonLib):**
- `BaseSetpointSubsystem.java`
- `BaseMaintainerCommand.java`
- `BaseSimpleSetpointSubsystem.java`
- `BaseSimpleMaintainerCommand.java`

**Real Examples (in this repo):**
- Elevator: `src/main/java/competition/subsystems/elevator/`
- Coral Arm: `src/main/java/competition/subsystems/coral_arm/`

## Quick Reference Table

| What You Need | Base Class | Generic Types | Example |
|---------------|------------|---------------|---------|
| Simple subsystem (doubles) | `BaseSimpleSetpointSubsystem` | `<Double, Double>` | Basic shooter wheel |
| Position-based subsystem | `BaseSetpointSubsystem` | `<Distance, Double>` | Elevator |
| Angle-based subsystem | `BaseSetpointSubsystem` | `<Angle, Double>` | Rotating arm |
| Simple maintainer | `BaseSimpleMaintainerCommand` | `<Double, Double>` | Basic PID control |
| Advanced maintainer | `BaseMaintainerCommand` | `<TargetT, PowerT>` | Motion profiled control |

## Summary

The Setpoint Subsystem pattern gives you:
- Automatic position control
- Safe human override
- Smooth transitions
- Type-safe targets
- Reusable architecture

Remember the three components:
1. **Subsystem** - What is this mechanism and how does it move?
2. **Maintainer** - How do we get to the target?
3. **SetTarget** - Where should we go?

Start simple with `BaseSimpleSetpointSubsystem` and a basic PID controller, then add complexity as needed!
