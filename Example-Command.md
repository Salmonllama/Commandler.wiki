Below you will find an example command using Commandler.
***
```java
package studio.spiderling.exampleBot.commands;

import java.util.Arrays;
import java.util.List;

import studio.spiderling.Commandler.Command;
import org.javacord.api.event.message.MessageCreateEvent;

public class ExampleCommand extends Command {
    @Override
    public String Name() { return "Example Command"; }
    @Override
    public List<String> Aliases() { return Arrays.asList("example", "ex"); }
    @Override
    public String Description() { return "An example command"; }
    @Override
    public String Usage() { return "example <arguments>"; }
    @Override
    public List<String> Permissions() { return Arrays.asList("none", "READ_MESSAGES", "BOT_OWNER"); }
    @Override
    public String Category() { return "Example Commands"; }

    @Override
    public void onCommand(MessageCreateEvent event, String[] args) {
        String response;

        if (args.length > 0) {
            response = String.join(" ", args);

            sendResponse(response);
            return;
        }

        response = "Welcome to the Commandler framework!";
        sendResponse(response);
    }
}
```