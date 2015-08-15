# Commands
### Conditions

1. Every command class must implement **ICommand**.
2. Class must have **Command** annotation.
3. Methods what are SubCommands must have **Command** annotation.
4. Inner class (SubCommand Class) must implement **ISubCommand**.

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
