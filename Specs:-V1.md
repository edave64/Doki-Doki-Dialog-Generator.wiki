This is version 1 of the content pack file. It was used by from DDDG 1.5 onwards. Even though DDDG 2.0 brought with it [Version 2 Content Packs](./Specs:-V2), version 1 is still fully supported, and is easier if you are trying to add a very simple character or an extension to one of the main characters (Monika, Sayori, Natsuki, Yuri, regular MC (not the concept one), Chad MC, FeMC, and Amy)

This version could only have one character or an extension to one character, and has some limitations that were lifted in V2. It is however also a lot simpler.

This document describes the index.json of such a pack. For the repo.json, [see here](./Specs:-Repository-Info-File).

If you are not familiar with the JSON format, read the [JSON Primer](./Specs:-JSON-Primer) first.

If you are not sure whether a index.json is version 1 or version 2, see if it contains `"version": 2` in the root object. If it does, it's not version 1 ;)

# Objects

## Root

The root object of the index.json contains the following key-value-pairs:

- "$schema": Should always a string with the value "https://raw.githubusercontent.com/edave64/doki-doki-dialog-generator-pack-format/master/src/v1/schema.json". This contains a machine readable version of this specification and helps your editor with suggestions and detecting errors.
- "packId": The unique identifier of your pack. It is used internally to distinguish packs from each other. It can look however you want, but it should end with ".[Your username]". E.g., packs that I've made all end with ".edave64". That way packs from different authors should never have the same id. It should only contain letter, numbers dots, minus and underscores.
- "id": The character id. This identifies a character. This can be anything, but only the lowercase letters, numbers, dots, minus and underscores. To extend an existing character, check the [character table](#character-table).
- "internalId": Don't use this. It's not used anymore. It used to be used to find the chibi, but not any longer. Just use the "chibi" key.
- "folder": The folder in which the images for this character are located. I suggest setting this to "./" and not to touch it. That will make it so all images are searched for in the same folder as the index.json. If this is set incorrectly DDDG might not find your images.
- "chibi": The image that is used in the "Add" tool in DDDG to create the character.
- "styles": An array of [Style](#styles) objects.
- "heads": An object with an arbitrary text as key and strings with the 
- "poses"

# Character table
