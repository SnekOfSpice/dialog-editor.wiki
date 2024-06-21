# Instructions in the Editor

## Creating Instructions
Instructions are a way of adding other functionality to your dialog besides displaying text. Under the Setup tab, you can find the Instructions window.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/446d5916-484b-4a88-b0b5-e400377023fb)

### Instruction Syntax
If you know GDScript, this will be largely familiar to you. Instructions are made of a name and arguments. All arguments need to be comma-separated within the `(`parentheses`)` behind the name. Instructions with no arguments are permitted.

All arguments receive a typing. By default (if left untyped), they will be cast to strings. Other options are `:float` and `:bool`.

Some examples:
```
instruction_one()
instruction_two(some_arg)
instruction_three(is_this_real:bool, number:float, untyped, typed:string)
```


## Inserting Instructions
Instructions have two components: The instruction itself and an input lock.

The Instruction has to follow a defined instruction you set in the previous window. The input lock before execution will block the line reader for that many seconds before executing the instruction. Similarly, the input lock after the instruction will block the line reader from going to the next line for that many seconds.
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/e1872c0a-f627-4106-9a23-cefc1ed012a8)
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/201289b7-b542-4c1a-ae49-9d1f3b047881)


## Editing Existing Instructions
In the Instruction window, you can also edit existing instructions. You can rename them, and all Instruction lines will be updated accordingly.
You can also edit the number, names, and types of any arguments. This may lead to errors that you have to fix yourself. (Argument count or type mismatch.)


# Instructions in the Parser
As mentioned in the [LineReader Quick Start Guide](https://github.com/SnekOfSpice/dialog-editor/wiki/Quick-Start-Guide-%E2%80%90-LineReader-&-Parser#mandatory-references), to make the instructions do something and the project be able to run, you need to set an `InstructionHandler` node.


## Handling Instructions
The handler node needs to implement functions with identical signatures to the instructions you declared. See the in-engine documentation (`F1`) of ``InstructionHandler.execute()`` for more detail.

You can also use this button on any instruction to copy the appropriate function signature to your clipboard.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/a71d4d0c-aa76-4b07-ab57-925fb530b05f)

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/752ca02f-b380-4d2f-a6eb-c1fc9d64139e)



Within the function body, you need to handle calls to the rest of the game architecture yourself.
