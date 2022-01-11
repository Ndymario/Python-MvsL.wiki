# File Formats

This page will document all of the formattings for using external files. 

## Animations

Animation files make use of the `JSON` format and the program uses different name/value pairs (or values for short) to load the properties of an animation file.

### MetaData

All Animation files **must** have the MetaData values supplied or the Program will not accept the file as valid!

* `creator`: The author of the file. This is used in several menus throughout the game.
* `name`: The name of the character the Animations apply to. Does not need to be an existing character.
* `set_count`: The number of `sets` in the file. If only some of your animations are loading, ensure this value is correct
* `border_color`: The hex value for the border color surrounding your sprite in your sprite sheet. This color will be ignored by the program when parsing your image file.
* `is_playable`: A flag that determines if this Animation file is for a player.
* `has_sounds`: A flag that tells the program to look for custom sound files.
* `has_keys`: A flag that tells the program to look for custom `keys`.
***

### Sets

Sets are the heart of an Animation file. A `set` is how you define an Animation and the `key` required to trigger this animation.

A set is a collection of name/value pairs that define how and when your animation should be loaded.

If a name/value pair is missing, the program will assign a default value. It is highly recommended that you define all of these values yourself.

Note: This list contains the name and its default value to the right.

* `x_start | 0`: X-Coordinate in your image file where the top right corner of your sprite's border is located.
* `y_start | 0`: Y-Coordinate in your image file where the top right corner of your sprite's border is located.
* `border | width:0, height:0`: List that contains border widths & heights for each frame of animation. You need a width/height for every frame of animation this set uses.
* `frames | 1`: Number of frames this set's animation contains.
* `loops | false`: A flag that tells the program if the animation should loop when it reaches the last frame, or if it should hold the last frame until the next animation is called.
* `key | null`: A list of keys that trigger this animation. Setting this to `null` will mean this animation is called when no keys are currently being applied.
* `combine_keys | false`: A flag that tells the program if the keys in the key list are a key combination or if each key in the list can trigger this animation.
* `sounds | null`: Sound that is played in with this set. Setting this to `null` means no sound will play.

### Sound Sets

A sound set is a name/value pair that defines the name of a sound and its directory. 

This will be **ignored** if the `has_sounds` flag is set to false.

Example of defining a sound

`"[name]":path/to/sound`

The directory will be searched relatively, meaning that it will be searched inside of the directory where the Animation file is located.

### Key Sets

[TODO]