Start and stop the PLC, write values, and test cycle by cycle.

A cell holds either parts of the program or commands. Commands take effect at once.

| Command | What it does |
|---|---|
| `RUN;` | Starts the PLC |
| `STOP;` | Stops it. The values stay |
| `RESET;` | Initial values, then STOP |
| `STEP 10;` | Runs exactly 10 cycles. Only in STOP |
| `Speed := 50.0;` | Writes a value into a variable |
| `SHOW Motor, Speed;` | Prints values. Without names: all variables |
| `CONNECT;` | Opens a table with all variables, see [Watch signals](https://github.com/basseldaou/plc-notebook/wiki/Watch-signals#the-table-of-all-variables) |
| `TRACE Motor, Speed;` | Opens the [signal viewer](https://github.com/basseldaou/plc-notebook/wiki/Watch-signals#signal-viewer) |
| `LOAD Shampoo_500ml;` | Loads a [recipe](https://github.com/basseldaou/plc-notebook/wiki/Recipes) |
| `CAPTURE Line;` | Opens the [telegram viewer](https://github.com/basseldaou/plc-notebook/wiki/Networks#telegram-viewer) of a network |
| `DASHBOARD … END_DASHBOARD` | Shows an [operator screen](https://github.com/basseldaou/plc-notebook/wiki/Build-a-dashboard) |

Several commands may stand in one cell. They run from top to bottom. Values written directly after each other reach the program in the same cycle.

## Test a program cycle by cycle

With `STEP` you test a program exactly, without having to be quick. A program with a delay of 3 seconds:

```pascal
PROGRAM PLC_PRG
VAR
    StartBtn : BOOL;
    Motor    : BOOL;
    delay    : TON;
END_VAR

delay(IN := StartBtn, PT := T#3s);
Motor := delay.Q;
END_PROGRAM
```

Now the test, in a second cell:

```pascal
STOP;
RESET;
StartBtn := TRUE;
STEP 300;
SHOW Motor, delay.ET;
STEP 1;
SHOW Motor, delay.ET;
```

One cycle takes 10 ms, so 300 cycles are just under the 3 seconds: the timer begins to count in the first cycle. After one more cycle the motor runs. The result is the same every time.

Add `TRACE StartBtn, delay.ET, Motor;` to see the test as a diagram.

## Connect to another PLC

`CONNECT Line1;` connects the tab to the PLC with this name. After that, all commands and dashboards of this tab work with it. The example [Operator](https://basseldaou.github.io/plc-notebook/#operator) uses it: it is a second screen for the conveyor.

---
Back: [List of functions](https://github.com/basseldaou/plc-notebook/wiki/List-of-functions) · Next: [Build a dashboard](https://github.com/basseldaou/plc-notebook/wiki/Build-a-dashboard)
