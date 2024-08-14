# No-Code Approaches
There are two ways to get a first project up and running. The **template** and the **demo**.

## Template
Upon [downloading the plugin](https://github.com/SnekOfSpice/dialog-editor/wiki/Get-the-plugin), create a folder in ``res://`` called ``game``. Then, drag all of the files contained in ``addons/diisis/templates/visual_novel`` into that new folder. This is now a blank state of a project that you can get started in. 

Check out [Setting up the visual novel template](https://github.com/SnekOfSpice/dialog-editor/wiki/Setting-up-the-visual-novel-template) to make sure the project runs correctly.

## Demo
Alternatively, if you want a project that already includes things such as backgrounds and choices to use as reference, consider the demo.
In the [main branch](https://github.com/SnekOfSpice/dialog-editor/tree/main), you will find the `game` [folder](https://github.com/SnekOfSpice/dialog-editor/tree/main/game). Contained within, there is a basic project you can use and adapt to make your own visual novel without any coding experience.

# Learning DIISIS

Head over to the [Quick Start Guide](https://github.com/SnekOfSpice/dialog-editor/wiki/Quick-Start-Guide-%E2%80%90-Editor-Overview) to get a feeling for the dialog editor.

# Visual Novel Structure
Regardless of if you use the main branch demo or the template, the structure is (largely) the same. This section explains all the different folders and scenes contained within.

## autoloads

The demo project comes with some autoload singletons.

### const
`CONST` is a simple container that holds paths to all of your assets. All asset types are defined by a root they all have to share, and their name within that root folder. If you want to add more screens, backgrounds, sounds, sfx, or stages, this is where you reference them.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/813c9e8c-589c-4cba-b583-62a641978d92)

If you declare new assets here, they have to be a character-exact match (but not case-exact) to the string you pass in the provided functions in DIISIS.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/bbf51f19-cde4-4454-9915-f60ff03e599b)
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/8424e8ea-d1d0-4c90-8b7a-9603efa95086)



### game_world, options and sound
These are not really meant to be drilled into. Feel free to look around, but you don't need to adapt them.

## backgrounds
Backgrounds are .png or .tscn files that can be switched to with certain [instructions](https://github.com/SnekOfSpice/dialog-editor/wiki/Line-Type:-Instruction) in DIISIS.

## cg
CG is a visual novel-specific term for typically full-screen renders. Pretty!

## characters
`character.tscn` is a class to display a character in your visual novel. They are used in `game_stage.tscn`. For your own characters, make sure to adapt the `character_name` variable of the individual characters!

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/b3bd2394-183b-4943-9902-4369442e6cd2)

These names correspond to the names declared in the character dropdown within DIISIS.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/cb588767-d78d-4cc8-8558-d36327853bd2)


Within the `sprites` folder, you will find all the emotions that the characters in the demo express. They correspond to the respective dropdowns too. The naming scheme for character sprites is `[character name]-[emotion name]`, and the individual dropdowns (e.g. amber-emotion) are named `[character name]-emotion`. The ``character.gd`` script will automatically find the correct sprites if you follow these conventions within the project.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/dfc299aa-660b-4a16-ab91-408d75120055)
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/f61f8ce7-2521-4fd0-a607-7bc429f06093)

## diisis_integration
This folder comes exclusively with the plugin when you download it. It includes some files to make your life easier. ``instructions.json`` can be imported in the [Instructions window](https://github.com/SnekOfSpice/dialog-editor/wiki/Line-Type:-Instruction#creating-instructions) and will automatically include a few helpful instructions for your visual novel. The other two scripts are used for the same purpose but they're referenced where they need to be already, so no need to touch them.

## screens
Screens are like menus. Only one of them can be active at a time, and they can be closed with escape or mouse input. Here you have e.g. an options menu or the content warning notice.

## sounds
Folder for music and other SFX. Don't forget to reference them in `CONST`.

## stages
Stages are the big changes. In the demo, you get the main menu, and game stages.

### game_stage
If you adapt the demo, and add more features, you might want to look into `game_stage.gd`. It has two functions for serialization and deserialization respectively. So if you have some game element in this stage that needs to persist between save states, this is where you handle it.

Furthermore, the game stage comes with an option between two styles of text box placement. ToBottom places the text box statically at the bottom of the screen. ToCharacter lets the text appear next to the respectively speaking character.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/fb4e74e2-05d5-4f42-a95f-a4ee90c90599)


## visuals
A folder I use for various icons, fonts, themes, etc.

## DIISIS instructions
Call these with [instruction lines](https://github.com/SnekOfSpice/dialog-editor/wiki/Line-Type:-Instruction) to do typical visual novel stuff.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/d0d61a62-4d8a-49c0-ab6d-bfb7f3a9dffb)

- black_fade: fades to black. use `fade_in` or `fade_out` of `0.0` to instantly snap to/from black.
- hide_cg: hides any active CG
- play_sfx: plays SFX of that same name
- set_background: sets visual background
- set_bgm: sets background music
- set_text_style: switches the text style (ToBottom or ToCharacter)
- show_cg: shows a CG. `continue_dialog_through_cg` determines if the CG is overlaid completely and blocks the dialog, or only blocks characters and background, with the UI still visible (has to be cleared with hide_cg then)
