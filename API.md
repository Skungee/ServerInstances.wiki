## Usage
```java
public class ExamplePlugin extends JavaPlugin {

	private static ExamplePlugin instance;
	private ServerInstances serverInstances;

	@Override
	public void onEnable() {
		instance = this;
		try {
			serverInstances = new ServerInstances(this);
		} catch (ClassNotFoundException | SQLException | IOException e) {
			e.printStackTrace();
			return;
		}
	}

	public static ExamplePlugin getInstance() {
		return instance;
	}

	public ServerInstances getServerInstances() {
		return serverInstances;
	}

}

```
```java
ExamplePlugin instance = ExamplePlugin.getInstance();
ServerInstances serverInstances = instance.getServerInstances();

String templateName = "Hub";

Optional<Template> optional = serverInstances.getTemplates().stream()
		.filter(template -> template.getName().equals(templateName))
		.findFirst();
if (!optional.isPresent())
	return;
try {
	serverInstances.createInstance(optional.get());
} catch (IOException | IllegalAccessException e) {
	e.printStackTrace();
}
```

## Configurations and templates

Every Bungeecord Plugin that uses ServerInstances must have a serverinstances-configuration.yml shaded into it's resource.
https://github.com/Skungee/ServerInstances/blob/master/src/main/resources/serverinstances-configuration.yml

This allows ServerInstances to read how you want to configure the library.
This configuration will then be loaded into the plugins folder under "ServerInstances" which from there you can edit.

Every template must have the following configuration in it's main directory (where the server jar is located)
https://github.com/Skungee/ServerInstances/blob/master/src/main/resources/template-configuration.yml

And lastly the template needs to have the ServerInstancesBootloader jar in the plugins folder to allow for ServerInstances on the Bungeecord to control the Spigot server.
https://github.com/Skungee/ServerInstancesBootloader

We will extend the API for server management from the Bungeecord side with this bootloader over time.