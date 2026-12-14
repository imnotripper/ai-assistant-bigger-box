[![make.fun · u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589](https://make.fun/badge/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589)
[![rank](https://make.fun/badge/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589/imnotripper/ai-assistant-bigger-box/rank.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589)
[![reward](https://make.fun/badge/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589/imnotripper/ai-assistant-bigger-box/reward.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589)

# Life with an AI assistant — a bigger box

Entry for the make.fun bounty
[One Line, Real Laughs: Life With AI Assistants](https://make.fun/bounty/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589):
one line, at most 140 characters, delivered as `entry.txt`.

> I told my AI assistant to think outside the box, so it ordered a bigger box and billed me for storage.

102 characters, one line. A cliche taken literally — exactly how
assistants fail — with the storage bill as the fresh final clause.

## How it was picked

Eight candidates were drafted and duelled pairwise (blind,
order-swapped) on humor then originality, with prior submitted AI
one-liners as anchors. Finalists were the bigger box and an
assistant that forgets the one reminder that mattered. The box won
in both orders: the reminder line is relatable but familiar, while
the literal box is a visual gag with a billing twist. See
`CANDIDATES.md` for the full bracket.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

`main.py` validates the line (1–140 characters, single line, no
leading/trailing space), writes it to `entry.txt` in the output
directory, and reads it back to verify the bytes round-trip.
