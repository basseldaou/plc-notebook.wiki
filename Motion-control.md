Switch on, reference and move axes with the standard PLCopen blocks.

An **axis** is a drive that moves something to exact positions: a slide, a gripper, a roller. The blocks here follow PLCopen Motion Control, Part 1. Many real PLCs use the same names. The axis itself is simulated.

## The first axis

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bPowerOn, i_bHomeBtn, i_bMoveBtn, i_bHaltBtn : BOOL;
    i_fTarget : LREAL := 300.0;    // mm
END_VAR
VAR
    s_fbAxisX  : AXIS_REF;    // the axis
    s_fbPower  : MC_Power;
    s_fbHome   : MC_Home;
    s_fbMove   : MC_MoveAbsolute;
    s_fbStopIt : MC_Halt;
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_bPowerOn : BOOL;
    t_bHomeBtn : BOOL;
    t_bMoveBtn : BOOL;
    t_bHaltBtn : BOOL;
    t_fTarget  : LREAL;
END_VAR

// Read the inputs
t_bPowerOn := i_bPowerOn;
t_bHomeBtn := i_bHomeBtn;
t_bMoveBtn := i_bMoveBtn;
t_bHaltBtn := i_bHaltBtn;
t_fTarget := i_fTarget;

s_fbPower(Axis := s_fbAxisX, Enable := t_bPowerOn);
s_fbHome(Axis := s_fbAxisX, Execute := t_bHomeBtn, Position := 0.0);
s_fbMove(Axis := s_fbAxisX, Execute := t_bMoveBtn, Position := t_fTarget,
         Velocity := 150.0, Acceleration := 500.0, Deceleration := 500.0);
s_fbStopIt(Axis := s_fbAxisX, Execute := t_bHaltBtn, Deceleration := 500.0);
END_PROGRAM
```

```pascal
RUN;

DASHBOARD 'My axis'
  GROUP 'Machine'
    AXES : s_fbAxisX (MIN := 0, MAX := 500, UNIT := 'mm', TARGET := i_fTarget);
  END_GROUP
  GROUP 'Operation'
    SWITCH 'Power'     : i_bPowerOn;
    BUTTON 'Reference' : i_bHomeBtn (COLOR := BLUE, ENABLE := s_fbPower.Status);
    INPUT  'Target'    : i_fTarget (MIN := 0, MAX := 500, UNIT := 'mm');
    BUTTON 'Move'      : i_bMoveBtn (COLOR := GREEN, ENABLE := s_fbPower.Status);
    BUTTON 'Halt'      : i_bHaltBtn (COLOR := RED);
  END_GROUP
  GROUP 'State'
    STATES 'Axis X' : s_fbAxisX;
  END_GROUP
