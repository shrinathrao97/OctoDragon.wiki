# Main Character 

## Character1.cpp & Character1.h
* Contains all the setup for components and movement used by Main Character:
  * Basic movement physics
  * PaperFlipBook and camera component setup
  * API value checks for forward facing (+x direction), movement, and is grounded
  * Combo related variables

## MyCharacter1_BP
* EventGraph
  * Movement
    * The actual movement is handled in CPP, but this chain of logic handles the switching of PaperFlipbook assets related to movement
  * Combat
    * Understanding the combat of this blueprint involves understanding the functions it uses
    * ResetCombo()
      * ResetCombo is generally called at the end of a set timer relating to hit animations
        * It contains the logic we should follow to either reset the combo and return the player to a non-attacking state or continue the combo
        * The timer we're talking about specifies the duration in which the player must re-input the attack key to use the next attack
      * If it's determined we are resetting the combo, aka the player stopped early or this is the 3rd and final hit in the 3-hit combo
        * Allow the player to move once more, reset the Combo Counter, set it so that we are no longer in a timer
      * If its determined we shouldn't reset the combo, we add to the combo counter and play the next animation
        * We'll add to the combo counter and allow the next animation to play via PlayNextAnimation()
    * PlayNextAnimation()
