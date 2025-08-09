So just so I understand correctly - You want to change an **existing** card?

I'll explain using your example card `car_023_war`:
1. Text and Language
   1. Create an `language` folder in your `ccg_mod` folder and create a file called `en.utf8` 
      - Exchange `en` for any other language.
      - Make sure your file is not an `.txt` file. [Should look like this.](https://github.com/Actilu/hellcard-modding-reference/wiki/Language-Files#file-type)
   2. Inside that file you place your language keys and translations. Thats the part you already did: <br> 
      ```
      car_023_war_title = "Crystal Sword"
      car_023_war_desc  = "Deal \1 damage. If this kills the monster, increase the damage of this card by \5."
      ```
      - Have a look at the modding console if there are any errors regarding this.
2. Replace **existing** card:
   1. To replace a existing card, you have to add an card with the **same name** into the **same card group**.
   2. So the card `car_023_war` is in the group `warrior` with the class warrior.
      1. Go into the editor. And under `Hellcard Game > Managers > Cards > Mod > Groups` add a new group called `warrior` and change its class to warrior.
      2. In your `warrior > Cards` add a new card or copy `car_023_war` change its name to `car_023_war`.

3. Functionality
   1. Change the `car_023_war` you added in step 2. 
   2. You wanted to have that card increase its damage on kill.
   3. To do that you only have to change `Mod > Groups > warrior > Cards > car_023_war > OnPlay > Attack > Blocks on peak > Damage > Blocks on target death > LowerDmg`.
   4. Click on `LowerDmg` and change `Operation` from Substract to **Add**.