END_DASHBOARD
```

1. Switch on **Power**. The state changes from *Disabled* to *Standstill*.
2. Press **Reference**. The axis finds its zero point.
3. Press **Move**. The axis drives to 300 mm and brakes in time.
4. Enter another target and press **Move** again.

The example [One axis](https://basseldaou.github.io/plc-notebook/#one-axis) also shows jogging, saved positions, limits and errors.

![One axis with target, home position and saved positions](https://github.com/basseldaou/plc-notebook/wiki/img/axis.png)

## How the blocks work

- Call every block in every cycle. `Axis := s_fbAxisX` says which axis is meant.
- A **rising edge** of `Execute` starts a command. Holding it does nothing more.
- The outputs tell you what happens:

| Output | Meaning |
|---|---|
| `Busy` | The command is working |
| `Active` | The command controls the axis now |
| `Done` | Finished |
| `CommandAborted` | Another command took over |
| `Error`, `ErrorID` | Refused or failed, and why. See [error numbers](#error-numbers) |

## States of an axis

| State | Meaning |
|---|---|
| *Disabled* | The drive is off |
| *Standstill* | Ready, no motion |
| *Homing* | Looking for the reference |
| *DiscreteMotion* | On the way to a target |
| *ContinuousMotion* | Moving without an end |
| *SynchronizedMotion* | Follows another axis |
| *Stopping* | `MC_Stop` brakes and blocks the axis |
| *ErrorStop* | An error. Only `MC_Reset` leads out of it |

## Two moves without a stop

Normally a new command interrupts the old one. With `BufferMode` it waits, or the axis passes smoothly from one move into the next:

| BufferMode | What happens |
|---|---|
| `mcAborting` | The new command takes over at once. This is the normal case |
| `mcBuffered` | The axis stops at the first target, then goes on |
| `mcBlendingLow` | Passes the first target at the lower of the two velocities |
| `mcBlendingPrevious` | … at the velocity of the first move |
| `mcBlendingNext` | … at the velocity of the second move |
| `mcBlendingHigh` | … at the higher velocity |

Try it in the example [Blending](https://basseldaou.github.io/plc-notebook/#blending).

## Axes that follow each other

- **Gear** (`MC_GearIn`): the slave follows the master with a fixed ratio, like two gear wheels.
- **Cam** (`MC_CamIn`): the slave follows a curve. For each position of the master there is a position of the slave.

Both are in the example [Gear and cam](https://basseldaou.github.io/plc-notebook/#gear-and-cam). [Two axes in sync](https://basseldaou.github.io/plc-notebook/#two-axes-in-sync) moves a gantry with two drives.

## The axis itself

Set up an axis with a call: `s_fbAxisX(SoftLimitEnable := TRUE, SoftLimitNegative := 0.0, SoftLimitPositive := 500.0);`

| Member | Meaning |
|---|---|
| `Modulo` | Length of one turn for a rotary axis, for example 360.0. 0 means a linear axis |
| `MaxVelocity`, `MaxAcceleration` | Limits. At first 1000 units/s and 10000 units/s² |
| `SoftLimitEnable`, `SoftLimitNegative`, `SoftLimitPositive` | Ends of the travel |
| `HomingVelocity`, `SimHomePosition` | Speed of the reference run, and where the reference switch is |
| `SimLag` | How late the simulated axis follows |
| `SimFault` | TRUE simulates a drive fault |
| `ActualPosition`, `ActualVelocity` | Where the axis is, and how fast |
| `State`, `Homed` | State, and whether the reference is known |
| `AxisErrorID`, `ErrorText` | Number of the error, and what it means in words |

## Blocks for the axis

### AXIS_REF

A simulated drive with one axis. All motion blocks work on a variable of this type. Call it once to set it up.

| Name | | Type | Meaning |
|---|---|---|---|
| `Modulo` | input | `LREAL` | Length of one turn, 0 = linear axis |
| `MaxVelocity` | input | `LREAL` | Limit in u/s |
| `MaxAcceleration` | input | `LREAL` | Limit in u/s² |
| `SoftLimitEnable` | input | `BOOL` | Software limits on |
| `SoftLimitNegative` | input | `LREAL` | Lower limit |
| `SoftLimitPositive` | input | `LREAL` | Upper limit |
| `HomingVelocity` | input | `LREAL` | Velocity of MC_Home |
| `SimHomePosition` | input | `LREAL` | Simulation: place of the reference switch |
| `SimLag` | input | `TIME` | Simulation: how late the actual values follow |
| `SimFault` | input | `BOOL` | Simulation: TRUE is a drive fault |
| `ActualPosition` | output | `LREAL` | Actual position |
| `ActualVelocity` | output | `LREAL` | Actual velocity |
| `CommandedPosition` | output | `LREAL` | Set position |
| `CommandedVelocity` | output | `LREAL` | Set velocity |
| `CommandedAcceleration` | output | `LREAL` | Set acceleration |
| `State` | output | `MC_AXIS_STATE` | State of the axis |
| `Homed` | output | `BOOL` | The reference is known |
| `AxisErrorID` | output | `WORD` | Axis error, 0 = none |
| `ErrorText` | output | `STRING` | Last error in words |

```pascal
PROGRAM PLC_PRG
VAR
    s_fbAxisX : AXIS_REF;
END_VAR

s_fbAxisX(MaxVelocity := 500.0, SoftLimitEnable := TRUE, SoftLimitNegative := 0.0, SoftLimitPositive := 400.0);

