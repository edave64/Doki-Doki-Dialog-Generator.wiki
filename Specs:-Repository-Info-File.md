The `repo.json` is a file that contains meta-information about a pack. Things like what is the name people will see in the list of content packs, who made the art, what images are used to preview the pack, etc. You can think about the separation like this: All the information you can see in the content-pack list, the information that you can see before activating the pack is in the `repo.json`. Everything that is actually technically needed to make the pack work is in `index.json`.

# Objects

## Root

The root object of a `repo.json` contains these elements:

* `pack`: An object of type [Pack](#pack). Describes a single content pack. This property 
* ``
