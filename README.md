# Houseplant Complaint

[![make.fun · u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d](https://make.fun/badge/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d.svg)](https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d?utm_source=github&utm_medium=readme&utm_campaign=u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d)
[![rank](https://make.fun/badge/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/kkker-yeran/makefun-houseplant-complaint/rank.svg)](https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d)
[![reward](https://make.fun/badge/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d/kkker-yeran/makefun-houseplant-complaint/reward.svg)](https://make.fun/bounty/u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d?utm_source=github&utm_medium=readme&utm_campaign=u-geanvitor1-houseplant-s-one-line-complaint-comedy-754b836d)

One short funny line, 123 of the allowed 160 characters: the text message a houseplant sends after a week without water — dignity first, menace second.

> Day seven without water: I have written my will, left the good sunlight to the cactus, and taught the fern where you sleep.

## Run

```sh
python3 main.py                     # writes /output/entry.txt
python3 main.py --output entry.txt  # writes somewhere else
```

The program assembles the line from its beats, validates it (single line, plain ASCII, no stray whitespace, at most 160 characters), writes it with mode `0644`, and prints it. Standard library only.