END_PROGRAM
```

### MC_Power

Switches the drive on and off. No motion is possible without it. Call it in every cycle.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Enable` | input | `BOOL` | TRUE switches the drive on |
| `Status` | output | `BOOL` | The drive is on |
| `Valid` | output | `BOOL` | The outputs are valid |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bOn : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbPower : MC_Power;
END_VAR
VAR_TEMP
    t_bOn : BOOL;
END_VAR

t_bOn := i_bOn;
s_fbPower(Axis := s_fbAxisX, Enable := t_bOn);

END_PROGRAM
```

### MC_Reset

Leaves the state ErrorStop and clears the axis error, after its cause is gone.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bAck : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbClear : MC_Reset;
END_VAR
VAR_TEMP
    t_bAck : BOOL;
END_VAR

t_bAck := i_bAck;
s_fbClear(Axis := s_fbAxisX, Execute := t_bAck);

END_PROGRAM
```

### MC_Home

Moves to the reference switch and gives this place the value Position.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Position` | input | `LREAL` | Position |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbHome : MC_Home;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbHome(Axis := s_fbAxisX, Execute := t_bGo, Position := 0.0);

END_PROGRAM
```

### MC_SetPosition

Gives the present place a new position value, without motion.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Position` | input | `LREAL` | Position |
| `Relative` | input | `BOOL` | TRUE: Position is a distance |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbZero : MC_SetPosition;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbZero(Axis := s_fbAxisX, Execute := t_bGo, Position := 0.0);

END_PROGRAM
```

### MC_SetOverride

Slows down all motion of the axis: 1.0 is full velocity, 0.5 half, 0.0 standstill.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Enable` | input | `BOOL` | Works while TRUE |
| `VelFactor` | input | `LREAL` | 0.0 to 1.0 |
| `Enabled` | output | `BOOL` | The override is in effect |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bSlow : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbOverride : MC_SetOverride;
END_VAR
VAR_TEMP
    t_bSlow : BOOL;
END_VAR

t_bSlow := i_bSlow;
s_fbOverride(Axis := s_fbAxisX, Enable := TRUE, VelFactor := SEL(t_bSlow, 1.0, 0.25));

END_PROGRAM
```


## Blocks for moves

### MC_MoveAbsolute

Moves to a position.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Position` | input | `LREAL` | Position |
| `Velocity` | input | `LREAL` | Velocity in u/s |
| `Acceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Deceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Jerk` | input | `LREAL` | 0 = no jerk limit |
| `Direction` | input | `MC_DIRECTION` | Way to go on a rotary axis |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbMove : MC_MoveAbsolute;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbMove(Axis := s_fbAxisX, Execute := t_bGo, Position := 250.0, Velocity := 100.0);

END_PROGRAM
```

### MC_MoveRelative

Moves by a distance from the position at the start of the command.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Distance` | input | `LREAL` | Distance |
| `Velocity` | input | `LREAL` | Velocity in u/s |
| `Acceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Deceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Jerk` | input | `LREAL` | 0 = no jerk limit |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbMove : MC_MoveRelative;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbMove(Axis := s_fbAxisX, Execute := t_bGo, Distance := 50.0, Velocity := 100.0);

END_PROGRAM
```

### MC_MoveAdditive

Adds a distance to the target of the present move.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Distance` | input | `LREAL` | Distance |
| `Velocity` | input | `LREAL` | Velocity in u/s |
| `Acceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Deceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Jerk` | input | `LREAL` | 0 = no jerk limit |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbMore : MC_MoveAdditive;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbMore(Axis := s_fbAxisX, Execute := t_bGo, Distance := 50.0, Velocity := 100.0);

END_PROGRAM
```

### MC_MoveVelocity

Moves endlessly with a velocity, until another command ends it.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Velocity` | input | `LREAL` | Velocity in u/s |
| `Acceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Deceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Jerk` | input | `LREAL` | 0 = no jerk limit |
| `Direction` | input | `MC_DIRECTION` | Way to go on a rotary axis |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `InVelocity` | output | `BOOL` | Velocity reached |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbRun : MC_MoveVelocity;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbRun(Axis := s_fbAxisX, Execute := t_bGo, Velocity := 100.0);

END_PROGRAM
```

