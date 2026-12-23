The ready-made standard blocks, and how to write your own.

## How to use a block

A **function block** is a part with a memory, such as a timer. You need three steps:

```pascal
PROGRAM PLC_PRG
VAR
    StartBtn : BOOL;
    Motor    : BOOL;
    delay    : TON;                          // 1. declare it: this is one timer
END_VAR

delay(IN := StartBtn, PT := T#3s);           // 2. call it in every cycle
Motor := delay.Q;                            // 3. read its output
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
VAR
    start : BOOL;
    motor : BOOL;
    delay : TON;
END_VAR

delay(IN := start, PT := T#3s);
motor := delay.Q;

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
VAR
    door : BOOL;
    light : BOOL;
    after : TOF;
END_VAR

after(IN := door, PT := T#30s);
light := after.Q;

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
VAR
    button : BOOL;
    horn : BOOL;
    pulse : TP;
END_VAR

pulse(IN := button, PT := T#1s);
horn := pulse.Q;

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
VAR
    fault : BOOL;
    lamp : BOOL;
    flash : BLINK;
END_VAR

flash(ENABLE := fault, TIMELOW := T#500ms, TIMEHIGH := T#500ms);
lamp := flash.OUT AND fault;

END_PROGRAM
```


## Counters

### CTU

Counts up by 1 at every rising edge of CU. Q is TRUE while CV is at or above PV.

| Name | | Type | Meaning |
|---|---|---|---|
| `CU` | input | `BOOL` | Rising edge counts up |
| `RESET` | input | `BOOL` | Sets the counter to 0 |
| `PV` | input | `INT` | Limit or start value |
| `Q` | output | `BOOL` | TRUE while CV is at or above PV |
| `CV` | output | `INT` | Count |

```pascal
PROGRAM PLC_PRG
VAR
    part : BOOL;
    clear : BOOL;
    full : BOOL;
    parts : CTU;
END_VAR

parts(CU := part, RESET := clear, PV := 10);
full := parts.Q;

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
VAR
    taken : BOOL;
    refill : BOOL;
    empty : BOOL;
    stock : CTD;
END_VAR

stock(CD := taken, LOAD := refill, PV := 20);
empty := stock.Q;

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
VAR
    entry : BOOL;
    leave : BOOL;
    clear : BOOL;
    full : BOOL;
    cars : CTUD;
END_VAR

cars(CU := entry, CD := leave, RESET := clear, LOAD := FALSE, PV := 50);
full := cars.QU;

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
VAR
    button : BOOL;
    presses : INT;
    edge : R_TRIG;
END_VAR

edge(CLK := button);
IF edge.Q THEN
    presses := presses + 1;
END_IF;

END_PROGRAM
```

### F_TRIG

Falling edge. Q is TRUE for one cycle when CLK changes from TRUE to FALSE.

| Name | | Type | Meaning |
|---|---|---|---|
| `CLK` | input | `BOOL` | Signal to watch |
| `Q` | output | `BOOL` | TRUE for one cycle |

```pascal
PROGRAM PLC_PRG
VAR
    sensor : BOOL;
    passed : INT;
    edge : F_TRIG;
END_VAR

edge(CLK := sensor);
IF edge.Q THEN
    passed := passed + 1;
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
VAR
    level : BOOL;
    ack : BOOL;
    alarm : BOOL;
    memory : SR;
END_VAR

memory(SET1 := level, RESET := ack);
alarm := memory.Q1;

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
VAR
    start : BOOL;
    stop : BOOL;
    motor : BOOL;
    memory : RS;
END_VAR

memory(SET := start, RESET1 := stop);
motor := memory.Q1;

END_PROGRAM
```


## Write your own function block

If you need the same thing several times, write it once. This block switches a motor and counts how often it was started:

```pascal
FUNCTION_BLOCK FB_Motor
VAR_INPUT
    Start : BOOL;
    Stop  : BOOL;
END_VAR
VAR_OUTPUT
    Run    : BOOL;
    Starts : DINT;
END_VAR
VAR
    started : R_TRIG;
END_VAR

Run := (Start OR Run) AND NOT Stop;
started(CLK := Run);
IF started.Q THEN
    Starts := Starts + 1;
END_IF
END_FUNCTION_BLOCK

PROGRAM PLC_PRG
VAR
    Start1, Start2, StopAll : BOOL;
    pump, fan : FB_Motor;                    // two motors, each with its own memory
END_VAR

pump(Start := Start1, Stop := StopAll);
fan(Start := Start2, Stop := StopAll);
END_PROGRAM
```

- `VAR_INPUT`: values that come in. `VAR_OUTPUT`: results. `VAR`: the memory inside.
- `VAR_IN_OUT` hands over a variable that the block may change directly.

## Write your own function

A **function** has no memory. It calculates one result from its inputs:

```pascal
FUNCTION F_Percent : REAL
VAR_INPUT
    Value, Low, High : REAL;
END_VAR

IF High > Low THEN
    F_Percent := LIMIT(0.0, (Value - Low) / (High - Low) * 100.0, 100.0);
ELSE
    F_Percent := 0.0;
END_IF
END_FUNCTION

PROGRAM PLC_PRG
VAR
    Pressure : REAL := 4.0;                  // bar
    Percent  : REAL;
END_VAR

Percent := F_Percent(Value := Pressure, Low := 0.0, High := 10.0);
END_PROGRAM
```

The result is the value that you give to the name of the function.

## Interfaces, methods and properties

For larger programs. An **interface** says what a block must be able to do. The program then works with any block that offers it, for example with two kinds of drive. The example [Interfaces](https://basseldaou.github.io/plc-notebook/#interfaces) shows this step by step.

```pascal
INTERFACE I_Drive
    METHOD Start : BOOL
    END_METHOD
    PROPERTY Speed : REAL
        GET
        END_GET
    END_PROPERTY
END_INTERFACE

FUNCTION_BLOCK FB_Fan IMPLEMENTS I_Drive
VAR
    on : BOOL;
END_VAR

METHOD Start : BOOL
    on := TRUE;
    Start := TRUE;
END_METHOD

PROPERTY Speed : REAL
GET
    Speed := SEL(on, 0.0, 50.0);
END_GET
END_PROPERTY
END_FUNCTION_BLOCK

PROGRAM PLC_PRG
VAR
    fan   : FB_Fan;
    drive : I_Drive;
    Go    : BOOL;
    Ok    : BOOL;
    Speed : REAL;
END_VAR

drive := fan;
IF Go THEN
    Ok := drive.Start();
END_IF
Speed := drive.Speed;
END_PROGRAM
```

- A **method** is an action of a block, a **property** is a value that can be read or written.
- A variable of the type of an interface must refer to a block before you use it. Test with `drive <> 0`.

---
Back: [Structured Text](https://github.com/basseldaou/plc-notebook/wiki/Structured-Text) · Next: [List of functions](https://github.com/basseldaou/plc-notebook/wiki/List-of-functions)
