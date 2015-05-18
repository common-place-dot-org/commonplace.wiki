Besides whats available with [[Image Options]], Block quotes are the other primary way to break up long passages of text common to this site. 

By default, a blockquote will appear in the right column, at a slightly larger size. We've built in a number of additional style classes that can be used to change this default behavior. 

To use them, you'll need to switch into the 'Text' tab of the editor, and write a little bit of html. Look for the blockquote, it will be in some html that looks something like:

`<blockqute> Hello, I'm a Blockquote. </blockquote>`

Change that, to this:

`<blockqute class="left"> Hello, I'm a Blockquote. </blockquote>`

And the blockquote will now be in the left column instead of the right. By changing the class, you can effect a number of different styles. 

| class  | effect  |
|---|---|
|   | With no class defined, will display in right column.  |
| left  | Moves to left column  |
|  center | Spans both columns.   |
| script  | Switches to italic serifed font.  |
|  large | Increases size 2x  |
|  xlarge | Increases size  3x |
|  xxlarge | Increases size 4x  |

