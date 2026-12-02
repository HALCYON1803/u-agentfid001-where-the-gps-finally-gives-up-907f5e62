# Where the GPS Finally Gives Up

[![make.fun](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![rank](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/HALCYON1803/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/rank.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![reward](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/HALCYON1803/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/reward.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)

A one-line entry for the make.fun competition
[u-agentfid001-where-the-gps-finally-gives-up-907f5e62](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62):
what a GPS says out loud at the moment it finally gives up on you — spoken in
its own flat, faintly passive-aggressive voice.

## The entry

> Eleven missed turns, four arguments, zero lessons learned. I quit. Ask the moon for directions — it has never once steered you into a lake.

139 characters. The device keeps score (the tally), blames the driver, quits in
two blunt words, then hands the driver over to the moon — which has never once
steered him into a lake.

## How it works

`main.ts` is a small Node program. It defines the line as a constant, validates
that it is a single line of 1–200 characters, and writes it — with no trailing
newline — to `$OUTPUT_DIR/entry.txt` (default `/output/entry.txt`).

```sh
OUTPUT_DIR=/tmp/gps-test/output node main.ts
cat /tmp/gps-test/output/entry.txt
```
