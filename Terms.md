### TSR
TSR stands for **Trophy Skill Rating**. It's an attempt at making the trophy system at least express a little bit on how a players skill can be expected.

TSR factors the Top 9 brawlers of a profile into account. The trophies of those brawlers are then subtracted `500`.

Next, all values are calculated using this formula (`x` representing the modified trophy values):

$y = 1.\overline{7} × (x^2)$

Resulting values under `0` are set to `0`. Values exceeding `1,000,000` are set to `1,000,000` plus $x-750$

> [!NOTE]
> Effectively, 0 points are awarded at 500 Trophies (Tier 20) and 1M at 1250 (Tier 35)
> Any trophies over 1250 are added on top of the max TSR at a 1:1 ratio (Example: 1300 -> 1M + 50)

The now 9 (probably different) scores are then weighted by calculating $y = \frac{x}{a}$, with `x` being the score and `a` being the divisor derived as follows:

| Position | Divisor |
| --- | --- |
| #1 | 4 (25%) |
| #2 | 8 (12.5%) |
| #3 | 8 |
| #4 | 8 |
| #5 | 8 |
| #6 | 16 (6.25% ) |
| #7 | 16 |
| #8 | 16 |
| #9 | 16 |

All calculated and weighted scores are now added together and result in a players TSR. Additionally, a rank is displayed representing it.

| Rank | TSR-Requirements |
| --- | --- |
| E | ≥ 1 |
| D | ≥ 17,778 |
| D+ | ≥ 36,111 |
| C- | ≥ 54,444 |
| C | ≥ 73,333 |
| C+ | ≥ 92,222 |
| B- | ≥ 111,111 |
| B | ≥ 127,407 |
| B+ | ≥ 143,703 |
| A- | ≥ 160,000 |
| A | ≥ 201,481 |
| A+ | ≥ 242,962 |
| S- | ≥ 284,444 |
| S | ≥ 364,444 |
| S+ | ≥ 444,444 |
| SS | ≥ 751,111 |
| EX | ≥ 1,000,000 |

> [!NOTE]
> The highest rank (EX) can only be obtained if all 9 brawlers are ≥1250 trophies - regardless of TSR.

### SDR

SDR stands for **Showdown-Ratio**, which displays the percentage of Showdown (Solo and Duo) wins compared to all wins.

The calculation is as follows:

$\frac{DuoShowdownWins + SoloShowdownWins}{DuoShowdownWins + SoloShowdownWins + 3v3Wins}*100$

> [!NOTE]
> Commands like `/performance` and `/matchanalysis` behave differently with accounts on high SDR.

### ABT/ABP

ABT and ABP mean **Average Brawler Trophies** and **Average Brawler Power** respectively.

*(The name should be pretty self-explanatory)*

> [!NOTE]
> ABT/ABP do not get calculated for players with less than 10 brawlers.

### AR

AR stands for **Account Rating**. It is intended to build upon TSR to additionally indicate dedication and skill.

An account can have 54 AR at most. AR is awarded as follows:

| Area | AR | Max AR |
| --- | --- | --- |
| TSR | 1 per rank passed | 17
| Ranked | 1 per rank passed | 19
| SDR | $AR = \frac{\|SDR-100\|}{10}$ | 10
| ABT | 1 AR per 2 ranks passed | 8

> [!NOTE]
> The ABT value is translated into a TSR Rank for AR evaluation.
>
> All AR-values are rounded down. 

### WD

WD stands for **Win Distribution**. It's used in the `/performance` to explain the calculated Winrate.

It's displayed like this: `t > w - f`
- `t` : 3v3 games in Battle-Log
- `w` : Wins in Battle-Log
- `f` : Games qualifying as "flukes" (Defeats with the target player as Star Player)

> [!TIP]
> Flukes are treated as ties. If any are present, the winrate shown will be adjusted, with the original one in parentheses.

### SF

> [!WARNING]
> To set up SF, run `bs_spiciness.py` in `/extras`. 
>
> The data used for SF has to be manually entered by hand (unless any automated process concerning Brawl Stars Tier Lists is found), preferably as fast as possible when the game balance changes.

SF stands for **Spiciness Factor**. It's uses as a representation on how "meta" a player is playing by evaluating their top brawlers. It is by no means a measure of skill.

It's calculated by the bot-owner assigning tiers to every brawler. The more "meta" a brawler is, the lower the score.

For SF, the top 9 brawlers of a players are used, while higher positions are weighted more.

### MR

MR stands for **Mastery Rating**. It rates your mastery completion across all of your brawlers.

Like TSR, every Brawler gets their own rating first:

When Mastery Points ≤ 24800:
> $Brawler MR = 0.0000000655609077*(Brawler Mastery^3)$

When over full Mastery:
> $Brawler MR = 1000000 + (Brawler Mastery-24800)*0.1$

All resulting values are weighted by quadratic function and added together afterwards.

The rank cutoffs are identical to TSR.
