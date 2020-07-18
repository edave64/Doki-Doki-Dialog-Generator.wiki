[Help](./Version-1.5:-Dokumentation) / Toolbox

# Toolbox

<img align="right" src="https://raw.githubusercontent.com/edave64/Doki-Doki-Dialog-Generator/release-electron/docs/vertical.png" title="The toolbox in vertical mode" alt="Vertical toolbox">

The toolbox is the primary way to interact with the generator.

It's location is based on the size of your screen. It can either be on the right or bottom, depending on where ever it will waste the least screen space.

![Horizontal panel](https://raw.githubusercontent.com/edave64/Doki-Doki-Dialog-Generator/release-electron/docs/horizontal.png 'The panel in horizontal mode')

## Parts

![Parts](https://raw.githubusercontent.com/edave64/Doki-Doki-Dialog-Generator/release-electron/docs/toolbox_parts.png 'The panel in horizontal mode')

### The toolbar

The toolbar contains 4 buttons:

- 'A' (Add): this opens the [Add character panel](./Version-1.5:-Add-Panel)
- 'B' (Background): this opens the [Backgrounds panel](./Version-1.5:-Backgrounds-Panel)
- 'C' (Credits): Exactly what it sounds like. Lists the credits for the tool and all assets.
- 'D' (Download): Creates the final render and downloads it.

Since clicking on 'A', 'B' or 'C' opens other panels, they forcefully clear the current [selection](./Version-1.5:-Selection).

### The Panels

This shows you a lot of options, depending on context. The following types of panels exist:

- [General](./Version-1.5:-General-Panel): This panel is shown if no object is selected and panel is selected in the toolbar. You can force it to be displayed by clicking on an empty part of the preview image, or clicking twice on 'A', 'B' or 'C'
- [Add Character](./Version-1.5:-Add-Panel): This panel is shown when you click on 'A'. It can be used to add objects to the scene.
- [Backgrounds](./Version-1.5:-Backgrounds-Panel): This panel is shown when you click on 'B'. Here, you can select and configure the background of the scene.
- [Credits](./Version-1.5:-Credits-Panel): This panel is shown when you click on 'C'. It shows the sources of all assets used.
- [Character](./Version-1.5:-Character-Panel): This panel is shown when you select a character and allows to configure it.
- [Sprite](./Version-1.5:-Sprite-Panel): This panel is shown when you select a sprite and allows to configure it.
