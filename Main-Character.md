# Main Character 

## **Character1.cpp & Character1.h**
* Contains all the setup for components and movement used by Main Character:
  * Basic movement physics
  * PaperFlipBook and camera component setup
  * API value checks for forward facing (+x direction), movement, and is grounded
  * Combo related variables

## **MyCharacter1_BP**
* EventGraph
  * Movement
    * The actual movement is handled in CPP, but this chain of logic handles the switching of PaperFlipbook assets related to movement
  * Combat
    * Understanding the combat of this blueprint involves understanding the functions it uses
    * _**ResetCombo()**_
      * ResetCombo is generally called at the end of a set timer relating to hit animations
        * It contains the logic we should follow to either reset the combo and return the player to a non-attacking state or continue the combo
        * The timer we're talking about specifies the duration in which the player must re-input the attack key to use the next attack
      * If it's determined we are resetting the combo, aka the player stopped early or this is the 3rd and final hit in the 3-hit combo
        * Allow the player to move once more, reset the Combo Counter, set it so that we are no longer in a timer
      * If its determined we shouldn't reset the combo, we add to the combo counter and play the next animation
        * We'll add to the combo counter and allow the next animation to play via PlayNextAnimation()
    * _**PlayNextAnimation()**_
      * Toggles the ShouldResetCombo Boolean in preperation for the next cycles logic check
      * Switches based on the combo counter variable to play the appropriate animation
      * Sets a timer for ResetCombo() to use
      * Save for the first hit, this function is either called natively for the first it or called by ResetCombo()
    * _**Final Flow (Event Graph)**_
      * We lock the player out of movement first and foremost
      * If this is our first hit (ComboCounter == 0)
        * We check if we're in a timer (Weird Edge case handling)
          * If we are handle the edge case neatly by unticking should reset combo to fire PlayNextAnimation() approrpriately
        * If this is normalcy, call PlayNextAnimation() like logic dictates!
      * If this is not our first hit (ComboCounter > 0)
        * If we are in a timer (we *need* to be), then untick ShouldResetCombo to proc PlayNextAnimation() at the end of our timer via ResetCombo
        * If we aren't in a timer here, something has gone gravely wrong. Cry about it.
