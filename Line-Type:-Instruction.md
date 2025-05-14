# Instructions in the Editor

**As of DIISIS 0.6 this page is completely obsolete and I'll rewrite it when I get the chance to**


## Creating Instructions
Instructions are a way of adding other functionality to your dialog besides displaying text. Under the Setup tab, you can find the Instructions window.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/446d5916-484b-4a88-b0b5-e400377023fb)

### Instruction Syntax
If you know GDScript, this will be largely familiar to you. Instructions are made of a name and arguments. All arguments need to be comma-separated within the `(`parentheses`)` behind the name. Instructions with no arguments are permitted.

All arguments receive a typing. By default (if left untyped), they will be cast to strings. Other options are `:float` and `:bool`.

#### Dropdown Typing
Additionally, you can type an argument as [Dropdown](https://github.com/SnekOfSpice/dialog-editor/wiki/Dropdowns).

If you do this, the argument needs to be one of the options of the dropdown. e.g. ``some_inst(arg1:character)`` and character is a dropdown.

You can permit multiple dropdowns as types with a ``||`` separator. ``some_inst(arg1:character||emotion||weather)``. Then, the instruction will be valid as long as the argument is an option in any one of the dropdowns.

### Some examples:

![grafik](https://github.com/user-attachments/assets/fb0d7fdf-4932-4ba8-bc7e-9158b331670b)

### Default

By appending a ``?``, you can declare a default. e.g. ``sfx(name:string, random_pitch:bool?true)``

When writing instructions, to fall back to the default value, use ``*``. e.g. ``sfx(explode, *)`` for Line instructions or ``<call:sfx,explode,*>`` for inline.

## Inserting Instructions
Instructions have two components: The instruction itself and an input lock.

The Instruction has to follow a defined instruction you set in the previous window. The input lock before execution will block the line reader for that many seconds before executing the instruction. Similarly, the input lock after the instruction will block the line reader from going to the next line for that many seconds.
![grafik](https://github.com/user-attachments/assets/cfcd1958-81f8-4d40-b6c6-a80a51077add)


## Editing Existing Instructions
In the Instruction window, you can also edit existing instructions. You can rename them, and all Instruction lines will be updated accordingly.
You can also edit the number, names, and types of any arguments. This may lead to errors that you have to fix yourself. (Argument count or type mismatch.)

![grafik](https://github.com/user-attachments/assets/53c002a8-c7cd-4e1a-b8c8-e57b14cbf2ba)


# Instructions in the Parser
As mentioned in the [LineReader Quick Start Guide](https://github.com/SnekOfSpice/dialog-editor/wiki/Quick-Start-Guide-%E2%80%90-LineReader-&-Parser#mandatory-references), to make the instructions do something and the project be able to run, you need to set an `InstructionHandler` node.


## Handling Instructions
The handler node needs to implement functions with identical signatures to the instructions you declared. See the in-engine documentation (`F1`) of ``InstructionHandler.execute()`` for more detail.

You can also use this button on any instruction to copy the appropriate function signature to your clipboard.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/a71d4d0c-aa76-4b07-ab57-925fb530b05f)

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/752ca02f-b380-4d2f-a6eb-c1fc9d64139e)



Within the function body, you need to handle calls to the rest of the game architecture yourself.

# Reverse Instructions

The function ``go_back()`` in ``LineReader`` and ``Parser`` allows you to go back up the dialogue tree to almost any previous point in time. (Until you hit a Choice).

The "Reverse" toggle determines if the instruction will be executed again as you do this. Personally, I don't use them for scenic transitions like fades-to-black or chapter splash screens, but enable "reverse" for SFX or screen shakes.

If you leave the reverse instruction empty, the regular instruction will be called again. If you want to override it, you can declare a custom instruction to be called instead (doesn't have to be the same function.)

Reverse instructions will ignore the delay before/after execution.

![grafik](https://github.com/user-attachments/assets/c7c433f9-9fd9-49aa-a657-7c0d752a5343)
