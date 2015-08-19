# Commands
### Conditions

1. Every command class must implement **ICommand**.
2. Class must have **Command** annotation.
3. Methods what are SubCommands must have **Command** annotation.
4. Inner class (SubCommand Class) must implement **ISubCommand** and **Command** annotation.
5. Inner class (SubCommand Class) must be public!

### Annotations 
(_Star is requiement_)

@Command(*value, description, usage, alias)

### Interfaces
ICommand
`boolean execute(CommandExecutor commandExecutor, CommandSender commandSender, String[] args, boolean isSubCommand);`

ISubCommand
`void actionDefault(String[] args);`

### Usage
_For usage looks to [Examples](Examples)_

When you writing methods as subcommands, you can write only paramaters what you need.

`@Command(value="remove", usage="/cmd remove <player> <amount>")`
`void remove(String whatRemove, int amoutOfRemove) {`

`} `

If user enter second parameter as String('123a'), He will got error (123a isn't number)
If user enter more than two parameters, he receive annotation USAGE message (not for SubCommandClass).

