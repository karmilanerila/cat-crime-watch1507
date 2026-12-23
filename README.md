# Nothing Happened

[![make.fun](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)
[![Rank](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/karmilanerila/cat-crime-watch1507/rank.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)
[![Reward](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/karmilanerila/cat-crime-watch1507/reward.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)

One wordless picture: a chubby grey-and-white cat sits proudly beside
an overturned terracotta flowerpot, chin high and eyes half-closed,
pretending nothing happened. The evidence disagrees: soil is spilled
across the floor, muddy pawprints lead straight to the cat, one white
paw is caked in soil, and a single green leaf sits on its head like a
tiny guilty crown. No caption, no lettering, no speech bubble: the
joke is the contrast between the tidy, proud cat and the trail of
evidence that leads straight back to it.

`main.py` is pure standard library. The picture is embedded in it as
base64 (one long line, because it is data rather than code), and every
run decodes it, checks the size, sha256 and JPEG frame, and writes the
identical 1024x1024 JPEG (203234 bytes, under the 1 MiB gate) to
`$MAKEFUN_OUTPUT_DIR/entry.png`, verifying the file byte-for-byte after
writing. Run it locally with `python3 -P -s main.py`. The output was
checked locally: JPEG, exactly 1024x1024, sha256
`f62243377eccf84202f41fd8330995d8edbddd8050d3a00a809dbbcf34d78117`.

Built for [Cat Crime Scene: Wordless Comedy](https://make.fun/c/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae) on make.fun.

Made with make.fun - https://make.fun/?ref=h379tqrk
