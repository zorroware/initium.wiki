This guide assumes you're using [IntelliJ IDEA](https://www.jetbrains.com/idea), and are familiar with Java and JVM configuration.

### JDK
If you don't have Java 16 already, download the corresponding JDK. Use the free [AdoptOpenJDK](https://adoptopenjdk.net/?variant=openjdk16&jvmVariant=hotspot) binaries.

### Building
`./gradlew shadowJar` on UNIX-like systems (e.g. Linux, macOS, *BSD)<br>
`gradlew.bat shadowJar` on Windows

### Refactoring
Chances are, you don't want to keep our package name. A good IDE will have refactoring support.

Refactor the following:
* The package name
* `mainClass` in [the build script](build.gradle.kts)
* `rootProject.name` in [the project settings](settings.gradle.kts)
* `rollingFileName` property in [the Log4j2 configuration](src/main/resources/log4j2.xml)

Test to make sure it builds correctly.

### Configuring
When running your Initium-based bot, it checks for a file named "config.toml" in the current working directory. Copy the TOML below and put it into a new file with that name.
```toml
prefix = "%"
token = "TOKEN"
```

### Running
For maximum performance, run the bot with a command like the following:<br>
`java -Xmx1024m -Xms1024m -jar initium-all.jar`

### Your First Command
#### Creating
In the `command` package, create a new class in one of the categories and make it extend `Command`<br>
In IntelliJ IDEA, press Ctrl + O, and override the `execute` and `getDescription` methods.

In `getDescription`, return what you'd like the help command to display for your command.<br>
In `execute`, enter the following:
```java
messageReceivedEvent.getChannel().sendMessage("Hello, world!").queue();
```

These aren't the only methods you can override. There's quite a few other ways you can customize your command.

#### Registering
Return to the main class. In the method `registerCommands`, enter the following:
```java
COMMANDS.put("mycommand", new MyCommand());
```
Tweak it for your own command, of course.<br>
The string will be what triggers it, so if your prefix is '%', you'd type "%mycommand".

You're all done! Fire up your bot to test it out.