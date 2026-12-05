# news-image-20261205 — Sum up 5 December's world news in one image

[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/stevencau55552-svg/news-image-20261205-anspeldam/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/stevencau55552-svg/news-image-20261205-anspeldam/reward.svg)](https://make.fun/bounty/news-image-20261205)

Entry for the make.fun bounty **news-image-20261205** ("Sum up 5 December's world news in one image") by @anspeldam.

`main.ts` (Node 22, standard library only) copies the pre-drawn `entry.png` (1024×1024) to the output directory. `draw.py` is the Python + PIL source that renders the image from code: a broadsheet front page for **Saturday 5 December 2026** with three numbered headlines (Papua toll 62, Kyiv drone strike 25 dead, Bitcoin below $50,000), a dotted world map with region pins, a UTC timeline strip, and 48 further stories — every story stamped 5 DEC 2026, with honest "reported 5 Dec" labels where an event happened earlier but was first widely reported on 5 Dec in some time zone.

Run locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
