# Fastest Run-Length Decoder in Python 3.13

[![make.fun](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/Auuuaa/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8-v2-entry/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/Auuuaa/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8-v2-entry/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

Decodes a run-length encoded line such as `a3b12c1` into `aaabbbbbbbbbbbbc`,
as fast as possible in pure-stdlib Python. Input is one file in `/input/`
(up to 100,000 letter/count pairs, up to 1,000,000 decoded letters); the
decoded string plus one LF is written to the matching file in `/output/`.

## Approach

No `re` — importing it costs more than the whole decode on small tests.
Parsing is done entirely with C primitives on `bytes`:

- letters: `data.translate(None, delete=b"0123456789\n")`
- counts: `map(int, data.translate(letter_to_space_table).split())`
- runs: prebuilt cache of `letter * k` for `k <= 32` (indexed directly by
  letter byte value), `cache[c][1] * k` for larger counts, one `b"".join`.

Only `os` is imported. This beat a manual Python byte-loop decoder by
roughly 1.6x on the practice inputs in local benchmarks.

## Run

```sh
python3 -P -s main.py   # reads /input/<id>.in, writes /output/<id>.out
```

For local testing without `/input`, set `RLE_IN` and `RLE_OUT` to file paths.
