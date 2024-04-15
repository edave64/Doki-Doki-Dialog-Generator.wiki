This is version 1 of the content pack file. It was used by from DDDG 1.5 onwards. Even though DDDG 2.0 brought with it [Version 2 Content Packs](./Specs:-V2), version 1 is still fully supported, and is easier if you are trying to add a very simple character or an extension to one of the main characters (Monika, Sayori, Natsuki, Yuri, regular MC (not the concept one), Chad MC, FeMC, and Amy)

This version could only have one character or an extension to one character, and has some limitations that were lifted in V2. It is however also a lot simpler.

This document describes the index.json of such a pack. For the repo.json, [see here](./Specs:-Repository-Info-File).

If you are not familiar with the JSON format, read the [JSON Primer](./Specs:-JSON-Primer) first.

If you are not sure whether a index.json is version 1 or version 2, see if it contains `"version": 2` in the root object. If it does, it's not version 1 ;)

# Base concepts

The words "image" and "sprite" mean the same in this document.

A V1 content pack contains a single character. A character is made up of images of heads and images of the body.

The heads are divided into head groups, which group different head positions, since not all head sprites might fit onto every body sprite. [Consider how Monika's head images for when she is looking straight ahead would not fit her body when she is leaning to the side](https://github.com/edave64/Doki-Doki-Dialog-Generator/assets/361185/fc3ccd51-b0fe-4ff0-8d08-ae7ddee10e08).

The body images are grouped into poses. A pose can either be one static image, a collection of images that can be switched between (Variants), or be split into left and right images that are shown at the same time and can be swapped by the user independently of each other. Every pose belongs to a style. In left-right poses every combination of left and right images should seamlessly fit together. Each of the variation of a pose or the left-right images are called a pose part.

A style is a group of poses, generally by outfit. This grouping is not for preventing incompatibilities, but for convenience. It allows users to play around with poses without accidentally changing the outfit. One styles that all dokis have is "uniform", which is the school uniform. Most also have an outfit "casual".

Any style, pose, pose part, head and head group can be marked as NSFW. In DDDG 1.5, these NSFW worked dynamically. They would appear if the NSFW setting is active and would disappear if it was turned of. It however turned out to be lot of code required to make this work. So in DDDG 2, NSFW settings are now only considered when the pack is first loaded. If the NSFW setting is true, these assets will be included, if the setting is off, they will be excluded, but it won't change dynamically.

# Objects

## Root

The root object of the index.json contains the following key-value-pairs:

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"$schema"</code></td>
<td>String</td>
<td>Should always have the value "https://raw.githubusercontent.com/edave64/doki-doki-dialog-generator-pack-format/master/src/v1/schema.json". This contains a machine readable version of this specification and helps your editor with suggestions and detecting errors</td>
</tr>
<tr>
<td><code>"packId"</code></td>
<td>String</td>
<td>The unique identifier of your pack. It is used internally to distinguish packs from each other. It can look however you want, but it should end with ".[Your username]". E.g., packs that I've made all end with ".edave64". That way packs from different authors should never have the same id. It should only contain letter, numbers dots, minus and underscores.</td>
</tr>
<tr>
<td><code>"id"</td>
<td>String</td>
<td>The character id. This identifies a character. This can be anything, but only the lowercase letters, numbers, dots, minus and underscores. To extend an existing character, check the <a href="#character-table">character table</a>.</td>
</tr>
<tr>
<td><code>"internalId"</code></td>
<td>String</td>
<td>⚠️ Don't use this. It's not used anymore. It used to be used to find the chibi, but not any longer. Just use the "chibi" key.</td>
</tr>
<tr>
<td><code>"folder"</code></td>
<td>String</td>
<td>The folder in which the images for this character are located. I suggest setting this to "./" and not to touch it. That will make it so all images are searched for in the same folder as the index.json. If this is set incorrectly DDDG might not find your images.</td>
</tr>
<tr>
<td><code>"chibi"</code></td>
<td>String</td>
<td>The image that is used in the "Add" tool in DDDG to create the character. </td>
</tr>
<tr>
<td><code>"styles"</code></td>
<td>Array of <a href="#styles">Style</a> objects</td>
<td>The styles of the character</td>
</tr>
<tr>
<td><code>"heads"</code></td>
<td><a href="#head-group">Head group</a> object or an array of strings</td>
<td>The groups of heads a character has. The key is an arbitrary string that is the name of the head group. If the value is an array, those are paths to the head images (relative to the root <code>folder</code>-property). </td>
</tr>
<tr>
<td><code>"poses"</code></td>
<td>Array of <a href="#pose">Pose</a> objects</td>
<td>The poses of the character</td>
</tr>
</tbody>
</table>

## Style

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"name"</code></td>
<td>String</td>
<td>The internal name of the style. The poses will use this string to refer to this style</td>
</tr>
<tr>
<td><code>"label"</code></td>
<td>String</td>
<td>Text that will be shown in DDDG when hovering over this style in the style-list</td>
</tr>
<tr>
<td><code>"nsfw"</code></td>
<td>Boolean</td>
<td>Indicates if this style should be hidden outside of nsfw-mode</td>
</tr>
</tbody>
</table>

## Head Group

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"all"</code></td>
<td>An array of either strings or <a href="#nsfw-able-image">NSFW-able images</a></td>
<td>The paths to the head images</td>
</tr>
<tr>
<td><code>"folder"</code></td>
<td>String</td>
<td>The folder that the paths in <code>"all"</code> are inside</td>
</tr>
<tr>
<td><code>"nsfw"</code></td>
<td>Boolean</td>
<td>Indicates if all heads of this group should be hidden outside of nsfw-mode</td>
</tr>
</tbody>
</table>

## Pose

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"name"</code></td>
<td>String</td>
<td></td>
</tr>
<tr>
<td><code>"style"</code></td>
<td>String</td>
<td></td>
</tr>
<tr>
<td><code>"compatibleHeads"</code></td>
<td>Array of strings</td>
<td></td>
</tr>
<tr>
<td><code>"nsfw"</code></td>
<td>Boolean</td>
<td>Indicates if the pose should be hidden outside of nsfw-mode</td>
</tr>
</tbody>
</table>

There are three types of poses, and depending on which one you are working with, they have different properties. One pose cannot combine the properties below. (Technically, DDDG2 will accept mixed poses, since its pose system is more powerful, but it will confuse actual DDDG 1. If you need more layers, just use the [V2](./Specs:-V2) format)

Static poses have only one image:

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"static"</code></td>
<td>String</td>
<td>The path to the image. There won't be anything about this pose that can be configured.</td>
</tr>
</tbody>
</table>

Variant poses have multiple images:

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"variant"</code></td>
<td>An array of either strings or <a href="#nsfw-able-image">NSFW-able images</a></td>
<td>The path to the images of this pose. The user will see a "Variant" selector to switch between images.</td>
</tr>
</tbody>
</table>

Split poses have multiple images for their left and right side. The images will be painted on top
of each other by DDDG, with the left image first and the right above it. Technically, they don't
actually have to correspond to the left and right side of the character, but since you can't change
the name of the selectors in DDDG 1, it would be confusing to use these properties for something
else.

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"left"</code></td>
<td>An array of either strings or <a href="#nsfw-able-image">NSFW-able images</a></td>
<td>The path to the images of this pose. The user will see a "Left" selector to switch between images.</td>
</tr>
<tr>
<td><code>"right"</code></td>
<td>An array of either strings or <a href="#nsfw-able-image">NSFW-able images</a></td>
<td>The path to the images of this pose. The user will see a "Right" selector to switch between images.</td>
</tr>
</tbody>
</table>

## NSFW-able image

<table>
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>"img"</code></td>
<td>String</td>
<td>The path to the image</td>
</tr>
<tr>
<td><code>"nsfw"</code></td>
<td>Boolean</td>
<td>Indicates if the image should be hidden outside of nsfw-mode</td>
</tr>
</tbody>
</table>

# Character table

<table>
  <tr>
    <th>Character</th>
    <th>id</th>
    <th>style id</th>
    <th>pose id</th>
    <th>head groups</th>
  </tr>
  <!-- Monika -->
  <tr>
    <td rowspan="4">Monika</td>
    <td rowspan="4">ddlc.monika</td>
    <td rowspan="2">uniform</td>
    <td>normal</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>leaned</td>
    <td>sideways</td>
  </tr>
  <tr>
    <td>old</td>
    <td>old</td>
    <td>- N/A -</td>
  </tr>
  <tr>
    <td>glitch</td>
    <td>glitch</td>
    <td>- N/A -</td>
  </tr>
  <!-- Sayori -->
  <tr>
    <td rowspan="6">Sayori</td>
    <td rowspan="6">ddlc.sayori</td>
    <td rowspan="2">uniform</td>
    <td>normal</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>sideways</td>
    <td>sideways</td>
  </tr>
  <tr>
    <td rowspan="2">casual</td>
    <td>normal_causal (*⚠️)</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>crossed_arms_casual</td>
    <td>sideways</td>
  </tr>
  <tr>
    <td>old</td>
    <td>old</td>
    <td>- N/A -</td>
  </tr>
  <tr>
    <td>glitch</td>
    <td>glitch</td>
    <td>- N/A -</td>
  </tr>
  <!-- Natsuki -->
  <tr>
    <td rowspan="5">Natsuki</td>
    <td rowspan="5">ddlc.natsuki</td>
    <td rowspan="2">uniform</td>
    <td>normal</td>
    <td>straight, sideways, turnedAway</td>
  </tr>
  <tr>
    <td>crossed_arms</td>
    <td>straight, sideways, turnedAway</td>
  </tr>
  <tr>
    <td rowspan="2">casual</td>
    <td>normal_causal (*⚠️)</td>
    <td>straight, sideways, turnedAway</td>
  </tr>
  <tr>
    <td>crossed_arms_casual</td>
    <td>straight, sideways, turnedAway</td>
  </tr>
  <tr>
    <td>glitch</td>
    <td>glitch</td>
    <td>- N/A -</td>
  </tr>
  <!-- Yuri -->
  <tr>
    <td rowspan="7">Yuri</td>
    <td rowspan="7">ddlc.yuri</td>
    <td rowspan="5">uniform</td>
    <td>normal</td>
    <td>straight, sideways</td>
  </tr>
  <tr>
    <td>sideways</td>
    <td>straight, sideways</td>
  </tr>
  <tr>
    <td>stabbing</td>
    <td>- N/A -</td>
  </tr>
  <tr>
    <td>glitching</td>
    <td>- N/A -</td>
  </tr>
  <tr>
    <td>dragon</td>
    <td>- N/A -</td>
  </tr>
  <tr>
    <td rowspan="2">casual</td>
    <td>normal_causal (*⚠️)</td>
    <td>straight, sideways</td>
  </tr>
  <tr>
    <td>hairplay_casual</td>
    <td>straight, sideways</td>
  </tr>
  <!-- MC -->
  <tr>
    <td rowspan="8">MC</td>
    <td rowspan="8">ddlc.fan.mc2</td>
    <td rowspan="2">uniform-yellow</td>
    <td>normal</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>crossed_arms</td>
    <td>straight</td>
  </tr>
  <tr>
    <td rowspan="2">uniform-red</td>
    <td>normal_red</td>
    <td>straight_red</td>
  </tr>
  <tr>
    <td>crossed_arms_red</td>
    <td>straight_red</td>
  </tr>
  <tr>
    <td rowspan="2">casual-yellow</td>
    <td>casual</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>crossed_arms_casual</td>
    <td>straight</td>
  </tr>
  <tr>
    <td rowspan="2">casual-red</td>
    <td>casual_red</td>
    <td>straight_red</td>
  </tr>
  <tr>
    <td>casual_crossed_arms_red</td>
    <td>straight_red</td>
  </tr>
  <!-- MC (Chad) -->
  <tr>
    <td rowspan="8">MC (Chad)</td>
    <td rowspan="8">ddlc.fan.mc_chad</td>
    <td rowspan="2">uniform-yellow</td>
    <td>normal</td>
    <td>straight, straight_closed</td>
  </tr>
  <tr>
    <td>youknowihadto</td>
    <td>straight, straight_closed</td>
  </tr>
  <tr>
    <td rowspan="2">uniform-red</td>
    <td>normal_red</td>
    <td>straight_red, straight_closed</td>
  </tr>
  <tr>
    <td>youknowihadto_red</td>
    <td>straight_red, straight_closed</td>
  </tr>
  <tr>
    <td rowspan="2">casual-yellow</td>
    <td>normal_casual</td>
    <td>straight, straight_closed</td>
  </tr>
  <tr>
    <td>youknowihadto_casual</td>
    <td>straight, straight_closed</td>
  </tr>
  <tr>
    <td rowspan="2">casual-red</td>
    <td>normal_casual_red</td>
    <td>straight_red, straight_closed</td>
  </tr>
  <tr>
    <td>youknowihadto_casual_red</td>
    <td>straight_red, straight_closed</td>
  </tr>
  <!-- FeMC -->
  <tr>
    <td rowspan="24">FeMC</td>
    <td rowspan="24">ddlc.fan.femc</td>
    <td rowspan="2">uniform-sh-yellow</td>
    <td>normal</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>crossed_arms</td>
    <td>straight</td>
  </tr>
  <tr>
    <td rowspan="2">uniform-lh-yellow</td>
    <td>normal_long_hair</td>
    <td>straight_lh</td>
  </tr>
  <tr>
    <td>crossed_arms_long_hair</td>
    <td>straight_lh</td>
  </tr>
  <tr>
    <td rowspan="2">uniform-sh-hetero</td>
    <td>normal_hetero</td>
    <td>straight_hetero</td>
  </tr>
  <tr>
    <td>crossed_arms_hetero</td>
    <td>straight_hetero</td>
  </tr>
  <tr>
    <td rowspan="2">uniform-lh-hetero</td>
    <td>normal_long_hair_hetero</td>
    <td>straight_hetero_lh</td>
  </tr>
  <tr>
    <td>crossed_arms_long_hair_hetero</td>
    <td>straight_hetero_lh</td>
  </tr>
  <tr>
    <td rowspan="2">uniform_strict-sh-yellow</td>
    <td>uniform_normal</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>uniform_crossed_arms</td>
    <td>straight</td>
  </tr>
  <tr>
    <td rowspan="2">uniform_strict-lh-yellow</td>
    <td>uniform_normal_long_hair</td>
    <td>straight_lh</td>
  </tr>
  <tr>
    <td>uniform_crossed_arms_long_hair</td>
    <td>straight_lh</td>
  </tr>
  <tr>
    <td rowspan="2">uniform_strict-sh-hetero</td>
    <td>uniform_normal_hetero</td>
    <td>straight_hetero</td>
  </tr>
  <tr>
    <td>uniform_crossed_arms_hetero</td>
    <td>straight_hetero</td>
  </tr>
  <tr>
    <td rowspan="2">uniform_strict-lh-hetero</td>
    <td>uniform_normal_long_hair_hetero</td>
    <td>straight_hetero_lh</td>
  </tr>
  <tr>
    <td>uniform_crossed_arms_long_hair_hetero</td>
    <td>straight_hetero_lh</td>
  </tr>
  <tr>
    <td rowspan="2">casual-sh-yellow</td>
    <td>casual_normal</td>
    <td>straight</td>
  </tr>
  <tr>
    <td>casual_crossed_arms</td>
    <td>straight</td>
  </tr>
  <tr>
    <td rowspan="2">casual-lh-yellow</td>
    <td>casual_normal_long_hair</td>
    <td>straight_lh</td>
  </tr>
  <tr>
    <td>casual_crossed_arms_long_hair</td>
    <td>straight_lh</td>
  </tr>
  <tr>
    <td rowspan="2">casual-sh-hetero</td>
    <td>casual_normal_hetero</td>
    <td>straight_hetero</td>
  </tr>
  <tr>
    <td>casual_crossed_arms_hetero</td>
    <td>straight_hetero</td>
  </tr>
  <tr>
    <td rowspan="2">casual-lh-hetero</td>
    <td>casual_normal_long_hair_hetero</td>
    <td>straight_hetero_lh</td>
  </tr>
  <tr>
    <td>casual_crossed_arms_long_hair_hetero</td>
    <td>straight_hetero_lh</td>
  </tr>
  <!-- Amy -->
  <tr>
    <td rowspan="8">Amy</td>
    <td rowspan="8">ddlc.fan.amy2</td>
    <td rowspan="4">uniform</td>
    <td>normal</td>
    <td>straight, straight_broken_glases</td>
  </tr>
  <tr>
    <td>folded_hands_up</td>
    <td>straight, straight_broken_glases</td>
  </tr>
  <tr>
    <td>folded_hands_down</td>
    <td>straight, straight_broken_glases</td>
  </tr>
  <tr>
    <td>hands_on_glasses</td>
    <td>straight</td>
  </tr>
  <tr>
    <td rowspan="4">casual</td>
    <td>normal-casual</td>
    <td>straight, straight_broken_glases</td>
  </tr>
  <tr>
    <td>folded_hands_up-casual</td>
    <td>straight, straight_broken_glases</td>
  </tr>
  <tr>
    <td>folded_hands_down-casual</td>
    <td>straight, straight_broken_glases</td>
  </tr>
  <tr>
    <td>hands_on_glasses-casual</td>
    <td>straight</td>
  </tr>
</table>

*⚠️: These poses have typos that were made in DDDG 1. Since the whole point is for DDDG 1 files to keep working, these typos are preserved forever.
