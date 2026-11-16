# uBasic API Reference

Every statement, function and constant in uBasic, with a runnable example for
each. Case-insensitive throughout — `PRINT`, `print` and `Print` are the same.

Every example on this page has been compiled and run, so none of them are
guesses.

uBasic reads two dialects. This page is written for the **uBasic dialect** —
the one with `WAIT`, `SCREEN width, height` and 0-based `LOCATE`. Classic
QBasic programs are recognised automatically and run with QBasic's own rules;
the handful of places where the two disagree are marked **QBasic:** and
collected under [Dialects](#dialects).

**Contents**

- [Quick start](#quick-start)
- [Program structure](#program-structure)
- [Types and variables](#types-and-variables)
- [Records (TYPE)](#records-type)
- [Operators](#operators)
- [Control flow](#control-flow)
- [Procedures](#procedures)
- [DATA, READ, RESTORE](#data-read-restore)
- [Graphics](#graphics)
- [Text output](#text-output)
- [Sound](#sound)
- [Input](#input)
- [Math functions](#math-functions)
- [String functions](#string-functions)
- [System functions](#system-functions)
- [Constants](#constants)
- [Dialects](#dialects)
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
| `END` | Stop the program (`STOP` and `SYSTEM` do the same) |
| `WAIT` | Suspend until the next frame |
| *name*`:` | A label, alone at the start of a line |
| *number* at start of line | A line number, usable as a label |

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

Five types, fixed at compile time by the **sigil** on the name:

| Sigil | Type | Range | Default |
|-------|------|-------|---------|
| `%` | INTEGER | 32-bit signed | `0` |
| `&` | LONG | 32-bit signed | `0` |
| `!` | SINGLE | prints 7 digits | `0.0` |
| `#` | DOUBLE | 64-bit float, prints 15 digits | `0.0` |
| `$` | STRING | — | `""` |
| *none* | SINGLE | same as `!` | `0.0` |

`count%` and `count!` are **two different variables**, and so are `n%` and
`n&`. A name with no sigil means SINGLE, so `x` and `x!` are the same variable.

INTEGER and LONG are stored the same way (an INTEGER does not overflow at
32767), and SINGLE arithmetic is carried out in double precision. The type
decides which variable a name refers to, the type of a result, and how `PRINT`
writes the number.

Assigning a fraction to an integer **rounds** to the nearest whole number, with
halves going to the even one, as in QBasic:

```basic
SCREEN 320, 200
DIM a%, b%, big&, third#
a% = 2.7 : b% = 2.5
big& = 100000 * 3
third# = 1 / 3
PRINT a%; b%               ' 3  2
PRINT big&                 ' 300000
PRINT third#               ' .333333333333333
PRINT &HFF; 1.5E3          ' 255  1500
END
```

### DEFINT and friends

`DEFINT A-Z` makes names without a sigil INTEGER from that line on. `DEFLNG`,
`DEFSNG`, `DEFDBL` and `DEFSTR` do the same for the other types, and each takes
letters or letter ranges.

```basic
DEFINT A-Z
SCREEN 320, 200
count = 7 / 2              ' count is an INTEGER now
PRINT count                ' 4
END
```

### DIM

```basic
SCREEN 320, 200
DIM i%, speed!, name$
DIM total AS SINGLE
DIM hits AS INTEGER
DIM big AS LONG, exact AS DOUBLE, label AS STRING
PRINT i%; speed!; name$; total; hits; big; exact; label
END
```

Declaring is optional — an undeclared name springs into existence with its zero
value, as in QBasic. `DIM` exists to be explicit and to use the `AS` form.

### DIM SHARED

Inside a `SUB` or `FUNCTION`, a bare name is **local**. `DIM SHARED` at module
level makes it visible everywhere. (`SHARED name` inside one procedure does it
for that procedure only, and `STATIC name` keeps a local's value between
calls.)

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

`DIM name(upper)` or `DIM name(upper1, upper2, …)`. Indices run `0` to `upper`
**inclusive**, so `DIM g%(4)` has five elements. `DIM name(lower TO upper)`
picks the lower bound too. Bounds can be any expression — the array is created
when the `DIM` runs.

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

| Statement / function | Does |
|----------------------|------|
| `DIM a(lo TO hi)` | Create with explicit bounds |
| `REDIM a(…)` | Create again with new bounds. The contents are cleared |
| `ERASE a` | Reset every element to zero / `""` |
| `LBOUND(a)` `UBOUND(a)` | Lowest / highest index. Add `, n` for dimension `n` |
| `OPTION BASE 1` | Make the default lower bound `1` |

```basic
SCREEN 320, 200
DIM n%, i%
n% = 6
DIM hist&(1 TO n%)
FOR i% = LBOUND(hist&) TO UBOUND(hist&)
  hist&(i%) = i% * i%
NEXT i%
PRINT hist&(6)                 ' 36
REDIM hist&(-5 TO 5)
PRINT LBOUND(hist&); UBOUND(hist&); hist&(0)    ' -5  5  0
END
```

An array `DIM`med inside a `SUB` or `FUNCTION` is local to it and is released
when the procedure returns. An array must be `DIM`med before it is used.

### CONST

```basic
SCREEN 320, 200
CONST WIDTH% = 320, TITLE$ = "uBasic"
CONST GRAVITY! = 9.81
PRINT TITLE$; WIDTH%; GRAVITY!
END
```

A constant's value can be an expression of literals and earlier constants:

```basic
SCREEN 320, 200
CONST N% = 7, LAST% = N% * 2 - 1
CONST YES% = -1, NO% = NOT YES%
DIM items%(LAST%)
items%(LAST%) = 42
PRINT items%(13); NO%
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

### SWAP

`SWAP a, b` exchanges two variables, array elements or whole records.

```basic
SCREEN 320, 200
DIM a%, b%
a% = 1 : b% = 2
SWAP a%, b%
PRINT a%; b%               ' 2  1
END
```

---

## Records (TYPE)

`TYPE` groups named fields into one variable. A field is reached with a dot.
Records can hold other records, live in arrays, and be copied whole with `=`.

```basic
TYPE Vec
  x AS SINGLE
  y AS SINGLE
END TYPE

TYPE Ship
  pos AS Vec
  nm AS STRING * 8
  hp AS INTEGER
END TYPE

SCREEN 320, 200
DIM fleet(1 TO 3) AS Ship, flag AS Ship
DIM i%

FOR i% = 1 TO 3
  fleet(i%).pos.x = i% * 10
  fleet(i%).nm = "ship" + LTRIM$(STR$(i%))
  fleet(i%).hp = 100
NEXT i%

flag = fleet(2)                 ' copies every field
fleet(2).hp = 0
PRINT flag.nm; flag.pos.x; flag.hp      ' ship2 20  100
END
```

`STRING * n` is accepted, but the string is not padded or cut to `n`.

---

## Operators

In precedence order, tightest first:

| Operator | Meaning | Result type |
|----------|---------|-------------|
| `^` | Power | SINGLE |
| `-` (unary) | Negate | same as operand |
| `*` `/` | Multiply, divide | `/` is **always** floating point |
| `\` | Integer divide | INTEGER |
| `MOD` | Remainder | INTEGER |
| `+` `-` | Add, subtract (`+` also joins strings) | |
| `=` `<>` `<` `<=` `>` `>=` | Comparison | INTEGER (`-1` / `0`) |
| `NOT` | Bitwise not | INTEGER |
| `AND` | Bitwise and | INTEGER |
| `OR` | Bitwise or | INTEGER |
| `XOR` | Bitwise exclusive or | INTEGER |
| `EQV` `IMP` | Bitwise equivalence, implication | INTEGER |

Mixing types widens: INTEGER with LONG gives LONG, anything with a DOUBLE gives
DOUBLE. `\` and `MOD` round their operands to integers first.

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

The variable name after `NEXT` is optional, and `NEXT j%, i%` closes two loops
at once. A `STEP` of any sign works, and the loop simply does not run if the
range is empty.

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

Matches on a value. `CASE` takes one or more comma-separated tests, each a
value, a range `lo TO hi`, or `IS` with a comparison:

```basic
SCREEN 320, 200
DIM t%
FOR t% = -5 TO 35 STEP 10
  SELECT CASE t%
    CASE IS < 0
      PRINT "freezing";
    CASE 0 TO 14
      PRINT " cold";
    CASE 15 TO 24, 25
      PRINT " mild";
    CASE ELSE
      PRINT " hot";
  END SELECT
NEXT t%
PRINT
END
```

Plain alternatives:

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

A label is a name at the start of a line followed by `:`, or a line number.
`GOTO` only jumps within the same procedure.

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

### GOSUB … RETURN

`GOSUB label` jumps to a label and `RETURN` comes back to the statement after
it. The routine shares the caller's variables, which is the difference from a
`SUB`.

```basic
SCREEN 320, 200
DIM n%
n% = 3
GOSUB twice
GOSUB twice
PRINT n%                   ' 12
END

twice:
n% = n% * 2
RETURN
```

### ON … GOTO / GOSUB

Picks the first, second, third… label by the value of an expression. A value
with no matching label falls through to the next statement.

```basic
SCREEN 320, 200
DIM pick%
FOR pick% = 1 TO 3
  ON pick% GOSUB one, two, three
NEXT pick%
END
one:   PRINT "first"  : RETURN
two:   PRINT "second" : RETURN
three: PRINT "third"  : RETURN
```

### Line numbers

A number at the start of a line is a label. `IF … THEN 100` is short for
`IF … THEN GOTO 100`. A program with line numbers is read as the QBasic
dialect, so this one starts on the 80×25 text screen:

```basic
10 n = 0
20 n = n + 1
30 IF n < 5 THEN 20
40 PRINT "counted to"; n
50 END
```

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

### Arguments are by reference

As in QBasic, a procedure that assigns to a parameter changes the caller's
variable — also when that is an array element or a record field. An
expression, or a variable wrapped in parentheses in a `CALL`, is passed as a
value and left alone.

```basic
SCREEN 320, 200
DIM a%, b%, q%, r%
a% = 17 : b% = 5
DivMod a%, b%, q%, r%
PRINT q%; r%                    ' 3  2
CALL Bump((a%))                 ' by value: a% is not changed
PRINT a%                        ' 17
CALL Bump(a%)
PRINT a%                        ' 18
END

SUB DivMod(n%, d%, quot%, remain%)
  quot% = n% \ d%
  remain% = n% MOD d%
END SUB

SUB Bump(v%)
  v% = v% + 1
END SUB
```

### Array and record parameters

A whole array is passed as `name()`. It is always the caller's array, never a
copy. A record parameter is declared `AS` its type.

```basic
TYPE Pt
  x AS INTEGER
  y AS INTEGER
END TYPE

SCREEN 320, 200
DIM v%(1 TO 5), p AS Pt
Fill v%(), 9
PRINT Total(v%())               ' 45
MoveBy p, 3, 4
PRINT p.x; p.y                  ' 3  4
END

SUB Fill(a%(), value%)
  DIM i%
  FOR i% = LBOUND(a%) TO UBOUND(a%)
    a%(i%) = value%
  NEXT i%
END SUB

FUNCTION Total%(a%())
  DIM i%, s%
  FOR i% = LBOUND(a%) TO UBOUND(a%)
    s% = s% + a%(i%)
  NEXT i%
  Total% = s%
END FUNCTION

SUB MoveBy(q AS Pt, dx%, dy%)
  q.x = q.x + dx%
  q.y = q.y + dy%
END SUB
```

### STATIC

`STATIC` after the parameter list makes every local of that procedure keep its
value between calls; `STATIC name` inside a procedure does it for one variable.

```basic
SCREEN 320, 200
PRINT NextId; NextId; NextId    ' 1  2  3
END

FUNCTION NextId%
  STATIC last%
  last% = last% + 1
  NextId% = last%
END FUNCTION
```

### DEF FN

A one-line function, defined where it stands at module level. Its name starts
with `FN`. Arguments are by value, and any other name in it is a module-level
variable.

```basic
SCREEN 320, 200
DIM scale!
DEF FNarea! (w!, h!) = w! * h! * scale!
scale! = 2
PRINT FNarea!(3, 4)             ' 24
END
```

### DECLARE

`DECLARE SUB …` and `DECLARE FUNCTION …` lines are accepted and ignored;
procedures can be called before they are defined without them.

---

## DATA, READ, RESTORE

`DATA` lines hold values in the program text. `READ` takes the next one into a
variable; `RESTORE` goes back to the start, or to a label.

```basic
SCREEN 320, 200
DIM i%, n%, total%, name$
FOR i% = 1 TO 3
  READ name$, n%
  PRINT name$; n%
  total% = total% + n%
NEXT i%
RESTORE bonus
READ n%
PRINT "total"; total% + n%      ' 160
END

DATA ann, 10, "bob, jr", 20
DATA cy, 30
bonus: DATA 100
```

A string item only needs quotes when it contains a comma or leading spaces.
Reading past the last item is a runtime error.

---

## Graphics

The screen is a palette-indexed framebuffer. Colours are `0`–`15` (more or
fewer in some QBasic modes). Coordinates are pixels with `(0, 0)` at the
**top-left**, and fractions are rounded. Everything clips silently: drawing
off-screen is a no-op, never an error.

Any coordinate pair may be written `STEP (dx, dy)`, which is relative to the
last point a graphics statement touched.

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

`SCREEN mode` with a single number selects a QBasic screen mode instead. Each
has the resolution, text grid, colour count and palette of the real thing, and
text uses the 8-pixel-wide CP437 font.

| Mode | Pixels | Text | Colours |
|------|--------|------|---------|
| `0` | text only | 80×25 (see `WIDTH`) | 16 on 8 |
| `1` | 320×200 | 40×25 | 4 |
| `2` | 640×200 | 80×25 | 2 |
| `7` | 320×200 | 40×25 | 16 |
| `8` | 640×200 | 80×25 | 16 |
| `9` | 640×350 | 80×25 | 16 |
| `11` | 640×480 | 80×30 | 2 |
| `12` | 640×480 | 80×30 | 16 |
| `13` | 320×200 | 40×25 | 256 |

```basic
SCREEN 13
DIM c%
FOR c% = 0 TO 255
  LINE (c%, 0)-(c%, 199), c%
NEXT c%
END
```

These modes were shown on a 4:3 monitor whatever their pixel count, and the
runner displays them that way (`QBasicAspect`). `CIRCLE` allows for it, so a
circle is round on screen in 640×350 too.

### CLS

`CLS` clears to the current background colour; `CLS n` clears to colour `n` and
makes it the new background. Also homes the text cursor.

**QBasic:** the number is a clear mode, not a colour. `CLS`, `CLS 0` and
`CLS 1` clear the screen; `CLS 2` clears only the text viewport set by
`VIEW PRINT`.

```basic
SCREEN 320, 200
CLS 1                      ' whole screen blue
END
```

### PSET

`PSET (x, y), colour` — set one pixel. Without a colour it uses the current
foreground. `PRESET` is the same but defaults to the background.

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
| `LINE -(x2,y2), c` | a line from the last point |

The colour may be left out (`LINE (0,0)-(9,9), , B`) to use the foreground.

```basic
SCREEN 320, 200
CLS 0
LINE (10, 10)-(150, 90), 14          ' diagonal line
LINE (170, 10)-(300, 90), 12, B      ' outline
LINE (170, 110)-(300, 190), 2, BF    ' filled
PSET (20, 120), 15
LINE -(60, 180), 15                  ' continue from the last point
LINE -STEP (60, 0), 15               ' 60 pixels to the right of that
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

The full QBasic form is `CIRCLE (x, y), radius, colour, start, end, aspect`.
`start` and `end` are angles in radians, counter-clockwise from three o'clock,
and draw an arc; a negative angle also draws the radius to that end, for pie
slices. `aspect` is the height-to-width ratio and makes an ellipse. Any of them
can be left out.

```basic
SCREEN 320, 200
CLS 0
CIRCLE (60, 100), 40, 14, 0, PI!           ' top half
CIRCLE (160, 100), 40, 12, -.5, -2.5       ' pie slice
CIRCLE (260, 100), 40, 11, , , .4          ' flat ellipse
END
```

**QBasic:** there is no `, F`; the fourth argument is always `start`.

### PAINT

`PAINT (x, y), colour` — flood fill from that point, replacing whatever colour
is there, stopping at any different colour.

**QBasic:** `PAINT (x, y), colour, border` fills outwards over *any* colours
until it meets the border colour, which defaults to the fill colour. So an
outline has to be drawn in the border colour for the fill to stop.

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

`PALETTE attribute, colour` is the QBasic two-argument form. What the colour
number means depends on the mode: an EGA colour `0`–`63` in `SCREEN 9`,
`65536 * blue + 256 * green + red` with components `0`–`63` in `SCREEN 12` and
`13`, and one of the 16 standard colours elsewhere. `PALETTE` alone restores
the defaults.

### GET and PUT

`GET (x1, y1)-(x2, y2), array` copies a rectangle of the screen into a numeric
array. `PUT (x, y), array, action` draws it back with its top-left corner at
that point.

| Action | Result |
|--------|--------|
| `PSET` | Overwrite |
| `PRESET` | Overwrite with inverted colours |
| `AND` `OR` | Combine with what is there |
| `XOR` | Flip — the default. Drawing twice in the same place erases it |

```basic
SCREEN 320, 200
CLS 1
DIM ball%(150), x%
CIRCLE (8, 8), 7, 14, F
GET (0, 0)-(16, 16), ball%
CLS 1
FOR x% = 20 TO 280 STEP 40
  PUT (x%, 90), ball%, PSET
NEXT x%
END
```

The array holds the image in QBasic's own layout for the current mode, so the
size it needs is the same as on a real QBasic, and sprites written out as
`DATA` for `SCREEN 9` or `13` draw correctly. On a `SCREEN width, height`
screen the layout is one byte per pixel plus a 4-byte header: an INTEGER array
needs `(4 + w * h) / 2` elements, rounded up. `GET` into an array that is too
small is a runtime error.

---

## Text output

Characters come from a built-in 6×8 bitmap font, so a 320×200 screen is 53×25
characters. No font asset needed.

QBasic `SCREEN` modes use an 8-pixel-wide font with all 256 characters of code
page 437 instead — box drawing, blocks, arrows and the rest, reached with
`CHR$`. Text is drawn into the same framebuffer as graphics in every mode.

### LOCATE

`LOCATE row, column` — **0-based**, counted in characters. Either argument can
be left out to keep the current one (`LOCATE , 10`).

**QBasic:** 1-based, so the top-left cell is `LOCATE 1, 1`.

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

`COLOR fg` sets the text colour; `COLOR fg, bg` sets both. In the QBasic
graphics modes text always sits on colour `0`, and `COLOR fg, bg` recolours
that background instead.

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

Printing past the bottom row scrolls the screen. `?` is shorthand for `PRINT`.

### TAB and SPC

Inside a `PRINT`, `TAB(n)` moves to column `n` (counted from 1) and `SPC(n)`
prints `n` spaces.

```basic
SCREEN 320, 200
PRINT "name"; TAB(12); "score"
PRINT "ann"; TAB(12); 120
PRINT "a"; SPC(5); "b"
END
```

### PRINT USING

`PRINT USING format$; values` lays values out by a pattern. Text in the format
that is not a pattern is printed as it stands.

| Pattern | Prints |
|---------|--------|
| `#` | A digit position. The number is right-aligned in the run of `#` |
| `.` | Decimal point; the `#` after it set the decimals |
| `,` | Among the `#` before the point: thousands separators |
| `+` | At either end: always show the sign |
| `-` | At the end: trailing minus for negatives |
| `**` | Fill leading spaces with `*` |
| `$$` | Put a `$` before the number |
| `&` | A whole string |
| `!` | The first character of a string |
| `\  \` | A string in a field as wide as the two backslashes and the spaces between |

```basic
SCREEN 320, 200
PRINT USING "Total: ###.##"; 3.14159
PRINT USING "#,###,### points"; 1234567
PRINT USING "[&] [!]"; "hello"; "world"
PRINT USING "+##.# "; 5; -5
END
```

A number too wide for its field is printed in full with a `%` in front.

### WIDTH and VIEW PRINT

`WIDTH columns, rows` changes the text grid of `SCREEN 0`: 40 or 80 columns,
and 25, 43 or 50 rows. `VIEW PRINT top TO bottom` limits scrolling and `CLS 2`
to those rows; `VIEW PRINT` alone removes the limit. Both are for QBasic
programs:

```basic
SCREEN 0
WIDTH 80, 50
VIEW PRINT 10 TO 20
FOR i = 1 TO 30
  PRINT "line"; i
NEXT i
END
```

### CSRLIN and POS

`CSRLIN` is the cursor's row and `POS(0)` its column, both counted from 1.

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
immediately, so the program keeps drawing. As in QBasic, the background queue
holds 32 notes: a `PLAY` that would overfill it waits until there is room.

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

There are two ways to read the keyboard. `KEY` and `KEYHIT` ask whether a key
is down right now, which is what a game loop wants. `INKEY$` and `INPUT` read
what has been typed, in order, which is what classic programs use.

### KEY, KEYHIT and the mouse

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

### INKEY$

Returns the next typed key, or `""` if nothing is waiting. It never stops the
program. An ordinary key is one character; Enter is `CHR$(13)`, Esc `CHR$(27)`,
Backspace `CHR$(8)`. Arrows and function keys are two characters: `CHR$(0)`
followed by a code letter.

| Key | Second character | Key | Second character |
|-----|------------------|-----|------------------|
| Up | `"H"` | Home | `"G"` |
| Down | `"P"` | End | `"O"` |
| Left | `"K"` | Page Up | `"I"` |
| Right | `"M"` | Page Down | `"Q"` |
| Insert | `"R"` | Delete | `"S"` |
| F1 … F10 | `CHR$(59)` … `CHR$(68)` | | |

```basic
SCREEN 320, 200
DIM k$, x%
x% = 160
DO
  k$ = INKEY$
  IF k$ = CHR$(0) + "K" THEN x% = x% - 4
  IF k$ = CHR$(0) + "M" THEN x% = x% + 4
  CLS 0
  CIRCLE (x%, 100), 6, 14, F
  WAIT
LOOP UNTIL k$ = CHR$(27)
END
```

A loop that only spins on `INKEY$` waiting for a key gives the rest of the
frame back by itself, so `DO: LOOP UNTIL INKEY$ <> ""` does not need a `WAIT`.

### INPUT and LINE INPUT

`INPUT` shows a prompt and a cursor, and suspends the program until the user
presses Enter. Several variables are filled from comma-separated answers.

| Form | Does |
|------|------|
| `INPUT a` | Prints `? ` and reads a number |
| `INPUT "prompt"; a` | Prints the prompt, then `? ` |
| `INPUT "prompt", a` | Prints the prompt with no `? ` |
| `INPUT "x, y"; a, b` | Reads two values separated by a comma |
| `LINE INPUT "prompt"; a$` | Reads the whole line, commas included |

```basic
SCREEN 320, 200
DIM name$, age%
LINE INPUT "Your name: "; name$
INPUT "Your age"; age%
PRINT "Hello, "; name$; ". Next year you are"; age% + 1
END
```

Text that is not a number reads as `0`.

### SLEEP

`SLEEP n` pauses for `n` seconds or until a key is typed, whichever is first.
`SLEEP` alone waits for a key.

> In Unity all of these need the legacy Input Manager. Set *Project Settings →
> Player → Active Input Handling* to **Both**. A host page around a WebGL build
> can also type into the program with `UBasicRunner.SendKey`.

---

## Math functions

| Function | Returns |
|----------|---------|
| `ABS(x)` | Absolute value, in the type of `x` |
| `SGN(x)` | `-1`, `0` or `1` by sign |
| `INT(x)` | Largest integer ≤ x (floor), in the type of `x` |
| `FIX(x)` | `x` with the fraction cut off (towards zero) |
| `CINT(x)` | Nearest integer, halves to the even one, as INTEGER |
| `CLNG(x)` | The same, as LONG |
| `CSNG(x)` `CDBL(x)` | Value as SINGLE / DOUBLE |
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
PRINT INT(2.7); CINT(2.5); CINT(3.5); FIX(-2.7)    ' 2  2  4 -2
PRINT SQR(16); SQR(-1)
PRINT MIN(3, 7); MAX(3, 7)
PRINT ATN2(1, 1)                 ' .7853982 = PI/4
END
```

`INT` floors and keeps the type it was given; `CINT` rounds and returns
INTEGER. The trig and log functions return SINGLE, or DOUBLE when given one.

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

`RANDOMIZE` with no seed, or `RANDOMIZE TIMER`, gives a different sequence
each run.

**QBasic:** the argument of `RND` is not a range. `RND(1)` (any positive
number) is the next random SINGLE, `RND(0)` repeats the last one, and a
negative argument reseeds. A dice roll is `INT(RND * 6) + 1`.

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
| `INSTR(start, hay$, needle$)` | The same, searching from position `start` |
| `UCASE$(s$)` `LCASE$(s$)` | Case conversion |
| `LTRIM$(s$)` `RTRIM$(s$)` | Strip leading / trailing spaces |
| `TRIM$(s$)` | Strip leading and trailing whitespace |
| `SPACE$(n)` | `n` spaces |
| `STRING$(n, s$)` | `n` copies of the first character of `s$` |
| `STRING$(n, code)` | `n` copies of the character with that code |
| `CHR$(code)` | One character from a code `0`–`255` (CP437) |
| `ASC(s$)` | Code of the first character, `0` if empty |
| `STR$(x)` | Number as a string, with the leading space `PRINT` gives it |
| `VAL(s$)` | The number a string starts with, `0` if there is none |
| `HEX$(n)` `OCT$(n)` | Number in hexadecimal / octal |
| `DATE$` `TIME$` | Today as `mm-dd-yyyy`, now as `hh:mm:ss` |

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

`VAL` stops quietly at the first character that does not belong to a number,
so `VAL("12 apples")` is `12`. `STR$` keeps the sign position, so `STR$(42)` is
`" 42"`; wrap it in `LTRIM$` to drop the space.

`MID$` is also a statement, overwriting part of a string in place without
changing its length:

```basic
SCREEN 320, 200
DIM s$
s$ = "HELLO"
MID$(s$, 2, 3) = "ipp"
PRINT s$                         ' HippO
PRINT HEX$(255); " "; LTRIM$(STR$(42)); " "; VAL("12 apples")
PRINT STRING$(10, 45); INSTR(4, "abcabc", "b")
END
```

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
| `TIMER` | Seconds since midnight, as in QBasic. Subtract two readings to time something |
| `CSRLIN` `POS(0)` | Text cursor row / column, counted from 1 |
| `LBOUND(a)` `UBOUND(a)` | Bounds of an array |

For programs written for DOS, `PEEK` and `INP` return `0`, and `POKE`, `OUT`,
`DEF SEG`, `ON ERROR`, `KEY OFF` and `WAIT port, mask` are accepted and do
nothing.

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

Predefined, always available. A variable or `CONST` of your own with the same
name takes its place:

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

## Dialects

A program is read as one of two dialects. The runner's `Dialect` setting can
force either; left on `Auto` it is decided from the source:

1. A bare `WAIT`, or a `SCREEN width, height`, anywhere → **uBasic**.
2. Otherwise, anything only classic programs use — `DECLARE`, `DEFINT`,
   `GOSUB`, `DATA`, `READ`, `INKEY$`, `INPUT`, `TYPE`, `REDIM`, `SCREEN mode`,
   line numbers and the like → **QBasic**.
3. Otherwise → uBasic.

So a uBasic program can use every feature on this page and stays uBasic as long
as it has its `WAIT` or its `SCREEN width, height`.

| | uBasic | QBasic |
|---|--------|--------|
| Start-up screen | the runner's size, 6×8 font | `SCREEN 0`, 80×25 text |
| `LOCATE` | 0-based | 1-based |
| `CLS n` | clear to colour `n` | `0`/`1` whole screen, `2` text viewport |
| `RND(n)` | whole number `0` … `n - 1` | next / last / reseed by the sign of `n` |
| `PAINT (x, y), c` | flood the colour under the point | fill out to the border colour |
| `CIRCLE …, F` | filled | `F` is a variable: the start angle |
| `Name(a, b)` without `CALL` | a call | not allowed; `Name (a)` passes `a` by value |
| No `WAIT` in a loop | console warning | normal — see below |

**Timing in the QBasic dialect.** Classic programs never yield; they wait by
looping. The runner executes `InstructionBudget` instructions per frame and
carries on from the same place next frame, so that setting is in effect the
speed of the machine. `TIMER` advances with the instructions executed, so a
program that measures its own delay loop gets delays of the length it meant. A
loop that does nothing but read `TIMER` is held to about a thousand readings a
second, the speed such loops were tuned for.

---

## Differences from QBasic

What a program written for real QBasic will find different, in either dialect:

| | QBasic | uBasic |
|---|--------|--------|
| INTEGER | 16-bit, overflows at 32767 | 32-bit, same as LONG |
| SINGLE | 32-bit arithmetic | computed in 64-bit, printed to 7 digits |
| `STRING * n` | padded and cut to `n` | an ordinary string |
| Undimensioned arrays | `a(5)` creates `a(0 TO 10)` | must be `DIM`med |
| By-reference arguments | true references | copied in and back out |
| `ON ERROR` | traps runtime errors | accepted, but handlers never run |
| Frequencies > 20 kHz | inaudible on hardware | generated as silence |
| Out-of-screen drawing, `PUT` | error | clipped |

Copy-in / copy-out only shows when one variable is reached under two names at
once, for instance passed as an argument and also changed as a `SHARED`
variable inside the procedure.

Not implemented: file I/O (`OPEN`, `CLOSE`, `PRINT #`, `INPUT #`…), `DRAW`,
`WINDOW`, graphics `VIEW`, `ON KEY` / `ON TIMER` / `ON PLAY` events, the
`SCREEN()` function, `INPUT$`, `PALETTE USING`, `LPRINT`, `CHAIN`, `SHELL`,
`VARPTR$`. Using one is a compile error that names it.

---

## Error messages

Compile errors appear on the asset's importer inspector in Unity, with a line
number, on every save. Runtime errors stop the program and log to the console.

| Message | Cause |
|---------|-------|
| `type mismatch: cannot use a string here` | Mixing a string and a number, e.g. `"a" + 1` |
| `unknown array or function 'X'` | Typo — a name with `(` that is not declared |
| `array 'X' is not defined (DIM it first)` | Assigning to an element of an array that has no `DIM` |
| `'X' is not a TYPE variable` / `TYPE T has no field 'X'` | A dot after the wrong thing, or a misspelt field |
| `X is not supported` | A QBasic statement uBasic does not have, such as `OPEN` or `DRAW` |
| `missing NEXT` / `missing WEND` / `missing LOOP` / `missing END IF` | Unclosed block |
| `X expects N argument(s), got M` | Wrong argument count |
| `subscript N out of range for X (lo TO hi)` | Array index outside its bounds (runtime) |
| `array used before DIM` | The `DIM` for that array has not run yet (runtime) |
| `out of DATA` | `READ` past the last `DATA` item (runtime) |
| `RETURN without GOSUB` | Fell into a `GOSUB` routine without a call — put `END` before it (runtime) |
| `GET: array X is too small` | The rectangle needs more elements than the array has (runtime) |
| `SCREEN N is not supported` | A mode number other than 0, 1, 2, 7, 8, 9, 11, 12, 13 (runtime) |
| `division by zero` / `MOD by zero` | Runtime |
| `call stack overflow (runaway recursion?)` | Recursion past 512 frames |
| `undefined label 'X'` | `GOTO`, `GOSUB` or `RESTORE` to a label that does not exist |

Two warnings worth knowing:

- **"used the whole instruction budget without reaching WAIT"** — a loop with
  no `WAIT` in it. Add one, or raise `InstructionBudget` on the runner. Not
  shown for QBasic-dialect programs, where that is normal.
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