### MC_Halt

Brakes to standstill. Another command may take over while it brakes.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Deceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Jerk` | input | `LREAL` | 0 = no jerk limit |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bPause : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbHalt : MC_Halt;
END_VAR
VAR_TEMP
    t_bPause : BOOL;
END_VAR

t_bPause := i_bPause;
s_fbHalt(Axis := s_fbAxisX, Execute := t_bPause);

END_PROGRAM
```

### MC_Stop

Brakes to standstill and blocks all other motion while Execute is TRUE. This is not an emergency stop.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Deceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Jerk` | input | `LREAL` | 0 = no jerk limit |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bStop : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbBrake : MC_Stop;
END_VAR
VAR_TEMP
    t_bStop : BOOL;
END_VAR

t_bStop := i_bStop;
s_fbBrake(Axis := s_fbAxisX, Execute := t_bStop);

END_PROGRAM
```


## Blocks for synchronized motion

### MC_GearIn

Couples a slave axis to a master axis like a gear. The slave runs with RatioNumerator / RatioDenominator times the velocity of the master.

| Name | | Type | Meaning |
|---|---|---|---|
| `Master` | input | `AXIS_REF` | The axis that leads |
| `Slave` | input | `AXIS_REF` | The axis that follows |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `RatioNumerator` | input | `INT` | Gear ratio, upper number |
| `RatioDenominator` | input | `UINT` | Gear ratio, lower number |
| `MasterValueSource` | input | `MC_SOURCE` | Follow the set value or the actual value |
| `Acceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Deceleration` | input | `LREAL` | 0 = MaxAcceleration |
| `Jerk` | input | `LREAL` | 0 = no jerk limit |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `InGear` | output | `BOOL` | The ratio is reached |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbAxisY : AXIS_REF;
    s_fbGear : MC_GearIn;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbGear(Master := s_fbAxisX, Slave := s_fbAxisY, Execute := t_bGo, RatioNumerator := 1, RatioDenominator := 2);

END_PROGRAM
```

### MC_GearOut

Ends the gear. The slave keeps its velocity: stop it with MC_Halt or give it a new command.

| Name | | Type | Meaning |
|---|---|---|---|
| `Slave` | input | `AXIS_REF` | The axis that follows |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisY : AXIS_REF;
    s_fbLeave : MC_GearOut;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbLeave(Slave := s_fbAxisY, Execute := t_bGo);

END_PROGRAM
```

### MC_CAM_REF

Points of a cam: at the master position Master[i], the slave is at Slave[i].

| Name | | Type | Meaning |
|---|---|---|---|
| `Master` | input | `ARRAY OF LREAL` | Master positions, rising |
| `Slave` | input | `ARRAY OF LREAL` | Slave positions |
| `Linear` | input | `BOOL` | TRUE: straight lines between the points |

```pascal
PROGRAM PLC_PRG
VAR
    s_aMasterPoints : ARRAY[1..3] OF LREAL := [0.0, 180.0, 360.0];
    s_aSlavePoints : ARRAY[1..3] OF LREAL := [0.0, 50.0, 0.0];
    s_fbCam : MC_CAM_REF;
END_VAR

s_fbCam(Master := s_aMasterPoints, Slave := s_aSlavePoints);

END_PROGRAM
```

### MC_CamTableSelect

Checks a cam table and prepares it for MC_CamIn.

| Name | | Type | Meaning |
|---|---|---|---|
| `Master` | input | `AXIS_REF` | The axis that leads |
| `Slave` | input | `AXIS_REF` | The axis that follows |
| `CamTable` | input | `MC_CAM_REF` | The points of the cam |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Periodic` | input | `BOOL` | TRUE: the cam repeats |
| `MasterAbsolute` | input | `BOOL` | TRUE: the table holds master positions, FALSE: distances |
| `SlaveAbsolute` | input | `BOOL` | TRUE: the table holds slave positions, FALSE: distances |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |
| `CamTableID` | output | `UINT` | Number from MC_CamTableSelect |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbAxisY : AXIS_REF;
    s_fbCam : MC_CAM_REF;
    s_fbTable : MC_CamTableSelect;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbTable(Master := s_fbAxisX, Slave := s_fbAxisY, CamTable := s_fbCam, Execute := t_bGo, Periodic := TRUE);

END_PROGRAM
```

