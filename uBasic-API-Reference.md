# uBasic API Reference

Every statement, function and constant in uBasic, with a runnable example for
each. Case-insensitive throughout — `PRINT`, `print` and `Print` are the same.

Every example on this page is compiled and run by CI, so none of them are
guesses.

**Contents**

- [Quick start](#quick-start)
- [Program structure](#program-structure)
- [Types and variables](#types-and-variables)
- [Operators](#operators)
- [Control flow](#control-flow)
- [Procedures](#procedures)
- [Graphics](#graphics)
- [Text output](#text-output)
- [Sound](#sound)
- [Input](#input)
- [Math functions](#math-functions)
- [String functions](#string-functions)
- [System functions](#system-functions)
- [Constants](#constants)
- [Differences from QBasic](#differences-from-qbasic)
- [Error messages](#error-messages)

---

## Quick start

A complete program. Draws a circle that slides back and forth, forever:

```basic
SCREEN 320, 200
DIM t%
DO
  CLS 1
  CIRCLE (160 + CINT(SIN(t% / 12.0) * 90), 100), 20, 14, F
  LOCATE 0, 0
  PRINT "hello from uBasic"
  t% = t% + 1
  WAIT
LOOP
```

`WAIT` is the key idea: it suspends the program and resumes it on the same
line next frame. A whole game is one `DO … WAIT … LOOP`.

---

## Program structure

Statements run top to bottom. `SUB` and `FUNCTION` definitions are skipped on
the way past and only run when called, so they can go anywhere — conventionally
after `END`.

| Syntax | Meaning |
|--------|---------|
| `'` *text* | Comment to end of line |
| `REM` *text* | Comment to end of line |
| `_` at end of line | Continue the statement on the next line |
| `:` | Separate two statements on one line |
| `END` | Stop the program |
| `WAIT` | Suspend until the next frame |

```basic
SCREEN 320, 200
CLS 0            ' this is a comment
REM so is this
DIM a%, b%
a% = 1 : b% = 2                 ' two statements, one line
PRINT "sum ="; _
      a% + b%                   ' one statement, two lines
END
```

---

## Types and variables

Three types, fixed at compile time by the **sigil** on the name:

| Sigil | Type | Range | Default |
|-------|------|-------|---------|
| `%` | INTEGER | 32-bit signed | `0` |
| `!` | SINGLE | 32-bit float | `0.0` |
| `$` | STRING | — | `""` |
| *none* | SINGLE | same as `!` | `0.0` |

`count%` and `count!` are **two different variables**. A name with no sigil
means SINGLE, so `x` and `x!` are the same variable.

### DIM

```basic
SCREEN 320, 200
DIM i%, speed!, name$
DIM total AS SINGLE
DIM hits AS INTEGER
PRINT i%; speed!; name$; total; hits
END
```

Declaring is optional — an undeclared name springs into existence with its zero
value, as in QBasic. `DIM` exists to be explicit and to use the `AS` form.

### DIM SHARED

Inside a `SUB` or `FUNCTION`, a bare name is **local**. `DIM SHARED` at module
level makes it visible everywhere:

```basic
SCREEN 320, 200
DIM SHARED score%
score% = 0
AddPoints 10
AddPoints 5
PRINT "score ="; score%
END

SUB AddPoints(n%)
  score% = score% + n%
END SUB
```

### Arrays

`DIM name(upper)` or `DIM name(upper1, upper2)`. Indices run `0` to `upper`
**inclusive**, so `DIM g%(4)` has five elements. Bounds must be compile-time
constants.

```basic
SCREEN 320, 200
DIM scores%(4)
DIM grid%(3, 3)
DIM i%, j%

FOR i% = 0 TO 4
  scores%(i%) = i% * 10
NEXT i%

FOR i% = 0 TO 3
  FOR j% = 0 TO 3
    grid%(i%, j%) = i% * j%
  NEXT j%
NEXT i%

PRINT scores%(4); grid%(3, 3)
END
```

Arrays are global, fixed-size, 1-D or 2-D. No `REDIM`, no local arrays.

### CONST

```basic
SCREEN 320, 200
CONST WIDTH% = 320, TITLE$ = "uBasic"
CONST GRAVITY! = 9.81
PRINT TITLE$; WIDTH%; GRAVITY!
END
```

Constants take literal values only, and can be used as array bounds:

```basic
SCREEN 320, 200
CONST N% = 7
DIM items%(N%)
items%(N%) = 42
PRINT items%(7)
END
```

### LET

Optional, and purely decorative:

```basic
SCREEN 320, 200
DIM x%
LET x% = 5
x% = 6          ' identical
PRINT x%
END
```

---

## Operators

In precedence order, tightest first:

| Operator | Meaning | Result type |
|----------|---------|-------------|
| `^` | Power | SINGLE |
| `-` (unary) | Negate | same as operand |
| `*` `/` | Multiply, divide | `/` is **always** SINGLE |
| `\` | Integer divide | INTEGER |
| `MOD` | Remainder | INTEGER |
| `+` `-` | Add, subtract (`+` also joins strings) | |
| `=` `<>` `<` `<=` `>` `>=` | Comparison | INTEGER (`-1` / `0`) |
| `NOT` | Bitwise not | INTEGER |
| `AND` | Bitwise and | INTEGER |
| `OR` `XOR` | Bitwise or, xor | INTEGER |

```basic
SCREEN 320, 200
PRINT 2 + 3 * 4            ' 14, not 20
PRINT 3 ^ 4                ' 81
PRINT 7 / 2                ' 3.5  -- slash is always float
PRINT 7 \ 2                ' 3    -- integer divide
PRINT 17 MOD 5             ' 2
PRINT -7 \ 2               ' -3   -- truncates toward zero
PRINT -7 MOD 2             ' -1   -- sign follows the left operand
PRINT "ab" + "cd"          ' abcd
END
```

### Booleans are integers

True is `-1`, false is `0`. The logical operators are bitwise, which is why
`-1` was chosen — every bit set.

```basic
SCREEN 320, 200
PRINT (1 = 1)              ' -1
PRINT (1 = 2)              ' 0
PRINT NOT 0                ' -1
PRINT (1 = 1) AND (2 > 1)  ' -1
END
```

Because they are plain integers they work directly in `IF`, and any non-zero
value counts as true.

---

## Control flow

### IF … THEN

Single-line form. Everything after `THEN` on that line belongs to the `THEN`
clause, including statements after a `:`

```basic
SCREEN 320, 200
DIM x%, y%
x% = 5
IF x% > 3 THEN PRINT "big"
IF x% > 3 THEN y% = 1 : PRINT "both of these run"
IF x% > 99 THEN PRINT "no" ELSE PRINT "else branch"
END
```

Block form:

```basic
SCREEN 320, 200
DIM score%
score% = 75

IF score% >= 90 THEN
  PRINT "A"
ELSEIF score% >= 70 THEN
  PRINT "B"
ELSEIF score% >= 50 THEN
  PRINT "C"
ELSE
  PRINT "F"
END IF
END
```

### FOR … NEXT

```basic
SCREEN 320, 200
DIM i%

FOR i% = 1 TO 5
  PRINT i%;
NEXT i%
PRINT

FOR i% = 0 TO 10 STEP 2
  PRINT i%;
NEXT i%
PRINT

FOR i% = 10 TO 1 STEP -3        ' counts down: 10 7 4 1
  PRINT i%;
NEXT
PRINT
END
```

The variable name after `NEXT` is optional. A `STEP` of any sign works, and the
loop simply does not run if the range is empty.

### WHILE … WEND

Tests before each pass:

```basic
SCREEN 320, 200
DIM n%
n% = 1
WHILE n% < 100
  n% = n% * 2
WEND
PRINT n%                   ' 128
END
```

### DO … LOOP

Five forms. Test at the top, at the bottom, or not at all:

```basic
SCREEN 320, 200
DIM i%

i% = 0
DO                         ' bottom-tested: always runs at least once
  i% = i% + 1
LOOP WHILE i% < 5
PRINT i%;

i% = 0
DO UNTIL i% >= 5           ' top-tested
  i% = i% + 1
LOOP
PRINT i%;

i% = 0
DO WHILE i% < 5
  i% = i% + 1
LOOP
PRINT i%;

i% = 0
DO
  i% = i% + 1
LOOP UNTIL i% >= 5
PRINT i%;

i% = 0
DO                         ' infinite -- needs EXIT DO
  i% = i% + 1
  IF i% >= 5 THEN EXIT DO
LOOP
PRINT i%
END
```

### SELECT CASE

Matches on a value; `CASE` takes one or more comma-separated alternatives:

```basic
SCREEN 320, 200
DIM i%
FOR i% = 1 TO 6
  SELECT CASE i% MOD 3
    CASE 0
      PRINT "fizz";
    CASE 1, 2
      PRINT i%;
    CASE ELSE
      PRINT "?";
  END SELECT
NEXT i%
PRINT
END
```

Works on strings too:

```basic
SCREEN 320, 200
DIM cmd$
cmd$ = "north"
SELECT CASE cmd$
  CASE "north", "n"
    PRINT "going north"
  CASE "quit"
    PRINT "bye"
  CASE ELSE
    PRINT "unknown"
END SELECT
END
```

### EXIT

Leaves the nearest enclosing loop or the current procedure:

| Statement | Leaves |
|-----------|--------|
| `EXIT FOR` | the `FOR` loop |
| `EXIT WHILE` | the `WHILE` loop |
| `EXIT DO` | the `DO` loop |
| `EXIT SUB` | the current `SUB` |
| `EXIT FUNCTION` | the current `FUNCTION` |

```basic
SCREEN 320, 200
DIM i%
FOR i% = 1 TO 100
  IF i% * i% > 50 THEN EXIT FOR
NEXT i%
PRINT "first square over 50 is at"; i%
END
```

### GOTO and labels

A label is a name alone on a line followed by `:`. `GOTO` only jumps within the
same procedure.

```basic
SCREEN 320, 200
DIM i%
i% = 0
again:
i% = i% + 1
IF i% < 3 THEN GOTO again
PRINT i%
END
```

There is no `GOSUB` and there are no line numbers — use a `SUB`.

---

## Procedures

### SUB

No return value. Call it bare or with `CALL`:

```basic
SCREEN 320, 200
DrawBox 10, 10, 14
CALL DrawBox(50, 10, 12)
END

SUB DrawBox(x%, y%, c%)
  LINE (x%, y%)-(x% + 20, y% + 12), c%, B
END SUB
```

### FUNCTION

Returns a value. Assign to the function's own name to set it:

```basic
SCREEN 320, 200
PRINT Dist(0, 0, 3, 4)          ' 5
PRINT SumTo(10)                 ' 55
END

FUNCTION Dist!(ax!, ay!, bx!, by!)
  Dist! = SQR((ax! - bx!) ^ 2 + (ay! - by!) ^ 2)
END FUNCTION

FUNCTION SumTo%(n%)
  DIM s%, k%
  FOR k% = 1 TO n%
    s% = s% + k%
  NEXT k%
  SumTo% = s%
END FUNCTION
```

The sigil is optional at the call site when the name is unambiguous: `Dist(…)`
and `Dist!(…)` both work.

### Recursion

A mention of the function's own name **followed by `(`** is a recursive call;
on its own it is the result variable:

```basic
SCREEN 320, 200
PRINT Fib(10)                   ' 55
END

FUNCTION Fib%(n%)
  IF n% < 2 THEN Fib% = n% : EXIT FUNCTION
  Fib% = Fib(n% - 1) + Fib(n% - 2)
END FUNCTION
```

Arguments are passed **by value** — there is no `BYREF`. To return several
values, use `DIM SHARED`.

---

## Graphics

The screen is a palette-indexed framebuffer. Colours are `0`–`15`. Coordinates
are pixels with `(0, 0)` at the **top-left**. Everything clips silently:
drawing off-screen is a no-op, never an error.

### Default palette

| | | | |
|---|---|---|---|
| `0` black | `4` red | `8` dark grey | `12` bright red |
| `1` blue | `5` magenta | `9` bright blue | `13` bright magenta |
| `2` green | `6` brown | `10` bright green | `14` yellow |
| `3` cyan | `7` light grey | `11` bright cyan | `15` white |

### SCREEN

`SCREEN width, height` — resize the framebuffer. Call it once at the top.

```basic
SCREEN 320, 200
PRINT SCRW; SCRH
END
```

### CLS

`CLS` clears to the current background colour; `CLS n` clears to colour `n` and
makes it the new background. Also homes the text cursor.

```basic
SCREEN 320, 200
CLS 1                      ' whole screen blue
END
```

### PSET

`PSET (x, y), colour` — set one pixel.

```basic
SCREEN 320, 200
CLS 0
DIM x%
FOR x% = 0 TO 319
  PSET (x%, 100 + CINT(SIN(x% / 18.0) * 30)), 10
NEXT x%
END
```

### LINE

| Form | Draws |
|------|-------|
| `LINE (x1,y1)-(x2,y2), c` | a line |
| `LINE (x1,y1)-(x2,y2), c, B` | a box outline |
| `LINE (x1,y1)-(x2,y2), c, BF` | a filled box |

```basic
SCREEN 320, 200
CLS 0
LINE (10, 10)-(150, 90), 14          ' diagonal line
LINE (170, 10)-(300, 90), 12, B      ' outline
LINE (170, 110)-(300, 190), 2, BF    ' filled
END
```

### CIRCLE

`CIRCLE (x, y), radius, colour` — add `, F` to fill.

```basic
SCREEN 320, 200
CLS 0
CIRCLE (80, 100), 50, 15             ' outline
CIRCLE (220, 100), 50, 9, F          ' filled
END
```

### PAINT

`PAINT (x, y), colour` — flood fill from that point, replacing whatever colour
is there, stopping at any different colour.

```basic
SCREEN 320, 200
CLS 0
CIRCLE (160, 100), 60, 15
PAINT (160, 100), 4                  ' fill inside the outline
END
```

### PALETTE

`PALETTE index, r, g, b` — redefine a palette entry. Components are `0`–`255`.

```basic
SCREEN 320, 200
PALETTE 1, 255, 120, 0               ' colour 1 is now orange
CLS 1
END
```

---

## Text output

Characters come from a built-in 6×8 bitmap font, so a 320×200 screen is 53×25
characters. No font asset needed.

### LOCATE

`LOCATE row, column` — **0-based**, counted in characters. (QBasic's is
1-based; this is the one deliberate difference.)

```basic
SCREEN 320, 200
CLS 1
LOCATE 0, 0
PRINT "top-left"
LOCATE 5, 10
PRINT "row 5, column 10"
END
```

### COLOR

`COLOR fg` sets the text colour; `COLOR fg, bg` sets both.

```basic
SCREEN 320, 200
CLS 0
COLOR 14
PRINT "yellow on the current background"
COLOR 0, 15
PRINT "black on white"
END
```

### PRINT

| Separator | Effect |
|-----------|--------|
| `;` | No gap. A trailing `;` also suppresses the newline. |
| `,` | Jump to the next 14-column zone |
| *nothing* | `PRINT` alone prints a blank line |

```basic
SCREEN 320, 200
CLS 0
PRINT "a"; "b"; "c"             ' abc
PRINT "col1", "col2"            ' tabbed into zones
PRINT "no newline here";
PRINT " <- continues"
PRINT                           ' blank line
PRINT "score:"; 42
END
```

Numbers print QBasic-style: a leading space stands in for the sign of a
positive number, and every number is followed by a space. So `PRINT "x:"; 42`
gives `x: 42 `.

Printing past the bottom row scrolls the screen.

---

## Sound

One square-wave voice, as on a PC speaker.

### BEEP

A short 800 Hz blip. Blocks until it finishes.

```basic
SCREEN 320, 200
BEEP
PRINT "after the beep"
END
```

### SOUND

`SOUND frequency, duration` — frequency in Hz, duration in **ticks**, where one
second is about 18.2 ticks. Blocks until the note finishes.

```basic
SCREEN 320, 200
DIM f%
FOR f% = 220 TO 880 STEP 110
  SOUND f%, 3
NEXT f%
END
```

The classic QBasic delay idiom works — an inaudible tone used as a timer:

```basic
SCREEN 320, 200
PRINT "wait one second..."
SOUND 32000, 18.2               ' silent, blocks for 1 second
PRINT "done"
END
```

Anything above 20 kHz is generated as silence on purpose. Frequencies below
37 Hz are clamped rather than raising an error.

### PLAY

`PLAY "…"` plays an MML string.

| Command | Meaning |
|---------|---------|
| `A`–`G` | A note. Add `#` or `+` for sharp, `-` for flat |
| `N n` | Note by number, `0`–`84` (`0` is a rest) |
| `O n` | Set octave `0`–`6`. A in octave 4 is 440 Hz |
| `>` `<` | Octave up / down |
| `L n` | Default note length: `1`, `2`, `4`, `8`, `16`, `32`, `64` |
| `T n` | Tempo in quarter-notes per minute, `32`–`255` |
| `P n` / `R n` | Rest of length `n` |
| `.` | Dotted — extends by half. Stackable |
| `ML` `MN` `MS` | Legato / normal / staccato |
| `MB` `MF` | Background (returns at once) / foreground (blocks) |

```basic
SCREEN 320, 200
PLAY "T120 O4 L4 CDEFGAB>C"     ' a C major scale
END
```

A length can follow any note directly — `C4` is a quarter-note C, `A8.` a
dotted eighth:

```basic
SCREEN 320, 200
PLAY "T140 O4 L8 C4 D E F. G16 A B >C2"
END
```

Octave, tempo, length and articulation **persist** across `PLAY` calls, as in
QBasic. Unrecognised characters are skipped rather than faulting.

**`MB` is what you want for game music.** It queues the notes and returns
immediately, so the program keeps drawing:

```basic
SCREEN 320, 200
DIM t%
PLAY "MB T120 O4 L8 MS EEG>C<GE FFA>D<AF"
FOR t% = 0 TO 60
  CLS 1
  CIRCLE (160 + CINT(SIN(t% / 8.0) * 100), 100), 10, 14, F
  WAIT
NEXT t%
END
```

Within one `PLAY` call notes are sample-accurate. Between separate *blocking*
statements the program resumes on a frame boundary, so put a whole phrase in
one string rather than one note per statement.

---

## Input

A key code is the **ASCII code** of the key, plus `1`–`4` for the arrows. Use
`ASC("A")` rather than memorising numbers.

| Function | Returns |
|----------|---------|
| `KEY(code)` | `-1` while the key is held, else `0` |
| `KEYHIT(code)` | `-1` on the frame the key goes down, else `0` |
| `MOUSEX` | Mouse X in screen pixels |
| `MOUSEY` | Mouse Y in screen pixels |
| `MOUSEB(n)` | `-1` while button `n` is down (`0` left, `1` right, `2` middle) |

Named arrow constants: `KEY_LEFT%` `KEY_RIGHT%` `KEY_UP%` `KEY_DOWN%`, plus
`KEY_ESC%` `KEY_SPACE%` `KEY_ENTER%`.

```basic
SCREEN 320, 200
DIM x%, y%
x% = 160 : y% = 100
DO
  CLS 0
  IF KEY(KEY_LEFT%)  OR KEY(ASC("A")) THEN x% = x% - 2
  IF KEY(KEY_RIGHT%) OR KEY(ASC("D")) THEN x% = x% + 2
  IF KEY(KEY_UP%)    THEN y% = y% - 2
  IF KEY(KEY_DOWN%)  THEN y% = y% + 2
  IF KEYHIT(KEY_SPACE%) THEN BEEP
  CIRCLE (x%, y%), 6, 14, F
  IF MOUSEB(0) THEN PSET (MOUSEX, MOUSEY), 15
  IF KEY(KEY_ESC%) THEN EXIT DO
  WAIT
LOOP
END
```

Use `KEY` for movement and `KEYHIT` for one-shot actions like firing — `KEY`
would fire every frame the button is held.

> In Unity these need the legacy Input Manager. Set *Project Settings → Player
> → Active Input Handling* to **Both**.

---

## Math functions

| Function | Returns |
|----------|---------|
| `ABS(x)` | Absolute value |
| `SGN(x)` | `-1`, `0` or `1` by sign |
| `INT(x)` | Largest integer ≤ x (floor), as SINGLE |
| `CINT(x)` | Nearest integer, halves away from zero, as INTEGER |
| `CSNG(x)` | Value as SINGLE |
| `SQR(x)` | Square root. Returns `0` for negative input |
| `SIN(x)` `COS(x)` `TAN(x)` | Trig, in **radians** |
| `ATN(x)` | Arctangent |
| `ATN2(y, x)` | Arctangent of `y/x`, full circle |
| `EXP(x)` | e to the power x |
| `LOG(x)` | Natural log. Returns `0` for input ≤ 0 |
| `MIN(a, b)` `MAX(a, b)` | Smaller / larger |
| `RND` | Random SINGLE from 0 up to but not including 1 |
| `RND(n)` | Random INTEGER from `0` to `n - 1` |

```basic
SCREEN 320, 200
PRINT ABS(-3); SGN(-9); SGN(0)
PRINT INT(2.7); CINT(2.5); CINT(-2.5)
PRINT SQR(16); SQR(-1)
PRINT MIN(3, 7); MAX(3, 7)
PRINT ATN2(1, 1)                 ' 0.7853982 = PI/4
END
```

`INT` floors and returns SINGLE; `CINT` rounds and returns INTEGER. That
difference matters when you feed the result to something expecting a pixel.

### RANDOMIZE and RND

`RANDOMIZE seed` reseeds the generator. The same seed gives the same sequence —
useful for reproducible levels.

```basic
SCREEN 320, 200
DIM i%
RANDOMIZE 42
FOR i% = 1 TO 5
  PRINT RND(100);                ' 5 integers, 0..99
NEXT i%
PRINT
PRINT RND                        ' a float, 0..1
END
```

---

## String functions

**`MID$`, `INSTR` and friends are 1-based**, as in QBasic — the first character
is position 1.

| Function | Returns |
|----------|---------|
| `LEN(s$)` | Number of characters |
| `LEFT$(s$, n)` | Leftmost `n` characters |
| `RIGHT$(s$, n)` | Rightmost `n` characters |
| `MID$(s$, start)` | From `start` to the end |
| `MID$(s$, start, n)` | `n` characters from `start` |
| `INSTR(hay$, needle$)` | 1-based position, or `0` if absent |
| `UCASE$(s$)` `LCASE$(s$)` | Case conversion |
| `TRIM$(s$)` | Strip leading and trailing whitespace |
| `SPACE$(n)` | `n` spaces |
| `STRING$(n, s$)` | `n` copies of the first character of `s$` |
| `CHR$(code)` | One character from an ASCII code |
| `ASC(s$)` | ASCII code of the first character, `0` if empty |
| `STR$(x)` | Number as a string |
| `VAL(s$)` | String as a number, `0` if it does not parse |

```basic
SCREEN 320, 200
DIM s$
s$ = "Hello World"
PRINT LEN(s$)                    ' 11
PRINT LEFT$(s$, 5)               ' Hello
PRINT RIGHT$(s$, 5)              ' World
PRINT MID$(s$, 7)                ' World
PRINT MID$(s$, 1, 5)             ' Hello
PRINT INSTR(s$, "World")         ' 7
PRINT INSTR(s$, "zzz")           ' 0
PRINT UCASE$(s$); "|"; LCASE$(s$)
PRINT TRIM$("  padded  "); "|"
PRINT STRING$(5, "-"); "|"; SPACE$(3); "|"
PRINT CHR$(65); ASC("A")         ' A 65
PRINT STR$(42); "|"; VAL("3.5")
END
```

Lengths are clamped rather than erroring — `LEFT$("ab", 99)` is `"ab"`.

Joining is `+`:

```basic
SCREEN 320, 200
DIM name$, msg$
name$ = "player"
msg$ = "Hello, " + name$ + "! Score: " + STR$(100)
PRINT msg$
END
```

Strings compare with the usual operators, ordinal (so uppercase sorts before
lowercase):

```basic
SCREEN 320, 200
PRINT ("abc" = "abc")            ' -1
PRINT ("abc" < "abd")            ' -1
END
```

---

## System functions

| Function | Returns |
|----------|---------|
| `SCRW` | Screen width in pixels |
| `SCRH` | Screen height in pixels |
| `POINT(x, y)` | Palette index at that pixel, or `-1` if off-screen |
| `TIMER` | Seconds since the program started, as SINGLE |

```basic
SCREEN 320, 200
CLS 0
PSET (10, 10), 12
PRINT POINT(10, 10)              ' 12
PRINT POINT(9999, 9999)          ' -1, off-screen
PRINT SCRW; SCRH                 ' 320 200
END
```

`POINT` makes the framebuffer readable, which is enough for simple collision:

```basic
SCREEN 320, 200
CLS 0
LINE (0, 150)-(319, 150), 2      ' the "ground"
DIM y%
y% = 0
DO
  y% = y% + 1
  IF POINT(160, y%) = 2 THEN EXIT DO
  IF y% > 199 THEN EXIT DO
LOOP
PRINT "ground found at y ="; y%
END
```

---

## Constants

Predefined, always available:

| Constant | Value |
|----------|-------|
| `TRUE%` | `-1` |
| `FALSE%` | `0` |
| `PI!` | `3.14159265` |
| `KEY_LEFT%` | `1` |
| `KEY_RIGHT%` | `2` |
| `KEY_UP%` | `3` |
| `KEY_DOWN%` | `4` |
| `KEY_ENTER%` | `13` |
| `KEY_ESC%` | `27` |
| `KEY_SPACE%` | `32` |

```basic
SCREEN 320, 200
PRINT TRUE%; FALSE%
PRINT PI!
PRINT "half turn in radians:"; PI! 
END
```

---

## Differences from QBasic

Mostly uBasic behaves as you would expect. The real differences:

| | QBasic | uBasic |
|---|--------|--------|
| `LOCATE` origin | 1-based | **0-based** |
| `SCREEN` | a mode number (`SCREEN 13`) | `SCREEN width, height` |
| `CIRCLE` fill | no fill parameter | `, F` fills |
| Arrays | `REDIM`, local arrays | global, fixed, constant bounds only |
| Arguments | by reference | **by value** |
| `GOSUB` / line numbers | supported | not supported — use `SUB` |
| `TYPE` records | supported | not supported |
| Frequencies > 20 kHz | inaudible on hardware | generated as silence |

Deliberately not implemented: `GOSUB`, `RETURN`, line numbers, `REDIM`, `TYPE`,
`DATA`/`READ`, `OPEN`/file I/O, `DEF FN`, `VARPTR$`.

---

## Error messages

Compile errors appear on the asset's importer inspector in Unity, with a line
number, on every save. Runtime errors stop the program and log to the console.

| Message | Cause |
|---------|-------|
| `type mismatch: cannot use a string here` | Mixing a string and a number, e.g. `"a" + 1` |
| `unknown array or function 'X'` | Typo — a name with `(` that is not declared |
| `array bounds must be a constant integer` | `DIM a%(n%)` — bounds must be literal or `CONST` |
| `missing NEXT` / `missing WEND` / `missing LOOP` / `missing END IF` | Unclosed block |
| `X expects N argument(s), got M` | Wrong argument count |
| `subscript N out of range for X` | Array index outside `0..upper` (runtime) |
| `division by zero` / `MOD by zero` | Runtime |
| `call stack overflow (runaway recursion?)` | Recursion past 512 frames |
| `undefined label 'X'` | `GOTO` to a label that does not exist |

Two warnings worth knowing:

- **"used the whole instruction budget without reaching WAIT"** — a loop with
  no `WAIT` in it. Add one, or raise `InstructionBudget` on the runner.
- **"waiting on sound for over 10s"** — the program is stuck on a blocking
  `SOUND` or `PLAY`. Uncheck *Enable Sound* on the runner to confirm.

---

## A complete example

Everything together — a playable bat-and-ball game in 40 lines:

```basic
CONST PW% = 40

DIM bx!, by!, vx!, vy!, px!
DIM score%, lives%, msg$

SCREEN 320, 200
bx! = 160 : by! = 60
vx! = 1.7 : vy! = 1.3
px! = 140 : lives% = 3

DO
  CLS 0

  IF KEY(KEY_LEFT%)  OR KEY(ASC("A")) THEN px! = px! - 4
  IF KEY(KEY_RIGHT%) OR KEY(ASC("D")) THEN px! = px! + 4
  IF px! < 0 THEN px! = 0
  IF px! > 320 - PW% THEN px! = 320 - PW%

  bx! = bx! + vx!
  by! = by! + vy!
  IF bx! < 4 OR bx! > 315 THEN vx! = -vx!
  IF by! < 4 THEN vy! = -vy!

  IF by! > 181 AND by! < 190 AND bx! > px! - 4 AND bx! < px! + PW% + 4 THEN
    vy! = -ABS(vy!)
    vx! = vx! + (bx! - (px! + PW% / 2)) / 14.0
    score% = score% + 1
  END IF

  IF by! > 200 THEN
    lives% = lives% - 1
    bx! = 160 : by! = 60 : vy! = 1.3
    IF lives% <= 0 THEN EXIT DO
  END IF

  LINE (CINT(px!), 186)-(CINT(px!) + PW%, 191), 11, BF
  CIRCLE (bx!, by!), 4, 14, F

  COLOR 15, 0
  LOCATE 0, 0
  msg$ = "score " + STR$(score%) + "   lives " + STR$(lives%)
  PRINT msg$;

  WAIT
LOOP

CLS 4
COLOR 15, 4
LOCATE 11, 5
PRINT "GAME OVER"
LOCATE 13, 5
PRINT "final score"; score%
END
```
