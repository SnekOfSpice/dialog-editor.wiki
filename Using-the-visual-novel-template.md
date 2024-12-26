# Template
I've used DIISIS in several personal projects ([ex1](https://snekofspice.itch.io/curse-you-entropia) [ex2](https://snekofspice.itch.io/she-was-swallowed-by-the-sun) [ex3](https://snekofspice.itch.io/growing-up)). This template will give you the same game structure as those visual novels, so you don't have to hassle with any coding.

Upon [downloading the plugin](https://github.com/SnekOfSpice/dialog-editor/wiki/Get-the-plugin), create a folder in ``res://`` called ``game``. Then, drag all of the files contained in ``addons/diisis/templates/visual_novel`` into that new folder. The contents of this folder already contain a minimum project so you can see how a DIISIS file controls the flow of dialogue.

Check out [Setting up the visual novel template](https://github.com/SnekOfSpice/dialog-editor/wiki/Setting-up-the-visual-novel-template) to make sure the project runs correctly.

# Learning DIISIS

Head over to the [Quick Start Guide](https://github.com/SnekOfSpice/dialog-editor/wiki/Quick-Start-Guide-%E2%80%90-Editor-Overview) to get a feeling for the dialog editor.

# Visual Novel Structure
This section explains all the different folders and scenes contained within.

## autoloads

The demo project comes with some autoload singletons.

### const
`CONST` is a simple container that holds paths to all of your assets. All asset types are defined by a root they all have to share, and their name within that root folder. If you want to add more screens, backgrounds, sounds, sfx, or stages, this is where you reference them.

![grafik](https://github.com/user-attachments/assets/fa0d8e86-04e1-4270-9865-11e9f6772edb)

If you declare new assets here, they have to be a character-exact match (but not case-exact) to the string you pass in the provided functions in DIISIS.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/bbf51f19-cde4-4454-9915-f60ff03e599b)
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/8424e8ea-d1d0-4c90-8b7a-9603efa95086)



### game_world, options and sound
These are not really meant to be drilled into. Feel free to look around, but you don't need to adapt them.

``Options`` determines the default behavior for settings though.

![grafik](https://github.com/user-attachments/assets/f587dcdf-4060-478f-9578-40cc7b75c89c)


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

![grafik](https://github.com/user-attachments/assets/199b3f83-2c97-49b4-a815-5606f6bc0956)
