# Pattern Recognition System

A digital logic project for a 231 course, built in Logisim 2.7.1. It stores digit patterns and checks a user’s input against them.

> **Status: work in progress.** This first version is one large `main` circuit. It will be split into subcircuits over the next commits (see the [roadmap](docs/roadmap.md)).

## Features

- Two modes, set by the `MODE` pin: **user** (0) and **admin** (1)
- Three pattern slots, each holding 0 to 5 digits
- Digit entry from a 0–9 keypad
- 7-segment displays for output

## Controls

| Control | Mode | Action |
|---|---|---|
| `0`–`9` | Both | Enter a digit |
| `Enter` | Both | Submit the digit |
| `A`, `B`, `C` | Admin | Select pattern 1, 2 or 3 |
| `D` | Admin | Save pattern |
| `E` | Admin | Delete pattern |
| `F` | Admin | View / next |
| `R` | Admin | Reset |
| `SD` | Admin | Sequence delete |

The admin controls will be simplified in later versions.

## Team

This version was built as a group project.

| Member | Work |
|---|---|
| Repository author | Register file, comparison logic, numeric keypad |
| Fariba | 7-segment display |
| Nairit | Admin section |
| Kaihan | Later debugging |

The revised version (subcircuits and further improvements) is being developed by the repository author alone.

## Running it

1. Install [Logisim 2.7.1](http://www.cburch.com/logisim/).
2. Open `pattern_recognition.circ`. The libraries it needs are in [lib/](lib/README.md).
3. Enable **Simulate → Ticks Enabled**.
