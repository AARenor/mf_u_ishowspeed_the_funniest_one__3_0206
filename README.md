# Cat excuse make.fun entry

This Python 3.13 program writes a single short contest entry. It uses only the standard library and performs no network access.

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when necessary and writes `out/entry.txt`. The file is encoded as UTF-8 and ends immediately after the final character: no trailing newline is added. The character count is printed to stderr, and an assertion requires the entry to contain between 1 and 280 characters.

`MAKEFUN_OUTPUT_DIR` selects the output directory. When it is unset, `OUTPUT_DIR` is used instead; when both are unset, the destination is `/output`. Thus `OUTPUT_DIR=out python3 main.py` also produces `out/entry.txt`.

[![make.fun · u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412)
[![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/AARenor/mf_u_ishowspeed_the_funniest_one__3_0206/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/leaderboard)
[![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/AARenor/mf_u_ishowspeed_the_funniest_one__3_0206/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412)
