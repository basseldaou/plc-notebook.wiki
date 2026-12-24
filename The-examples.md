What each tab shows, how to operate it, and what you can learn from it.

## Basics

| Example | What it shows | Try this |
|---|---|---|
| [Motor](https://basseldaou.github.io/plc-notebook/#motor) | Start, stop and a speed that follows slowly | Change `0.02` in the program to `0.2`: the motor follows faster |
| [Try it yourself](https://basseldaou.github.io/plc-notebook/#try-it-yourself) | A staircase light, and room for your own code | Change the time |
| [Conveyor](https://basseldaou.github.io/plc-notebook/#conveyor) | A belt fills a box: latch, delay and counter | Let 5 instead of 3 bottles fill the box |
| [Operator](https://basseldaou.github.io/plc-notebook/#operator) | A second screen for the conveyor | Start the belt here and watch it there |
| [Interfaces](https://basseldaou.github.io/plc-notebook/#interfaces) | One program works with two kinds of drive | Enter 60 Hz with both drives |

## Motion

| Example | What it shows | Try this |
|---|---|---|
| [One axis](https://basseldaou.github.io/plc-notebook/#one-axis) | Reference, jog, positions, saved places, errors | Teach P1, move away, and go back to P1 |
| [Two axes in sync](https://basseldaou.github.io/plc-notebook/#two-axes-in-sync) | Two drives move one gantry | **Power**, **Home**, **Couple**, **Start** |
| [Blending](https://basseldaou.github.io/plc-notebook/#blending) | Two moves with and without a stop between them | Compare `mcBuffered` with `mcBlendingHigh` |
| [Gear and cam](https://basseldaou.github.io/plc-notebook/#gear-and-cam) | Axes follow each other | Switch on **Turn shaft** and couple the others |
| [Pick and place](https://basseldaou.github.io/plc-notebook/#pick-and-place) | Two axes and a gripper pack a box | Switch **Parts arrive** off: the gripper waits |

## Plants and networks

| Example | What it shows | Try this |
|---|---|---|
| [Shampoo plant](https://basseldaou.github.io/plc-notebook/#shampoo-plant) | A mixing plant with recipes | Make your own recipe with **New…** |
| [AI Data Center](https://basseldaou.github.io/plc-notebook/#ai-data-center) | Cooling and power of AI computers, see [its own page](https://github.com/basseldaou/plc-notebook/wiki/AI-Data-Center) | Let a pump fail, then the grid |
| [PROFINET](https://basseldaou.github.io/plc-notebook/#profinet) | Filler and capper | Unplug the cable while it runs |
| [EtherCAT](https://basseldaou.github.io/plc-notebook/#ethercat) | Winder with two drives | Unplug the first drive, then the second one |
| [CANopen](https://basseldaou.github.io/plc-notebook/#canopen) | Pump and tank on one bus | Unplug the tank while the pump runs |
| [Modbus TCP](https://basseldaou.github.io/plc-notebook/#modbus-tcp) | Solar power, battery and house | Set **Sun** to 0 |

The tabs whose names end in **PLC** are the partners in these networks. They start by themselves.

## Practice tasks

Write the solution yourself first. Use [Try it yourself](https://basseldaou.github.io/plc-notebook/#try-it-yourself) for it.

### 1. Two-hand control

A press may close only while **both** buttons are pressed.

<details><summary>Show a solution</summary>

```pascal
PROGRAM PLC_PRG
VAR
    Left, Right : BOOL;
    Press       : BOOL;
END_VAR

Press := Left AND Right;
END_PROGRAM
```

A real two-hand control also checks that both buttons are pressed at nearly the same time. Can you add this with a timer?

</details>

### 2. Traffic light

Red 4 s, green 4 s, yellow 1 s, and again from the beginning.

<details><summary>Show a solution</summary>

```pascal
TYPE E_Light : (Red, Green, Yellow); END_TYPE

PROGRAM PLC_PRG
VAR
    Light  : E_Light;
    phase  : TON;
    Length : TIME;
    RedLamp, YellowLamp, GreenLamp : BOOL;
END_VAR

CASE Light OF
    E_Light.Red, E_Light.Green: Length := T#4s;
    E_Light.Yellow:             Length := T#1s;
END_CASE

phase(IN := NOT phase.Q, PT := Length);
IF phase.Q THEN
    CASE Light OF
        E_Light.Red:    Light := E_Light.Green;
        E_Light.Green:  Light := E_Light.Yellow;
        E_Light.Yellow: Light := E_Light.Red;
    END_CASE
END_IF

RedLamp := Light = E_Light.Red;
YellowLamp := Light = E_Light.Yellow;
GreenLamp := Light = E_Light.Green;
END_PROGRAM
```

```pascal
RUN;

DASHBOARD 'Traffic light'
  LAMP 'Red'    : RedLamp    (COLOR := RED);
  LAMP 'Yellow' : YellowLamp (COLOR := YELLOW);
  LAMP 'Green'  : GreenLamp  (COLOR := GREEN);
END_DASHBOARD
```

</details>

### 3. Car park

A car park has 20 places. Sensors at the entrance and at the exit report each car. Show the free places, and a red lamp when it is full.

<details><summary>Show a solution</summary>

```pascal
PROGRAM PLC_PRG
VAR
    CarIn, CarOut : BOOL;
    cars  : CTUD;
    Free  : INT;
    Full  : BOOL;
END_VAR
VAR CONSTANT
    Places : INT := 20;
END_VAR

cars(CU := CarIn AND NOT Full, CD := CarOut AND cars.CV > 0, RESET := FALSE, LOAD := FALSE, PV := Places);
Full := cars.QU;
Free := Places - cars.CV;
END_PROGRAM
```

```pascal
RUN;

DASHBOARD 'Car park'
  BUTTON 'Car drives in'  : CarIn;
  BUTTON 'Car drives out' : CarOut;
  VALUE  'Free places'    : Free;
  LAMP   'Full'           : Full (COLOR := RED);
END_DASHBOARD
```

</details>

### 4. Heating with two limits

Heat below 19 °C, stop above 21 °C. Simulate the room: it gets warmer with heating and colder without.

<details><summary>Show a solution</summary>

```pascal
PROGRAM PLC_PRG
VAR
    Room    : REAL := 15.0;     // °C
    Heating : BOOL;
END_VAR

IF Room < 19.0 THEN
    Heating := TRUE;
ELSIF Room > 21.0 THEN
    Heating := FALSE;
END_IF

// the simulated room
IF Heating THEN
    Room := Room + 0.01;
ELSE
    Room := Room - 0.005;
END_IF
END_PROGRAM
```

```pascal
RUN;

DASHBOARD 'Heating'
  LAMP  'Heating' : Heating (COLOR := RED);
  VALUE 'Room'    : Room (UNIT := '°C', DECIMALS := 1);
  TREND 'Temperature' : Room (SECONDS := 30, MIN := 14, MAX := 23);
END_DASHBOARD
```

</details>

---
Back: [Modbus TCP](https://github.com/basseldaou/plc-notebook/wiki/Modbus-TCP) · Next: [AI Data Center](https://github.com/basseldaou/plc-notebook/wiki/AI-Data-Center)
