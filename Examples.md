## Commands

* /MyPluginBase
* /MyPluginBase admins
* /MyPluginBase admins add <string playername>
* /MyPluginBase admins remove|delete <string playername>

`@Command(value = "MyPluginBase", description = "There will be description", usage = "How use command?", alias = {"ALIAS", "YAAY"})`

`public class TestCommand implements ICommand {`

    CommandSender commandSender;
    CommandExecutor commandExecutor;

    @Override
    public boolean execute(CommandExecutor commandExecutor, CommandSender commandSender, String[] args, boolean isSubCommand) {
        this.commandSender = commandSender;
        this.commandExecutor = commandExecutor;

        if(isSubCommand)
            return false;
        return false;
    }

    @Command(value = "admins", description = "Show online admins")
    public class AdminsCommand implements ISubCommand {

        @Override
        public void actionDefault(String[] args) {
            
            if(args.length > 0)
                //Entered incorrect parameter (no add|remove)
            
            //Print online admins
        }

        @Command("add")
        public void addAdmin(String adminName) {

        }

        @Command(value = "remove", alias = {"delete"})
        public void removeAdmin(String adminName) {

        }

    }
`}`

## Events

`public class TestEvent implements Listener {`

    @EventHandler
    public void playerJoinEvent(PlayerJoinEvent event) {
        System.out.println(event.getPlayer().getName() + " joined to the game.");
    }

`}`