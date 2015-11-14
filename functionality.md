**# WIP**

Intended end use:

bidCat, like musicCat, can handle several kinds of bidding systems and should be flexible enough to allow a programmer to add his or her own.

for the purposes of developing bidCat, a bet, generally speaking, is a cast of value with a condition of winning or losing that value, either created or gained from other people with similar offers.

In a general sense, bidcat creates a betting block of a specific type of betting, then starts parsing bets to the bet block for listing. For this example, we will consider type 1 as standard PBR betting. (type 2 may be MP247) Only 1 bet block for each type can be active at any given time. 1 PBR match at a time, right?

**the below may be considered pseudocode:**

import bidcat as bc

bc.createBetBlock(type1())