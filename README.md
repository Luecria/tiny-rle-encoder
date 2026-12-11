[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Luecria/tiny-rle-encoder/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Luecria/tiny-rle-encoder/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

# Tiny RLE

A golfed Node 22 run-length encoder using only the built-in filesystem module.
It reads every `.in` file, extracts uppercase strings, and replaces each maximal
run with its decimal length and character using `/(.)\1*/g`. Each matching `.out`
file ends with a newline.

Run locally with existing input and output directories:

```sh
MAKEFUN_INPUT_DIR=/tmp/rle-test/input MAKEFUN_OUTPUT_DIR=/tmp/rle-test/output node main.ts
```

The directories default to `/input` and `/output` when their variables are unset.

Join make.fun: https://make.fun/r/t2m0zqpw

## Byte count

`main.ts`: **265 bytes** (`wc -c`). Passes the sample, a 10,000-character single run, a 12-character run, alternating `ABABAB`, and single `A`, with exact trailing newlines. Verified locally with Node 24.22.1.
