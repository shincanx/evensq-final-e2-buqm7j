# Even-Square Sum — make.fun entry

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/shincanx/evensq-final-e2-buqm7j/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/shincanx/evensq-final-e2-buqm7j/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)

Bounty: https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c

A make.fun entry for the First-to-Pass Even-Square Sum bounty: read a line
of integers, square every even one, and print the exact total.

`main.py` is pure standard library. It follows the make.fun file protocol
(`MAKEFUN_INPUT_DIR/*.in` to `MAKEFUN_OUTPUT_DIR/*.out`, plus `entry.txt`)
with a stdin/stdout fallback. Parity is decided from each token's final
byte, so giant odd integers are skipped without parsing, while even
values up to 1,000 digits are squared and summed with exact big-integer
arithmetic.

Run it with:

```sh
python3 main.py < input.txt
```

Licensed under MIT; see `LICENSE`.
