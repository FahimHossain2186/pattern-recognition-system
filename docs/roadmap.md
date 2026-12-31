# Roadmap

## Target layout

All subcircuits stay inside `pattern_recognition.circ`, so there is one file to open.

```
pattern-recognition-system/
├── README.md
├── pattern_recognition.circ
├── lib/            third-party libraries and their licenses
└── docs/
    ├── roadmap.md
    ├── design.md   block diagram and how the blocks connect
    └── images/     one screenshot per subcircuit
```

## Planned subcircuits

| Order | Subcircuit | Job | Copies |
|---|---|---|---|
| 1 | `keypad_encoder` | Keys 0–9 to 4-bit binary | 1 |
| 2 | `pattern_slot` | Five digit registers and a length register | 3 |
| 3 | `pattern_matcher` | Compare the input with one slot | 3 |
| 4 | `input_buffer` | Hold the typed digits and count them | 1 |
| 5 | `control_unit` | Mode, command and slot selection | 1 |
| 6 | `display_unit` | Multiplexers, decoders and 7-segment signals | 1 |
| 7 | `main` | Only wiring between the blocks above | 1 |

## Rule for each commit

- Move one block out of `main`.
- Test that the whole project still behaves the same.
- Add a screenshot of the new subcircuit.
- Commit with a message such as `refactor: extract keypad_encoder subcircuit`.

## Cleanup

- [ ] Simplify the admin controls
- [ ] Remove leftover probes and debug pins
- [ ] Remove the three unneeded LEDs
- [ ] Label pins
