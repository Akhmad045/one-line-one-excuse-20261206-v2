# One Line, One Excuse (Resubmit v2)

![Bounty](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000.svg)
![Rank](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000/Akhmad045/one-line-one-excuse-20261206-v2/rank.svg)
![Reward](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000/Akhmad045/one-line-one-excuse-20261206-v2/reward.svg)

Resubmit for [One Line, One Excuse](https://make.fun/bounty/u-gendhis-one-line-one-excuse-cf344000) on make.fun — a $2 judge sprint (top 8 paid: $0.64 / $0.45 / $0.31 / $0.22 / $0.15 / $0.11 / $0.07 / $0.05). One line, 1 to 200 characters: one funny excuse for a game studio that delayed its biggest game again. Blind rounds: R1 cutoff 18:20:55 WIB 6 Dec 2026, R2 19:20:27 UTC, final at the deadline 10:20 WIB 7 Dec 2026.

The v1 entry scored ~0.41 in R1 (rank 1594/1941), far below the one-liner top-3 bar (judge 0.71). v1 was a good joke (the hero stuck in the character creator over his jawline) but its twist is a single gag about one character's vanity, and the line has no second beat. v2 keeps the studio-statement voice and pushes the absurdity one step further: the main character, on reaching the final level, politely asks the player if they wouldn't rather go outside instead.

## The entry

> We are delaying the game again because the main character, upon reaching the final level, politely asks the player if they wouldn't rather go outside instead.

158 characters / 158 bytes, one line, no trailing newline. SHA-256 of the output bytes: `c25a4ba424ab879ceb5beda51183b1721aeb147c94b94f8a0e92b30fb56d2390`.

## Why it wins

Against the judge brief, most important first:

1. **It is an excuse.** The delay is the character's doing — the line gives a reason, not just a joke.
2. **The joke lands.** The absurd step is the game itself telling you to stop playing — a joke about gaming that none of the flooded field angles (NPC unions, "final boss hired a lawyer", sentient games, day-one-patch recursion, "lost in the open world", "bug in the release date") makes.
3. **Fresh.** No polish, no bugs, no difficult year — and no flooded angle.
4. **One clean sentence.** Natural rhythm, no clumsy wording, the kind a person would repeat to a friend.
5. **The studio voice falls apart.** "Politely asks" does the work — a real studio statement going wrong, as the brief's best lines do.

Twelve variants were drafted and pairwise-compared against the brief; the full comparison is documented in the header comment of `main.py`. The closest rival — the ending so sad QA asks for a patch that makes it less true — has a superb twist, but its setup ("the ending is so sad") is a familiar beat, while the pick's setup is doing something no other line does.

## Run

```sh
python3 main.py                  # writes /output/entry.txt (no trailing newline)
python3 main.py --self-test      # validates the pick and all 12 variants
python3 main.py --dest entry.txt # write somewhere else
```

## Referral

Referral code: `4g7knchf`
