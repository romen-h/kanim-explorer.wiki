🚧TODO🚧

The "Pack Sprites" Wizard allows you to assemble a folder of images into a kanim without needing Spriter at all.
The files must still be named the way they are in Spriter:

`{symbolname}_{frameNumber}.png`

For every file that fits this pattern, a symbol with `symbolname` will be added and a frame with `frameNumber` added under that symbol.

The wizard does not generate any animations, so this tool is currently just useful for making symbol overrides.  
You can use the "Save Blank Anim.bytes" menu item to save an anim file to go with the generated build and texture files.

If you are making overrides for dupe outfits/accessories, then you will still need to ensure pivots are correct for all of the symbols & frames generated after using the wizard. Re-open the kanim files with Kanim Explorer and edit the pivots from the textbox for each frame.