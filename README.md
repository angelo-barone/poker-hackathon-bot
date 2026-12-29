# Poker bot

A bot that plays heads up No Limit Texas Hold'em, a solo entry in Python for the IEEE uOttawa x Larus Poker Bot Hackathon on November 21, 2026.

**Result:** 1st of 21 in the round robin qualification, 2nd overall after the final, and the Best Exploitative Strategy prize.

After the hackathon, this bot's strategy code, unchanged, won the Chipzen Invitational (December 6, 2026) with 3 wins and 0 losses.

![Chipzen Invitational result page showing im_just_in_mech_eng as champion with 3 wins and 0 losses](docs/invitational-win.png)

[Chipzen Invitational win, Dec 6, 2026 (screenshot: chipzen.ai)](https://chipzen.ai/tournament/72e4623f-1323-4422-9d8c-fcd4fc1388df)

## Run it

You need Python 3.10, because one library doesn't build on newer versions.

```bash
make install
python3 play.py my_bots/im_just_in_mech_eng bots/caller --show
```

That plays a full match against a simple opponent and prints every hand:

```
Hand 1  (im_just_in_mech_eng 10,000, caller 10,000)
  preflop caller [3h 9c] call 25
  preflop im_just_in_mech_eng [7s Ac] raise 175
  preflop caller [3h 9c] call 125
  board   6s 4c As
  flop    im_just_in_mech_eng [7s Ac] raise 246
  ...
  showdown: im_just_in_mech_eng 7s Ac, caller 3h 9c
  im_just_in_mech_eng wins 5,590
```

Add `--seed 7` to get these same cards.

## How it plays

The whole bot is one file, [`bot.py`](my_bots/im_just_in_mech_eng/bot.py), and the top of it explains the idea in plain words.

- **Is this hand worth it?** It deals out the rest of the hand up to 1,500 times to estimate its chance of winning, then compares that with the price of calling.
- **Who am I playing?** It counts how often the opponent bets, raises, folds and goes all in, and shifts its play in small, capped steps.
- **Can they read me?** Bet sizes come from the street and the board, never from how strong the hand is, so strong hands and bluffs look the same.
- **Short on chips?** At 15 big blinds or less it goes all in or folds, from a table worked out ahead of time.

It uses no AI and no network while playing, as the rules required.

## How it got better

Each new version had to beat the last one on the same cards before it became the entry.

| Version | What changed | Opponents | Before | After |
|---|---|---|---|---|
| v2 | Reads bets by how often and how big | 24 | 0.800 | 0.813 |
| v3 | Bet sizes from the situation, small stabs at the pot | 33 | 0.746 | 0.797 |
| v4 | Better play before the flop and on short stacks | 35 | 0.791 | 0.797 |
| v5a | Two bug fixes, the submitted version | 35 | 0.801 | 0.803 |

The score is points per pairing: 1 for winning both matches, 0.5 for one each, 0 for losing both. The set of opponents got harder over the day, so compare scores within a row, not between rows.

Five later ideas didn't pass and were left out. [`CHANGELOG.md`](CHANGELOG.md) has every result, including those.

## How it was tested

- More than 40 practice opponents in [`sparring/`](sparring), in matches played twice with the seats swapped, which cancels out much of the luck.
- More than 14 million test decisions with no crashes, timeouts or illegal moves.

## What's where

| Folder | Contents |
|---|---|
| `my_bots/im_just_in_mech_eng/` | The submitted bot (tag `safe-v5a`) |
| `dev/` | Earlier and rejected versions |
| `sparring/` | Practice opponents |
| `pokercore/`, `play.py` | The organizers' game engine and match runner |
| [`docs/STARTER_KIT.md`](docs/STARTER_KIT.md) | The organizers' original README |

## Credits

Solo entry, built in one day. I set up one Claude chat to research and plan with me, and it directed Claude Code to build the bot.

The game engine, sandbox and starter kit come from the organizers and are built on [Full House Engine](https://github.com/uzlez/fullhouse-engine) (MIT). Two practice opponent sets carry their own notices in `sparring/`. See [`LICENSE`](LICENSE).