### MC_CamIn

Couples a slave axis to a master axis by a cam table.

| Name | | Type | Meaning |
|---|---|---|---|
| `Master` | input | `AXIS_REF` | The axis that leads |
| `Slave` | input | `AXIS_REF` | The axis that follows |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `MasterOffset` | input | `LREAL` | Shifts the cam along the master |
| `SlaveOffset` | input | `LREAL` | Shifts the cam along the slave |
| `MasterScaling` | input | `LREAL` | Stretches the cam along the master |
| `SlaveScaling` | input | `LREAL` | Stretches the cam along the slave |
| `StartMode` | input | `MC_START_MODE` | How the slave gets onto the cam |
| `MasterValueSource` | input | `MC_SOURCE` | Follow the set value or the actual value |
| `CamTableID` | input | `UINT` | Number from MC_CamTableSelect |
| `BufferMode` | input | `MC_BUFFER_MODE` | Interrupt the present command, or wait and blend |
| `InSync` | output | `BOOL` | The slave is on the cam |
| `Busy` | output | `BOOL` | Working |
| `Active` | output | `BOOL` | Controls the axis now |
| `CommandAborted` | output | `BOOL` | Another command took over |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |
| `EndOfProfile` | output | `BOOL` | TRUE at the end of the cam |

```pascal
PROGRAM PLC_PRG
VAR
    s_fbAxisX : AXIS_REF;
    s_fbAxisY : AXIS_REF;
    s_fbTable : MC_CamTableSelect;
    s_fbFollow : MC_CamIn;
END_VAR

s_fbFollow(Master := s_fbAxisX, Slave := s_fbAxisY, Execute := s_fbTable.Done, StartMode := mcRampIn, CamTableID := s_fbTable.CamTableID);

END_PROGRAM
```

### MC_CamOut

Ends the cam. The slave keeps its velocity.

| Name | | Type | Meaning |
|---|---|---|---|
| `Slave` | input | `AXIS_REF` | The axis that follows |
| `Execute` | input | `BOOL` | Rising edge starts the command |
| `Done` | output | `BOOL` | Finished |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR
    s_fbAxisY : AXIS_REF;
    s_fbLeave : MC_CamOut;
END_VAR
VAR_TEMP
    t_bGo : BOOL;
END_VAR

t_bGo := i_bGo;
s_fbLeave(Slave := s_fbAxisY, Execute := t_bGo);

END_PROGRAM
```


## Blocks for reading

### MC_ReadStatus

Shows the state of the axis as single BOOL outputs.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Enable` | input | `BOOL` | Works while TRUE |
| `Valid` | output | `BOOL` | The outputs are valid |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |
| `ErrorStop` | output | `BOOL` | The axis is in ErrorStop |
| `Disabled` | output | `BOOL` | The axis is in Disabled |
| `Stopping` | output | `BOOL` | The axis is in Stopping |
| `Homing` | output | `BOOL` | The axis is in Homing |
| `Standstill` | output | `BOOL` | The axis is in Standstill |
| `DiscreteMotion` | output | `BOOL` | The axis is in DiscreteMotion |
| `ContinuousMotion` | output | `BOOL` | The axis is in ContinuousMotion |
| `SynchronizedMotion` | output | `BOOL` | The axis is in SynchronizedMotion |

```pascal
PROGRAM PLC_PRG
VAR_OUTPUT
    q_bStill : BOOL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbStatus : MC_ReadStatus;
END_VAR

s_fbStatus(Axis := s_fbAxisX, Enable := TRUE);
q_bStill := s_fbStatus.Standstill;

END_PROGRAM
```

### MC_ReadActualPosition

