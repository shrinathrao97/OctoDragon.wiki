# Creating a Sprite
WIP

***

# Aseprite: Exporting Sprite as a Sprite Sheet
When you've finished a sprite sheet:
* File>Export Sprite Sheet...

Layout
* Sheet Type: By Rows
* Constraints: None

Sprite
* Layers: Visible layers
* Frames: All Frames

Borders
* Don't touch, should all be 0 or false.

Output
* Output File: TRUE (input name)

***

# Import/Convert Sprite Sheets to UE4 Flipbook

* Drag .png sprite sheet into Octopath>Content>Sprites>Current>Sprite_Sheet

* Double Click
* Compression: Compression Settings: Userinterface2D (RGBA)
* Texture: Filter: Nearest
* Save and Close
&nbsp;

* Right Click>Sprite Actions>Extract Sprite
* Sprite Extract Mode: Grid
* Divide Cell Width by amount of frames
* Extract...
* Select all frames
* Right Click>Asset Actions>Bulk Edit via Property Matrix...>Sprite>Pivot Mode>Bottom Center
* Save and close
* Move all Frames to Octopath>Content>Sprites>Current>Frames
&nbsp;

* Select all frames
* Right Click>Create Flipbook
* Move Flipbook to Octopath>Content>Sprites>Current
* Double Click
* Default Material: MaskedLitSpriteMaterial
* Save and Close