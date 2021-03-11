Every server instance uses what is called a "template" this is a folder which contains your server. ServerInstances will clone this or save it depending on the setting each time the API calls to make a new instance.

So lets start with making an Example template.
We add all our plugins and worlds into ServerInstances/instances/templates/Example

Now we have to add our template-configuration.yml into the same location as our server jar
```yaml
# The MOTD of the server from this template.
motd: "This is my example server instance template"

# If the server should have the restricted bungeecord option.
restricted: false

# The internal name of this template.
name: "example"

# Set the exact port to run this template on.
port: 25571

# Total memory allocation pool of this template's servers.
# M = mb G = gb
xmx: "512M"

# Startup memory allocation pool of this template's servers.
# M = mb G = gb
xms: "256M"

# The jar name to look for and execute.
jar-name: "paper.jar"

# If the server should save so ServerInstance can start it again as it left off.
save: false

# Add additional command arguments.
command-arguments: []
```
The save feature will remember the server. Good for something like a Creative or Factions server. Where as not saving it would be for like a hub or minigame where the server doesn't need to remember changes to the world.

And lastly the template needs to have the ServerInstancesBootloader jar in the plugins folder to allow for ServerInstances on the Bungeecord to control the Spigot server. https://github.com/Skungee/ServerInstancesBootloader/releases