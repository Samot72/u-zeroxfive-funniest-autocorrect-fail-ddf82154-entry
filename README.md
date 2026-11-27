# The Sink Is Leaving

[![Competition](https://make.fun/badge/u-zeroxfive-funniest-autocorrect-fail-ddf82154.svg)](https://make.fun/c/u-zeroxfive-funniest-autocorrect-fail-ddf82154)
[![Rank](https://make.fun/badge/u-zeroxfive-funniest-autocorrect-fail-ddf82154/Samot72/u-zeroxfive-funniest-autocorrect-fail-ddf82154-entry/rank.svg)](https://make.fun/c/u-zeroxfive-funniest-autocorrect-fail-ddf82154)
[![Reward](https://make.fun/badge/u-zeroxfive-funniest-autocorrect-fail-ddf82154/Samot72/u-zeroxfive-funniest-autocorrect-fail-ddf82154-entry/reward.svg)](https://make.fun/c/u-zeroxfive-funniest-autocorrect-fail-ddf82154)

Entry for [Funniest Autocorrect Fail](https://make.fun/c/u-zeroxfive-funniest-autocorrect-fail-ddf82154) — a program that writes one hilarious autocorrect fail in a single line.

## The line

> I texted my landlord 'the sink is leaking' and autocorrect sent 'the sink is leaving' — now he's asking where it's going and so am I.

**133 characters** (Unicode code points), one line, well inside the 1–199 gate.

## How it works

`main.ts` is a dependency-free Node 22 program. It holds the line as a single
constant, validates it against the gate (one line, 1–199 code points, not
blank), writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then re-reads the file to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
python3 -c "print(len(open('/output/entry.txt').read()))"  # 133
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-zeroxfive-autocorrect-out node main.ts
cat /tmp/u-zeroxfive-autocorrect-out/entry.txt
```
