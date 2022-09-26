To use the plugin in your own project, you can use it directly with the maven command or you can configure your maven project to use it.

## Commands

To run the plugin's goals without updating your project configuration you can run: `mvn fr.lehtto.maven.plugins:servermc-maven-plugin:0.0.2:GOAL`, with `GOAL` replaced by the goal you want to execute.

You can pass some configuration arguments (configuration name prefixed with *-D*): e.g. to change the server directory: `-DserverDirectory=target/serverFolder`

## Configuration

You can configure the plugin in your project. To do that, you have to update the *build* section of your `pom.xml` to add the plugin.

```xml
<project>
  // Your project configuration ...
  <build>
    <plugins>
      // Other plugins ...
      <plugin>
        <groupId>fr.lehtto.maven.plugins</groupId>
        <artifactId>servermc-maven-plugin</artifactId>
        <version>0.0.2</version>
      </plugin>
    </plugins>
  </build>
</project>
```