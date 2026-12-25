All built-in functions, with an example for each.

A function gives back one value. You can use it wherever a value is needed: `s_fLevel := LIMIT(0.0, s_fLevel, 100.0);`

## Selection

| Function | Result | Example |
|---|---|---|
| `LIMIT(MN, IN, MX)` | Keeps IN between MN and MX. | `s_fValue := LIMIT(0.0, s_fValue, 100.0);` |
| `MIN(IN1, IN2)` | The smallest value. | `s_fValue := MIN(s_fValue, 100.0);` |
| `MAX(IN1, IN2)` | The largest value. | `s_fValue := MAX(s_fValue, 0.0);` |
| `SEL(G, IN0, IN1)` | IN0 if G is FALSE, IN1 if G is TRUE. | `s_fValue := SEL(s_bOn, 50.0, 200.0);` |
| `MUX(K, IN0, IN1, IN2)` | Chooses by number: K = 0 gives IN0, K = 1 gives IN1. | `s_fValue := MUX(s_nNumber, 10.0, 20.0, 30.0);` |
| `MOVE(IN)` | The same value again. Needed in graphical languages, here you can also write :=. | `s_fValue := MOVE(s_fValue);` |

## Mathematics

| Function | Result | Example |
|---|---|---|
| `ABS(IN)` | Value without sign. | `s_fValue := ABS(s_fValue);` |
| `SQRT(IN)` | Square root. | `s_fValue := SQRT(2.0);` |
| `EXPT(IN1, IN2)` | IN1 to the power of IN2. | `s_fValue := EXPT(2.0, 8.0);` |
| `EXP(IN)` | e to the power of IN. | `s_fValue := EXP(1.0);` |
| `LN(IN)` | Natural logarithm. | `s_fValue := LN(10.0);` |
| `LOG(IN)` | Logarithm to base 10. | `s_fValue := LOG(1000.0);` |
| `SIN(IN)` | Sine of an angle in radians. | `s_fValue := SIN(0.5);` |
| `COS(IN)` | Cosine of an angle in radians. | `s_fValue := COS(0.5);` |
| `TAN(IN)` | Tangent of an angle in radians. | `s_fValue := TAN(0.5);` |
| `ASIN(IN)` | Angle in radians whose sine is IN. | `s_fValue := ASIN(0.5);` |
| `ACOS(IN)` | Angle in radians whose cosine is IN. | `s_fValue := ACOS(0.5);` |
| `ATAN(IN)` | Angle in radians whose tangent is IN. | `s_fValue := ATAN(1.0);` |
| `ATAN2(Y, X)` | Angle in radians of the point X, Y, in all four quadrants. | `s_fValue := ATAN2(1.0, -1.0);` |

Angles are in radians: 180° is 3.14159.

## Rounding and conversion

| Function | Result | Example |
|---|---|---|
| `TRUNC(IN)` | Cuts off the decimals. | `s_nNumber := TRUNC(3.7);` |
| `FLOOR(IN)` | Next whole number below. | `s_nNumber := FLOOR(3.7);` |
| `CEIL(IN)` | Next whole number above. | `s_nNumber := CEIL(3.2);` |
| `INT_TO_REAL(IN)` | Changes the data type. The same works for other types, for example REAL_TO_INT, BOOL_TO_INT, TIME_TO_DINT (in ms), INT_TO_STRING or UINT_TO_BCD_WORD. | `s_fValue := INT_TO_REAL(s_nNumber);` |

`REAL_TO_INT` rounds to the nearest number, `TRUNC` cuts off.

## Bits

| Function | Result | Example |
|---|---|---|
| `SHL(IN, N)` | Shifts the bits N places to the left. | `s_nBits := SHL(s_nBits, 1);` |
| `SHR(IN, N)` | Shifts the bits N places to the right. | `s_nBits := SHR(s_nBits, 1);` |
| `ROL(IN, N)` | Turns the bits N places to the left. What falls out comes in on the right. | `s_nBits := ROL(s_nBits, 1);` |
| `ROR(IN, N)` | Turns the bits N places to the right. What falls out comes in on the left. | `s_nBits := ROR(s_nBits, 1);` |

## Text

| Function | Result | Example |
|---|---|---|
| `LEN(IN)` | Number of characters. | `s_nNumber := LEN(s_sText);` |
| `CONCAT(IN1, IN2)` | Joins texts. | `s_sText := CONCAT('Part ', INT_TO_STRING(s_nNumber));` |
| `LEFT(IN, L)` | The first L characters. | `s_sText := LEFT(s_sText, 3);` |
| `RIGHT(IN, L)` | The last L characters. | `s_sText := RIGHT(s_sText, 3);` |
| `MID(IN, L, P)` | L characters from place P on. The first place is 1. | `s_sText := MID(s_sText, 2, 4);` |
| `FIND(IN1, IN2)` | Place of IN2 in IN1, or 0 if it is not there. | `s_nNumber := FIND(s_sText, 'OK');` |
| `INSERT(IN1, IN2, P)` | Puts IN2 into IN1, behind place P. | `s_sText := INSERT('Pump on', ' 1', 4);` |
| `DELETE(IN, L, P)` | Takes L characters out, from place P on. | `s_sText := DELETE('Pump 1 on', 2, 5);` |
| `REPLACE(IN1, IN2, L, P)` | Puts IN2 in place of L characters of IN1, from place P on. | `s_sText := REPLACE('Pump on', 'off', 2, 6);` |

## Time

| Function | Result | Example |
|---|---|---|
| `TIME()` | Time since the PLC started. | `s_tNow := TIME();` |
| `CONCAT_DATE_TOD(IN1, IN2)` | Joins a date and a time of day. | `s_dtNow := CONCAT_DATE_TOD(D#2026-03-01, TOD#06:30:00);` |

---
Back: [Timers, counters and more](https://github.com/basseldaou/plc-notebook/wiki/Timers-counters-and-more) · Next: [Commands in a cell](https://github.com/basseldaou/plc-notebook/wiki/Commands-in-a-cell)
