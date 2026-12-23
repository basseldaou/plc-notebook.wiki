All built-in functions, with an example for each.

A function gives back one value. You can use it wherever a value is needed: `Level := LIMIT(0.0, Level, 100.0);`

## Selection

| Function | Result | Example |
|---|---|---|
| `LIMIT(Min, Value, Max)` | Keeps Value between Min and Max. | `r := LIMIT(0.0, r, 100.0);` |
| `MIN(A, B)` | The smallest value. | `r := MIN(r, 100.0);` |
| `MAX(A, B)` | The largest value. | `r := MAX(r, 0.0);` |
| `SEL(G, A, B)` | A if G is FALSE, B if G is TRUE. | `r := SEL(b, 50.0, 200.0);` |
| `MUX(K, A, B, C)` | Chooses by number: K = 0 gives A, K = 1 gives B. | `r := MUX(i, 10.0, 20.0, 30.0);` |

## Mathematics

| Function | Result | Example |
|---|---|---|
| `ABS(X)` | Value without sign. | `r := ABS(r);` |
| `SQRT(X)` | Square root. | `r := SQRT(2.0);` |
| `EXPT(X, Y)` | X to the power of Y. | `r := EXPT(2.0, 8.0);` |
| `EXP(X)` | e to the power of X. | `r := EXP(1.0);` |
| `LN(X)` | Natural logarithm. | `r := LN(10.0);` |
| `LOG(X)` | Logarithm to base 10. | `r := LOG(1000.0);` |
| `SIN(X)` | Sine of an angle in radians. | `r := SIN(0.5);` |
| `COS(X)` | Cosine of an angle in radians. | `r := COS(0.5);` |
| `TAN(X)` | Tangent of an angle in radians. | `r := TAN(0.5);` |
| `ASIN(X)` | Angle in radians whose sine is X. | `r := ASIN(0.5);` |
| `ACOS(X)` | Angle in radians whose cosine is X. | `r := ACOS(0.5);` |
| `ATAN(X)` | Angle in radians whose tangent is X. | `r := ATAN(1.0);` |
| `ATAN2(Y, X)` | Angle in radians of the point X, Y, in all four quadrants. | `r := ATAN2(1.0, -1.0);` |

Angles are in radians: 180° is 3.14159.

## Rounding and conversion

| Function | Result | Example |
|---|---|---|
| `TRUNC(X)` | Cuts off the decimals. | `i := TRUNC(3.7);` |
| `FLOOR(X)` | Next whole number below. | `i := FLOOR(3.7);` |
| `CEIL(X)` | Next whole number above. | `i := CEIL(3.2);` |
| `INT_TO_REAL(X)` | Changes the data type. The same works for other types, for example REAL_TO_INT, BOOL_TO_INT, TIME_TO_DINT (in ms) or INT_TO_STRING. | `r := INT_TO_REAL(i);` |

`REAL_TO_INT` rounds to the nearest number, `TRUNC` cuts off.

## Bits

| Function | Result | Example |
|---|---|---|
| `SHL(X, N)` | Shifts the bits N places to the left. | `w := SHL(w, 1);` |
| `SHR(X, N)` | Shifts the bits N places to the right. | `w := SHR(w, 1);` |

## Text

| Function | Result | Example |
|---|---|---|
| `LEN(S)` | Number of characters. | `i := LEN(s);` |
| `CONCAT(A, B)` | Joins two texts. | `s := CONCAT('Part ', INT_TO_STRING(i));` |
| `LEFT(S, N)` | The first N characters. | `s := LEFT(s, 3);` |
| `RIGHT(S, N)` | The last N characters. | `s := RIGHT(s, 3);` |
| `MID(S, N, P)` | N characters from place P on. The first place is 1. | `s := MID(s, 2, 4);` |
| `FIND(S, T)` | Place of T in S, or 0 if it is not there. | `i := FIND(s, 'OK');` |

## Time

| Function | Result | Example |
|---|---|---|
| `TIME()` | Time since the PLC started. | `t := TIME();` |

---
Back: [Timers, counters and more](https://github.com/basseldaou/plc-notebook/wiki/Timers-counters-and-more) · Next: [Commands in a cell](https://github.com/basseldaou/plc-notebook/wiki/Commands-in-a-cell)
