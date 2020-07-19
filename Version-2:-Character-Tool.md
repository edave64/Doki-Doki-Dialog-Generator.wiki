[Help](./Version-2:-Dokumentation) / [Toolbox](./Version-2:-Toolbox) / Character tool

# The character tool

![The character tool](https://user-images.githubusercontent.com/361185/87854938-6f7a3e80-c915-11ea-9801-5670ceffd1bc.png 'The character tool')

This panel allows you manipulate characters that have already been [added to scene](./Version-2:-Add-Tool). The panel is shown once a character is [selected](./Version-2:-Selection).

## Pose

Here, you can customize the look of the character. For each of these options, the `<` button selects the previous and the `>` the next option. Clicking the button in middle brings you to a list with preview image for each possible selection. For example, for heads, this list could look like this:

![The head selection list](https://user-images.githubusercontent.com/361185/87855021-e8799600-c915-11ea-8a04-6d4515d0d935.png 'The head selection list')

Clicking the back button in these lists brings you back to the character panel.

Each of the following options may or may not be visible, depending on context:

### Style

Here, you can select different outfits, eye colors and hairstyles, for the characters that have them. That list view is slightly different than for the others. It looks like this:

![The style selection list](https://user-images.githubusercontent.com/361185/87855013-e1eb1e80-c915-11ea-8673-737f7c763ad8.png 'The style selection list')

### Pose

Selects the body position of the character. Depending on the character other features like alternate outfits and eye colors are represented as different poses.

If a character only has one pose, this selector is not shown.

### Head

Selects the head graphic of the character. This means usually different facial expressions and sometimes head positions.

If a pose only supports a single or no heads, this selector is not shown.

### Sub-poses

These are options for the current pose.

#### Left and Right

This is most common variant of sub-poses. They allow you to select different positions for the left and right arm of the character. (From your perspective)

#### Variant

Some poses just have more general variants then left and right arm positions. You can use this option to move between them.

## Position

### Move freely?

This determines if the characters will be positioned in predefined, game accurate character slots or be freely moveable across the screen. This doesn't just define the behavior of the rest of the section, but also the drag-and-drop behavior.

### Character slots

These are positions that the actual game uses to positions it's characters. The available slots are, from left to right: `4-1`, `3-1`, `2-1`, `4-2`, `center`, `4-3`, `2-2`, `3-3`, `4-4`.

These the first number represents the number of characters in the scene, the second the position within that group. So `4-3` is the position of the third character in a group of four. `2-1` is the position of the first character in a group of two. There is no `3-2`, as it's the same as `center`.

The arrow buttons will move the character to the next position left or right of the current one.

The combo box in the middle of the arrow buttons allows you to directly select the position you want, as well as see the position the character currently has.

### Freely moving

![The free move section](https://user-images.githubusercontent.com/361185/87873319-e91b3680-c9c0-11ea-86a6-71d0cb993704.png 'The free move section')

In this mode, you can freely decide the position of the character.

Note: The size of the image in total 1280 in width and 720 in height.

### X

The horizontal position of the character.

### Y

The vertical position of the character. Note that the character graphics do not contain the full body and cut off somewhere at the upper legs.

### Width

The width of the character. If "Lock ratio?" is active, the height will be adjusted accordingly.

### Height

The height of the character. If "Lock ratio?" is active, the width will be adjusted accordingly.

### Lock ratio?

Preserve the aspect ratio of the image when changing the width or height. This prevents the character from being stretched or squashed.

## Layer

These buttons allow you to move the character ahead or behind other objects.

### &#10515;

Moves the character to be behind all other objects.

### &#8595;

Moves the character to be behind the next lower object.

### &#8593;

Moves the character to be ahead of the next higher object.

### &#10514;

Moves the character to be ahead all other objects.

### In front?

Objects that are set as "In front?" will always be above objects that aren't, regardless of what you do with the arrow buttons. This is to keep the characters and sprites by default always behind the UI elements.

## Opacity

A value from 0 (fully transparent) to 100 (fully opaque).

## Close up

Doubles the size of the character, making it look like they are closer to the screen.

## Flip

Flips the character horizontally.

## Delete

Removes the character from the scene.
