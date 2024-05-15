# Instructions in the Editor

## Creating Instructions
Instructions are a way of adding other functionality to your dialog besides displaying text. Under the Setup tab, you can find the Instructions window.

![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/bfcdb874-3da1-45c4-9a76-01c132b4d65f)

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
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/0a3f96b6-75d2-48ae-a1ae-66728fca6979)
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/22275ad4-c5d0-4eab-8f4a-9b79189bce98)
![grafik](https://github.com/SnekOfSpice/dialog-editor/assets/69637995/6e9f956b-1133-41a7-8ee1-b14de5b1888b)




## Editing Existing Instructions
In the Instruction window, you can also edit existing instructions. You can rename them, and all Instruction lines will be updated accordingly.
You can also edit the number, names, and types of any arguments. This may lead to errors that you have to fix yourself.


# Instructions in the Parser
As mentioned in the [LineReader Quick Start Guide](https://github.com/SnekOfSpice/dialog-editor/wiki/Quick-Start-Guide-%E2%80%90-LineReader-&-Parser#mandatory-references), to make the instructions do something and the project be able to run, you need to set an `InstructionHandler` node.


## Handling Instructions
The handler node needs to implement ``func execute(instruction_name, args) -> bool:`` to work. See the in-engine documentation (`F1`) of ``InstructionHandler.execute()`` for more detail.

Within the function body, you need to handle calls to the rest of the game architecture yourself.