Reads the actual position.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Enable` | input | `BOOL` | Works while TRUE |
| `Valid` | output | `BOOL` | The outputs are valid |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |
| `Position` | output | `LREAL` | Position |

```pascal
PROGRAM PLC_PRG
VAR_OUTPUT
    q_fPos : LREAL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbReader : MC_ReadActualPosition;
END_VAR

s_fbReader(Axis := s_fbAxisX, Enable := TRUE);
q_fPos := s_fbReader.Position;

END_PROGRAM
```

### MC_ReadActualVelocity

Reads the actual velocity.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Enable` | input | `BOOL` | Works while TRUE |
| `Valid` | output | `BOOL` | The outputs are valid |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |
| `Velocity` | output | `LREAL` | Velocity in u/s |

```pascal
PROGRAM PLC_PRG
VAR_OUTPUT
    q_fSpeed : LREAL;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbReader : MC_ReadActualVelocity;
END_VAR

s_fbReader(Axis := s_fbAxisX, Enable := TRUE);
q_fSpeed := s_fbReader.Velocity;

END_PROGRAM
```

### MC_ReadAxisError

Reads the error number of the axis. 0 means no error.

| Name | | Type | Meaning |
|---|---|---|---|
| `Axis` | input | `AXIS_REF` | The axis |
| `Enable` | input | `BOOL` | Works while TRUE |
| `Valid` | output | `BOOL` | The outputs are valid |
| `Busy` | output | `BOOL` | Working |
| `Error` | output | `BOOL` | The command failed |
| `ErrorID` | output | `WORD` | Reason as a number |
| `AxisErrorID` | output | `WORD` | Axis error, 0 = none |

```pascal
PROGRAM PLC_PRG
VAR_OUTPUT
    q_nCode : WORD;
END_VAR
VAR
    s_fbAxisX : AXIS_REF;
    s_fbReader : MC_ReadAxisError;
END_VAR

s_fbReader(Axis := s_fbAxisX, Enable := TRUE);
q_nCode := s_fbReader.AxisErrorID;

END_PROGRAM
```


## Error numbers

`s_fbAxisX.ErrorText` tells you the reason in words. The numbers:

| ErrorID | Meaning | What to do |
|---|---|---|
| 1 | The axis is not switched on | Call `MC_Power` with `Enable := TRUE` |
| 2 | The axis is in *ErrorStop* | Remove the cause, then `MC_Reset` |
| 3 | Not allowed in this state | Wait until the axis stands still. Let go of `MC_Stop` |
| 10 | Velocity is 0 or too high | Change `Velocity`, or `MaxVelocity` of the axis |
| 11 | Acceleration is negative or too high | Change it, or `MaxAcceleration` of the axis |
| 12 | Position is outside one turn | Only values from 0 to `Modulo` |
| 13 | Target is outside the travel | Change the target or the software limits |
| 14 | An input value is not valid | Check the inputs of the block |
| 20 | The axis does not follow a master | Couple it first |
| 21 | Master and slave are the same axis | Use two axes |
| 22 | The cam table is not valid | At least 2 points, with rising master values |
| 23 | The slave is not at the start of the cam | Use `mcRampIn` or `mcRelative` |
| 30 | Drive fault | Switch `SimFault` off, then `MC_Reset` |
| 31 | The axis ran into a software limit | `MC_Reset`, then move back |
| 32 | The slave would have to be too fast | Slower master, or a smaller ratio |
| 33 | The command ended because of an axis error | See `AxisErrorID` |

## Differences from the standard

- Values are `LREAL` instead of `REAL`.
- `Acceleration := 0` uses the highest allowed value. `Jerk := 0` means no jerk limit.
- Not available: superimposed moves, torque, phasing, touch probe, digital cam switch, and the parts of the standard for robots and hydraulics.
- If the PLC stops, the axes freeze. A real drive would brake.
- The blocks are not certified by PLCopen.

---
Back: [Recipes](https://github.com/basseldaou/plc-notebook/wiki/Recipes) · Next: [Networks](https://github.com/basseldaou/plc-notebook/wiki/Networks)
