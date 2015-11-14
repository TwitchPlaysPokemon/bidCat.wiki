**# WIP**

Intended end use:

bidCat, like musicCat, can handle several kinds of bidding systems and should be flexible enough to allow a programmer to add his or her own.

for the purposes of developing bidCat, a bet, generally speaking, is a cast of value with a condition of winning or losing that value, either created or gained from other people with similar offers.

In a general sense, bidcat creates a betting block of a specific type of betting, then starts parsing bets to the bet block for listing. For this example, we will consider type 1 as standard PBR betting. (type 2 may be MP247) Only 1 bet block for each type can be active at any given time. ~~1 PBR match at a time, right?~~ (this is wrong, other games may use the same type of betting system, will fix tomorrow)

**the below may be considered pseudocode, and should not be in the final resulting code:**

    import bidcat as bc

    bc.createBetBlock(1)
    bc.passBet(1, "twitchplayspokemon", "blue", 100)

But say streamer wants to raise his bet. No problem. when passing the new bet, 

    bc.passBet(1, "twitchplayspokemon", "blue", 400)

..bidCat sees it as valid and overwrites the current bid entry.

passing a bet has the potential to raise an exception (which infobot may or may not report) such as already bidding on the other team. For this example, exceptions like not having enough money should **not** be handled in this library.