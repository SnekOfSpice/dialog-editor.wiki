`InlineEvaluator` is not a dedicated class. It is simply any node you can add to LineReader to make it more reactive to the gamestate.

# Evaluated tags

In any text line, you can type in tags with `<`. Two of these are `<func:` and `<arg:`. When a line gets read, and an evaluator has been set, the LineReader will attempt to replace those tags with the return values of those functions or the string representations of those variables. (This also  means you could theoretically just call any function in the middle of the text by returning `""`.)

If you have tracked quests or stats, this can be used to e.g. dynamically tell the player how many mushrooms they already have collected.

## Getting text completion
To assist with entering these tags, you can open the Config window in the File menu.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/3b1cbf46-e176-4aba-b186-85c8b2a45ce4)

Enter the paths to the script(s) - or scene(s) holding them - which you want to use for inline evaluation, and the text field will prompt you with appropriate members of those scripts.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/fa78455b-095c-4a62-b49c-a96cd30a40d3)



Currently only text completion for function names, not their arguments, is implemented.

# Setting up the InlineEvaluator node

The node itself only needs to have a script with variables and functions. Add it to the same scene as the LineReader, drag it to the exported variable, and you're good to go.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/1d72231f-d5fe-4873-b726-f4202449deef)


