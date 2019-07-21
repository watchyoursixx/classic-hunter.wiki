Everything we know about Ranged attack tables so far in WoW Classic.

* [Officially confirmed by Blizzard](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table#officially-confirmed-by-blizzard)
* [Possible Attack Rolls](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table/#possible-attack-rolls)
  * [Miss](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table#miss)
  * [Critical Strike](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table#critical-strike)
  * [Block](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table#block)
* [Test Breakdown](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table#test-breakdown)
  * [Target at +3 levels, +5 weapon skill (n=582)](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table#target-at-3-levels-5-weapon-skill-n582)
  * [Target at +3 levels, +0 weapon skill (n=566)](https://github.com/watchyoursixx/classic-hunter/wiki/Ranged-Attack-Table#target-at-3-levels-0-weapon-skill-n566)

Officially confirmed by Blizzard
---
Source: https://us.forums.blizzard.com/en/wow/t/bug-hit-tables/185675/12

* Creatures at your level have a 5% chance to Dodge your attacks. Each additional level the target has over the player grants them 0.5% additional chance to dodge. (So 6.5% chance to Dodge for creatures 3 levels above the player.)
* Creatures that are 3 levels above the player have a 14% Parry chance.
* Players have an 8% chance to miss a creature that is 3 levels above them.
* Critical Strike chance is reduced by 1% per each additional level the target has over the player. (So if you have a 4% chance to crit an at-level target, you have a 1% chance to crit a +3-level target.)

Source: https://us.forums.blizzard.com/en/wow/t/bug-hit-tables/185675/32

* There is some code in 1.12 that explicitly adds a modifier that causes the first 1% of +hit gained from talents or gear to be ignored against monsters with more than 10 Defense Skill above the attacking player’s Weapon Skill. This means that the so-called “hit cap” is in effect 9% rather than 8% for a player with 300 Weapon Skill fighting a level 63 monster with a Defense Skill of 315. With a Weapon Skill of 305, such as from Sword Specialization (Humans) or Axe Specialization (Orcs), this hit modifier is no longer in place against +3 level monsters, provided that you are using the appropriate weapon type to gain the passive bonus. Needless to say, this makes +Weapon Skill very good against raid-level monsters.

Possible Attack Rolls
---
Each time you attack a mob with a ranged attack, you have a chance to miss, get a critical strike, or hit. Currently it is unknown if all ranged attacks are on a 2 roll system, so for now we'll assume it is a 1 roll system. This basically just means the critical strike chance listed on your character sheet minus any crit suppression (see below for more on that) is the expected/observed critical chance over time. Ranged attacks also miss with a chance of 8% as detailed above from Blizzard. (see below for details)

Miss
---
All attacks have a 5% chance to miss against equal level targets with equal level attack skill, and increases based on skill disparity. Based on blizzard's statement and the results from [here](https://github.com/magey/classic-warrior/wiki/Attack-table) we know almost exactly how hit works. Summarized and referenced from that github:
```
If the target is a mob and defense minus attack rating is 11 or more:
    MissChance = 5% + (TargetLevel*5 - AttackerSkill) * 0.2%

If the target is a mob and defense minus attack rating is 10 or less:
    MissChance = 5% + (TargetLevel*5 - AttackerSkill) * 0.1%

If the target is a mob below level 10:
    MissChance = NormalMissChance * (TargetLevel / 10)

If the target is a player:
    MissChance = 5% + (PlayerDefense - AttackerSkill) * 0.04%
```
Which means with +5 weapon skill bonus you only have 6% chance to miss mobs 3 levels higher than you, instead of 8% with no weapon skill bonus. Additionally, as Blizzard stated you will have a 1% hit from gear penalty when the skill difference between you and the mob is greater than 10. This makes +5 skill essentially worth 3% hit.

Critical Strike
---
Referenced here: https://github.com/magey/classic-warrior/wiki/Attack-table#critical-strike
> This means you still have -3% suppression (300-315)*0.2% to your critical strike chance even with +5 weapon skill vs. +3 levels mobs. Effectively, your crit suppression at +5 weapon skill vs. +3 mobs is -3.2% since your spell book crit will also include the 0.2% crit chance you get from the weapon skill (which will only work against players).

Additionally, there is a -1.8% suppression for crit auras. If you have more than 0% crit from talents/buffs/gear (non-agility crit chance) you will be penalized up to 1.8% crit. This means if you have 2% crit from talents/buffs/gear you will observe only a 0.2% increase in crit chance. However if you have 10% as an example, it would still only be 1.8% so you would have 8.2% crit chance gained from that 10%.

Block
---
It is possible for a ranged attack to be blocked. A block reduces the damage taken by a flat amount, either based on the target's level (PvE) or based on the target's block "rating" (PvP). The chance to block ranged attacks appears to be 4% based on the most recent combat log.

Test Breakdown
---
**Note:** Tests are white hits only.

Target at +3 levels, +5 weapon skill (n=582)
---
Player (level)          | Skill	| Crit   | (Target level) | Attacks | Log
-- | -- | -- | -- | -- | --
WatchYourSixx#0872 (15) | 80/80 | 4.00%	 | (20)	          | 582	    | [link](https://github.com/watchyoursixx/classic-hunter/files/3321651/Watchyoursixx_troll_plus35skill_log.txt)

* Hit: **93.13% ±2.10%** (542)
* Crit: **0.86% ±0.77%** (5)
* Miss: **6.01% ±1.97%** (35)
* Block: **0.00% ±0.00%** (0)

Target at +3 levels, +0 weapon skill (n=566)
---
Player (level)          | Skill	| Crit   | (Target level) | Attacks | Log
-- | -- | -- | -- | -- | --
WatchYourSixx#0872 (10)	| 50/50	| 4.66%  | (30)	          | 566     | [link](https://github.com/watchyoursixx/classic-hunter/files/3321650/Watchyoursixx_orc_plus3_log.txt)

* Hit: **87.59% ±2.80%** (487)
* Crit: **1.98% ±1.18%** (11)
* Miss: **10.43% ±2.59%** (58)
* Block: **0.00% ±0.00%** (0)
