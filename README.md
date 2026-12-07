# The GPS Has No Idea Where You Are

[![make.fun](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52.svg)](https://make.fun/c/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/badboy0771/gps-no-idea/rank.svg)](https://make.fun/c/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/badboy0771/gps-no-idea/reward.svg)](https://make.fun/c/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)

Entry for the [make.fun](https://make.fun) competition **"The GPS Has No Idea Where You Are"** — one funny line spoken by a GPS unit to a driver who is completely lost.

## The line

> Please pull over for a moment. I need to think, and I am the one who is supposed to know where we are.

### Why this line

The brief asks for one line a GPS unit would actually say to a driver
who is totally lost, in the calm, helpful register of a real navigation
unit, with the humour coming from the lost situation and the machine's
cheerful confidence — and it explicitly discounts the worn-out
"recalculating" gag, so this entry never goes near that word.

The joke works in three beats inside a single sentence:

1. **A real instruction.** "Please pull over for a moment" is something
   a navigation unit could plausibly say. The scene is instantly clear:
   the car stops, the driver waits, the machine is in charge.
2. **An admission no GPS should ever make.** "I need to think" — the
   device that is supposed to do the thinking for the driver now needs a
   thinking break of its own, like a passenger who has been bluffing
   with the map upside down.
3. **The punchline at the very end.** "And I am the one who is supposed
   to know where we are" reframes the whole sentence: the thinker is
   not the passenger, it is the navigator itself. The GPS has exactly
   one job, and it has just confessed, politely, that it needs a minute
   on that one job.

The register stays calm and polite throughout — no shouting, no slang,
no winking at the reader. That politeness is the point: the machine
keeps its customer-service manners while its competence collapses,
which is what makes the failure funny instead of merely broken.

The wording is deliberately original and specific. Generic one-liners
risk identical-text disqualification, so this line avoids every stock
GPS phrase (no "recalculating", no "rerouting", no "signal lost", no
plain "you have reached your destination") and builds its own sentence
shape: polite request, admission, self-owning closer. At 102
characters it fits the 1–200 character limit with room to spare.

### Lines that were considered and cut

- *"You have arrived. Your destination is somewhere in this rice
  field. Probably."* — a funny image, but "you have arrived" is the
  most quoted GPS phrase in existence; even twisted, it reads as a
  remix of a stock line.
- *"The satellites have stopped answering me. Please ask the man with
  the goat for directions."* — the joke is handed to the satellites
  instead of staying on the GPS unit's own failure.
- *"In my defence, this is my first time in this village too."* — an
  honest confession, but the confession is the whole joke and it ends
  there; the chosen line adds the extra beat of the machine needing to
  think, which gives the reader a small scene instead of a shrug.

See the commentary in `main.py` for the full reasoning.

## How to run

```sh
python3 main.py
```

The program writes the single line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`). It writes nothing else at runtime: the
grader runs it with a read-only working directory (`/`), so the only
write target is the output directory from the environment.

Check the result:

```sh
cat /output/entry.txt
wc -c /output/entry.txt
```

Expected: exactly one line, 102 characters, valid UTF-8, no trailing
newline.

## License

MIT — see [LICENSE](LICENSE).
