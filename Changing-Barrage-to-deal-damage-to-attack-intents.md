Look at the card `car_101_rog` in the editor and try to understand how it works. [Functionality for each card block can be seen here](https://github.com/ThingTrunkOfficial/hellcard-mod-support/blob/main/docs/CreatingNewCard.md#behaviors).

- **"Deal \1 damage to all monsters with move or flank intents."**
  - This should be quite simple. I divided the functionality into 2 parts. We have to:
    1. Search for all monsters that want to move or flank -> **our targets**
    2. Deal x damage to these target monsters
  - For now you can **ignore** all Blocks that are:
    - called `~FX` or 
    - are in the `Effects on ~` folder.
    - These Blocks only change particles and visuals.
  - This leaves us with only 2 CardBlocks: `BCCGTargetSelectCardBlock` called `SelectTargets` and `BCCGDamageCardBlock` called `Damage copy`.
    - Now as you want to change the target selection from move/flank to attack, you have to change something in the `SelectTargets` block.
    - Try going through each Object Param in that block to understand its function.
      - For example 
        - *"`Targets`: AllMonsters"* selects all monsters currently in the dungeon.
        - *"`Range`: Anywhere"* filters these monster to be in near and far range.

Try to work it out yourself first, but if you want here is the solution for your problem:<br>
|| Set Object Param `Filters > Intent` in `SelectTargets` to `BCCGMonsterAttackAction` ||