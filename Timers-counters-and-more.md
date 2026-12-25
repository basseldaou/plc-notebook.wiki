The ready-made standard blocks, and how to write your own.

## How to use a block

A **function block** is a part with a memory, such as a timer. You need three steps:

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bStartBtn : BOOL;
END_VAR
VAR_OUTPUT
    q_bMotor : BOOL;
END_VAR
VAR
    s_fbDelay : TON;    // 1. declare it: this is one timer
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_bStartBtn : BOOL;
END_VAR

// Read the inputs
t_bStartBtn := i_bStartBtn;

s_fbDelay(IN := t_bStartBtn, PT := T#3s);  // 2. call it in every cycle

// Write the outputs
q_bMotor := s_fbDelay.Q;                   // 3. read its output
END_PROGRAM
```

- Each timer needs its own variable. For two delays, declare two `TON`.
- Call the block **in every cycle**, not inside an `IF`. Otherwise its time does not go on correctly.
- Inputs that you leave out keep their last value.

## Timers

### TON

On-delay. Q becomes TRUE when IN has been TRUE for the time PT without a break. When IN becomes FALSE, Q and ET go back at once.

| Name | | Type | Meaning |
|---|---|---|---|
| `IN` | input | `BOOL` | Starts the timer |
| `PT` | input | `TIME` | Time |
| `Q` | output | `BOOL` | TRUE after the delay |
| `ET` | output | `TIME` | Time elapsed |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bStart : BOOL;
END_VAR
VAR_OUTPUT
    q_bMotor : BOOL;
END_VAR
VAR
    s_fbDelay : TON;
END_VAR
VAR_TEMP
    t_bStart : BOOL;
END_VAR

t_bStart := i_bStart;
s_fbDelay(IN := t_bStart, PT := T#3s);
q_bMotor := s_fbDelay.Q;

END_PROGRAM
```

### TOF

Off-delay. Q becomes TRUE together with IN and stays TRUE for the time PT after IN has become FALSE.

| Name | | Type | Meaning |
|---|---|---|---|
| `IN` | input | `BOOL` | Starts the timer |
| `PT` | input | `TIME` | Time |
| `Q` | output | `BOOL` | TRUE until the delay is over |
| `ET` | output | `TIME` | Time elapsed |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bDoor : BOOL;
END_VAR
VAR_OUTPUT
    q_bLight : BOOL;
END_VAR
VAR
    s_fbAfter : TOF;
END_VAR
VAR_TEMP
    t_bDoor : BOOL;
END_VAR

t_bDoor := i_bDoor;
s_fbAfter(IN := t_bDoor, PT := T#30s);
q_bLight := s_fbAfter.Q;

END_PROGRAM
```

### TP

Pulse. A rising edge of IN makes Q TRUE for exactly the time PT. Changes of IN during the pulse have no effect.

| Name | | Type | Meaning |
|---|---|---|---|
| `IN` | input | `BOOL` | Starts the timer |
| `PT` | input | `TIME` | Time |
| `Q` | output | `BOOL` | TRUE during the pulse |
| `ET` | output | `TIME` | Time elapsed |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bButton : BOOL;
END_VAR
VAR_OUTPUT
    q_bHorn : BOOL;
END_VAR
VAR
    s_fbPulse : TP;
END_VAR
VAR_TEMP
    t_bButton : BOOL;
END_VAR

t_bButton := i_bButton;
s_fbPulse(IN := t_bButton, PT := T#1s);
q_bHorn := s_fbPulse.Q;

END_PROGRAM
```

### BLINK

Clock signal. While ENABLE is TRUE, OUT alternates between TIMELOW and TIMEHIGH. Not part of IEC 61131-3: it follows the block in the CODESYS library Util.

| Name | | Type | Meaning |
|---|---|---|---|
| `ENABLE` | input | `BOOL` | Switches the clock on |
| `TIMELOW` | input | `TIME` | Time FALSE |
| `TIMEHIGH` | input | `TIME` | Time TRUE |
| `OUT` | output | `BOOL` | Clock signal |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bFault : BOOL;
END_VAR
VAR_OUTPUT
    q_bLamp : BOOL;
END_VAR
VAR
    s_fbFlash : BLINK;
END_VAR
VAR_TEMP
    t_bFault : BOOL;
END_VAR

t_bFault := i_bFault;
s_fbFlash(ENABLE := t_bFault, TIMELOW := T#500ms, TIMEHIGH := T#500ms);
q_bLamp := s_fbFlash.OUT AND t_bFault;

END_PROGRAM
```


## Counters

### CTU

Counts up by 1 at every rising edge of CU. Q is TRUE while CV is at or above PV. For numbers above 32767 there is CTU_DINT; CTD_DINT and CTUD_DINT work the same way.

| Name | | Type | Meaning |
|---|---|---|---|
| `CU` | input | `BOOL` | Rising edge counts up |
| `RESET` | input | `BOOL` | Sets the counter to 0 |
| `PV` | input | `INT` | Limit or start value |
| `Q` | output | `BOOL` | TRUE while CV is at or above PV |
| `CV` | output | `INT` | Count |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bPart : BOOL;
    i_bClear : BOOL;
END_VAR
VAR_OUTPUT
    q_bFull : BOOL;
END_VAR
VAR
    s_fbParts : CTU;
END_VAR
VAR_TEMP
    t_bPart : BOOL;
    t_bClear : BOOL;
END_VAR

t_bPart := i_bPart;
t_bClear := i_bClear;
s_fbParts(CU := t_bPart, RESET := t_bClear, PV := 10);
q_bFull := s_fbParts.Q;

END_PROGRAM
```

### CTD

Counts down by 1 at every rising edge of CD. LOAD sets CV to PV. Q is TRUE while CV is 0 or less.

| Name | | Type | Meaning |
|---|---|---|---|
| `CD` | input | `BOOL` | Rising edge counts down |
| `LOAD` | input | `BOOL` | Sets the counter to PV |
| `PV` | input | `INT` | Limit or start value |
| `Q` | output | `BOOL` | TRUE while CV is 0 or less |
| `CV` | output | `INT` | Count |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bTaken : BOOL;
    i_bRefill : BOOL;
END_VAR
VAR_OUTPUT
    q_bEmpty : BOOL;
END_VAR
VAR
    s_fbStock : CTD;
END_VAR
VAR_TEMP
    t_bTaken : BOOL;
    t_bRefill : BOOL;
END_VAR

t_bTaken := i_bTaken;
t_bRefill := i_bRefill;
s_fbStock(CD := t_bTaken, LOAD := t_bRefill, PV := 20);
q_bEmpty := s_fbStock.Q;

END_PROGRAM
```

### CTUD

Counts up at every rising edge of CU and down at every rising edge of CD. RESET has priority over LOAD, and both over counting.

| Name | | Type | Meaning |
|---|---|---|---|
| `CU` | input | `BOOL` | Rising edge counts up |
| `CD` | input | `BOOL` | Rising edge counts down |
| `RESET` | input | `BOOL` | Sets the counter to 0 |
| `LOAD` | input | `BOOL` | Sets the counter to PV |
| `PV` | input | `INT` | Limit or start value |
| `QU` | output | `BOOL` | TRUE while CV is at or above PV |
| `QD` | output | `BOOL` | TRUE while CV is 0 or less |
| `CV` | output | `INT` | Count |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bEntry : BOOL;
    i_bLeave : BOOL;
    i_bClear : BOOL;
END_VAR
VAR_OUTPUT
    q_bFull : BOOL;
END_VAR
VAR
    s_fbCars : CTUD;
END_VAR
VAR_TEMP
    t_bEntry : BOOL;
    t_bLeave : BOOL;
    t_bClear : BOOL;
END_VAR

t_bEntry := i_bEntry;
t_bLeave := i_bLeave;
t_bClear := i_bClear;
s_fbCars(CU := t_bEntry, CD := t_bLeave, RESET := t_bClear, LOAD := FALSE, PV := 50);
q_bFull := s_fbCars.QU;

END_PROGRAM
```


## Edges

An edge is the moment at which a signal changes.

### R_TRIG

Rising edge. Q is TRUE for one cycle when CLK changes from FALSE to TRUE.

| Name | | Type | Meaning |
|---|---|---|---|
| `CLK` | input | `BOOL` | Signal to watch |
| `Q` | output | `BOOL` | TRUE for one cycle |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bButton : BOOL;
END_VAR
VAR
    s_nPresses : INT;
    s_fbEdge : R_TRIG;
END_VAR
VAR_TEMP
    t_bButton : BOOL;
END_VAR

t_bButton := i_bButton;
s_fbEdge(CLK := t_bButton);
IF s_fbEdge.Q THEN
    s_nPresses := s_nPresses + 1;
END_IF;

END_PROGRAM
```

### F_TRIG

Falling edge. Q is TRUE for one cycle when CLK changes from TRUE to FALSE. As in the standard, also in the first cycle if CLK is FALSE then.

| Name | | Type | Meaning |
|---|---|---|---|
| `CLK` | input | `BOOL` | Signal to watch |
| `Q` | output | `BOOL` | TRUE for one cycle |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bSensor : BOOL;
END_VAR
VAR
    s_nPassed : INT;
    s_fbEdge : F_TRIG;
END_VAR
VAR_TEMP
    t_bSensor : BOOL;
END_VAR

t_bSensor := i_bSensor;
s_fbEdge(CLK := t_bSensor);
IF s_fbEdge.Q THEN
    s_nPassed := s_nPassed + 1;
END_IF;

END_PROGRAM
```


## Flip-flops

### SR

Memory with priority for setting. SET1 makes Q1 TRUE, RESET makes it FALSE. If both are TRUE, Q1 is TRUE.

| Name | | Type | Meaning |
|---|---|---|---|
| `SET1` | input | `BOOL` | Sets Q1, has priority |
| `RESET` | input | `BOOL` | Resets Q1 |
| `Q1` | output | `BOOL` | Memory |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bLevel : BOOL;
    i_bAck : BOOL;
END_VAR
VAR_OUTPUT
    q_bAlarm : BOOL;
END_VAR
VAR
    s_fbMemory : SR;
END_VAR
VAR_TEMP
    t_bLevel : BOOL;
    t_bAck : BOOL;
END_VAR

t_bLevel := i_bLevel;
t_bAck := i_bAck;
s_fbMemory(SET1 := t_bLevel, RESET := t_bAck);
q_bAlarm := s_fbMemory.Q1;

END_PROGRAM
```

### RS

Memory with priority for resetting. SET makes Q1 TRUE, RESET1 makes it FALSE. If both are TRUE, Q1 is FALSE. Use this for motors, so that stop always wins.

| Name | | Type | Meaning |
|---|---|---|---|
| `SET` | input | `BOOL` | Sets Q1 |
| `RESET1` | input | `BOOL` | Resets Q1, has priority |
| `Q1` | output | `BOOL` | Memory |

```pascal
PROGRAM PLC_PRG
VAR_INPUT
    i_bStart : BOOL;
    i_bStop : BOOL;
END_VAR
VAR_OUTPUT
    q_bMotor : BOOL;
END_VAR
VAR
    s_fbMemory : RS;
END_VAR
VAR_TEMP
    t_bStart : BOOL;
    t_bStop : BOOL;
END_VAR

t_bStart := i_bStart;
t_bStop := i_bStop;
s_fbMemory(SET := t_bStart, RESET1 := t_bStop);
q_bMotor := s_fbMemory.Q1;

END_PROGRAM
```


## Write your own function block

If you need the same thing several times, write it once. This block switches a motor and counts how often it was started:

```pascal
FUNCTION_BLOCK FB_Motor
VAR_INPUT
    i_bStart : BOOL;
    i_bStop  : BOOL;
END_VAR
VAR_OUTPUT
    q_bRun    : BOOL;
    q_nStarts : DINT;
END_VAR
VAR
    s_fbStarted : R_TRIG;

    // Values of the outputs, kept until the next cycle
    s_bRun      : BOOL;
    s_nStarts   : DINT;
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_bStart : BOOL;
    t_bStop  : BOOL;
END_VAR

// Read the inputs
t_bStart := i_bStart;
t_bStop := i_bStop;

s_bRun := (t_bStart OR s_bRun) AND NOT t_bStop;
s_fbStarted(CLK := s_bRun);
IF s_fbStarted.Q THEN
    s_nStarts := s_nStarts + 1;
END_IF

// Write the outputs
q_bRun := s_bRun;
q_nStarts := s_nStarts;
END_FUNCTION_BLOCK

PROGRAM PLC_PRG
VAR_INPUT
    i_bStart1, i_bStart2, i_bStopAll : BOOL;
END_VAR
VAR
    s_fbPump, s_fbFan : FB_Motor;    // two motors, each with its own memory
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_bStart1  : BOOL;
    t_bStart2  : BOOL;
    t_bStopAll : BOOL;
END_VAR

// Read the inputs
t_bStart1 := i_bStart1;
t_bStart2 := i_bStart2;
t_bStopAll := i_bStopAll;

s_fbPump(i_bStart := t_bStart1, i_bStop := t_bStopAll);
s_fbFan(i_bStart := t_bStart2, i_bStop := t_bStopAll);
END_PROGRAM
```

- `VAR_INPUT` (`i_`): values that come in. `VAR_OUTPUT` (`q_`): results. `VAR` (`s_`): the memory inside. `VAR_TEMP` (`t_`): values that are needed only during this call.
- The block reads its inputs first and writes each output once at the end. In between it works only with `s_` and `t_` variables. [Names, inputs and outputs](https://github.com/basseldaou/plc-notebook/wiki/Names-inputs-and-outputs) tells you why.
- `VAR_IN_OUT` (`iq_`) hands over a variable that the block may change directly.

## Build on an existing block

You need a block that can do the same as another one and a little more? Do not copy it. Write `EXTENDS`, and the new block has everything that the old one has:

```pascal
FUNCTION_BLOCK FB_Motor
VAR_INPUT
    i_bStart : BOOL;
    i_bStop  : BOOL;
END_VAR
VAR_OUTPUT
    q_bRun : BOOL;
END_VAR
VAR
    s_bRun : BOOL;
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_bStart : BOOL;
    t_bStop  : BOOL;
END_VAR

// Read the inputs
t_bStart := i_bStart;
t_bStop := i_bStop;

s_bRun := (t_bStart OR s_bRun) AND NOT t_bStop;

// Write the outputs
q_bRun := s_bRun;
END_FUNCTION_BLOCK

FUNCTION_BLOCK FB_CountedMotor EXTENDS FB_Motor
VAR_OUTPUT
    q_nStarts : DINT;
END_VAR
VAR
    s_fbStarted : R_TRIG;
    s_nStarts   : DINT;
END_VAR

SUPER^();                      // everything that FB_Motor does
s_fbStarted(CLK := s_bRun);    // s_bRun comes from FB_Motor
IF s_fbStarted.Q THEN
    s_nStarts := s_nStarts + 1;
END_IF

// Write the outputs
q_nStarts := s_nStarts;
END_FUNCTION_BLOCK

PROGRAM PLC_PRG
VAR_INPUT
    i_bStart, i_bStop : BOOL;
END_VAR
VAR
    s_fbPump : FB_CountedMotor;
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_bStart : BOOL;
    t_bStop  : BOOL;
END_VAR

// Read the inputs
t_bStart := i_bStart;
t_bStop := i_bStop;

s_fbPump(i_bStart := t_bStart, i_bStop := t_bStop);
END_PROGRAM
```

- `SUPER^();` runs the code of the old block. Without this line it does not run.
- A [method](#interfaces-methods-and-properties) of the old block can be replaced: write one with the same name, inputs and type. `SUPER^.Name()` still calls the old one, `THIS^.Name()` the one of this block.
- The new block can also use all variables of the old one. Do not declare a variable with the same name again. Only a `VAR_TEMP` may have the same name: then the new block works with its own.
- A block can extend only one other block.
- `FUNCTION_BLOCK ABSTRACT` is only a pattern for other blocks. `FUNCTION_BLOCK FINAL` cannot be extended.
- The ready-made blocks such as `TON` cannot be extended. Declare them as a variable.

## Write your own function

A **function** has no memory. It calculates one result from its inputs:

```pascal
FUNCTION F_Percent : REAL
VAR_INPUT
    i_fValue, i_fLow, i_fHigh : REAL;
END_VAR
VAR
    t_fResult : REAL;
END_VAR

IF i_fHigh > i_fLow THEN
    t_fResult := LIMIT(0.0, (i_fValue - i_fLow) / (i_fHigh - i_fLow) * 100.0, 100.0);
ELSE
    t_fResult := 0.0;
END_IF

F_Percent := t_fResult;
END_FUNCTION

PROGRAM PLC_PRG
VAR_INPUT
    i_fPressure : REAL := 4.0;    // bar
END_VAR
VAR_OUTPUT
    q_fPercent : REAL;
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_fPressure : REAL;
END_VAR

// Read the inputs
t_fPressure := i_fPressure;

// Write the outputs
q_fPercent := F_Percent(i_fValue := t_fPressure, i_fLow := 0.0, i_fHigh := 10.0);
END_PROGRAM
```

The result is the value that you give to the name of the function. Because a function forgets everything, its own variables stand under `VAR` and still begin with `t_`.

## Interfaces, methods and properties

For larger programs. An **interface** says what a block must be able to do. The program then works with any block that offers it, for example with two kinds of drive. The example [Interfaces](https://basseldaou.github.io/plc-notebook/#interfaces) shows this step by step.

```pascal
INTERFACE I_Drive
    METHOD Start : BOOL
    END_METHOD
    PROPERTY fSpeed : REAL
        GET
        END_GET
    END_PROPERTY
END_INTERFACE

FUNCTION_BLOCK FB_Fan IMPLEMENTS I_Drive
VAR
    s_bOn : BOOL;
END_VAR

METHOD Start : BOOL
    s_bOn := TRUE;
    Start := TRUE;
END_METHOD

PROPERTY fSpeed : REAL
GET
    fSpeed := SEL(s_bOn, 0.0, 50.0);
END_GET
END_PROPERTY
END_FUNCTION_BLOCK

PROGRAM PLC_PRG
VAR_INPUT
    i_bGo : BOOL;
END_VAR
VAR_OUTPUT
    q_bOk    : BOOL;
    q_fSpeed : REAL;
END_VAR
VAR
    s_fbFan   : FB_Fan;
    s_ipDrive : I_Drive;

    // Values of the outputs, kept until the next cycle
    s_bOk     : BOOL;
END_VAR
VAR_TEMP
    // Local copies of the inputs
    t_bGo : BOOL;
END_VAR

// Read the inputs
t_bGo := i_bGo;

s_ipDrive := s_fbFan;
IF t_bGo THEN
    s_bOk := s_ipDrive.Start();
END_IF

// Write the outputs
q_bOk := s_bOk;
q_fSpeed := s_ipDrive.fSpeed;
END_PROGRAM
```

- A **method** is an action of a block, a **property** is a value that can be read or written.
- A variable of the type of an interface must refer to a block before you use it. Test with `s_ipDrive <> 0`.

---
Back: [Names, inputs and outputs](https://github.com/basseldaou/plc-notebook/wiki/Names-inputs-and-outputs) · Next: [List of functions](https://github.com/basseldaou/plc-notebook/wiki/List-of-functions)
