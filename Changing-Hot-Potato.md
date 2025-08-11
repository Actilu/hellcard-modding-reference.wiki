Changing "car_067_rog_title = "Hot Potato" to:<br>
`car_067_rog_desc  = "All heroes get \5 mana and draw each time you detonate a \s5^debf56Bomb^^. ^debf56Exhaust^^."`

What you want is really hard to do and you probably need to code your own influence.

Here is a small introduction on **influence cards and influences**:

If you want to do something in the game that needs to happen on a later turn or happens over a number of turns you need to use influences.
Thats because cards can only control things that are present at the time the card is played. You cant deal damage to a monster in 5 turns with only `BCCG~CardBlocks`

For that you need to push (add an influence to your character). Thats mostly done with influence cards, but attack or skill cards can add influences aswell.
**Influences** can exist over several rounds or until you win or lose the floor.
Cards push these influences with `BCCGInfluencePushCardBlock`. In the cardblock you have to specify which influence you want to push. After that the influence does all the work and the card is no longer needed.
[How to create your own influences is documented on github](https://github.com/ThingTrunkOfficial/hellcard-mod-support/blob/main/docs/CreatingNewInfluence.md).

If you create a new influence you have to choose a `Class Name` in the Object Params. This class specifies what the influence can do.
So if you create a new influence and use the `BCCGHotPotatoInfluence` Class it uses the same logic as the existing Hot Potato influence and you can change 2 parameters:
- Functionality of the hot potato influence is:
  - If you detonate a bomb card (= card with bomb id), then all heroes get 1 mana and the player that played hot potato gets a random bomb card (= card with bomb tag) to the draw pile.
- The 2 parameters
1. `GivenCardTag`
   - tag of the card that is added to the draw pile (= card with bomb tag)
2. `Tracked card id`
   - id of the card that is detonated (= card with bomb id)
These are the only things you can change in the editor.

If you want to change what happens when a bomb detonates, you need to create a new influence with a `BCCGAngelScriptInfluence` class. Code everything the existing one does, as well as your new behaviors. This would be kinda hard but you can read about [angelscript influences on github](https://github.com/ThingTrunkOfficial/hellcard-mod-support/blob/main/docs/AngelScriptInfluences.md).