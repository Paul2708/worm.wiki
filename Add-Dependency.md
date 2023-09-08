You can use the following snippets to include worm as a dependency directly.

> At this point, I want to thank Chojo ([@rainbowdashlabs](https://github.com/rainbowdashlabs)) for letting me use their Sonartype Nexus instance! ❤️ 

**Maven**
```xml
<repository>
    <id>eldonexus</id>
    <url>https://eldonexus.de/repository/maven-public/</url>
</repository>

<dependency>
    <groupId>de.paul2708</groupId>
    <artifactId>worm</artifactId>
    <version>0.0.1</version>
</dependency>
```

**Gradle**
```kotlin
repositories {
    maven("https://eldonexus.de/repository/maven-public/")
}

dependencies {
    implementation("de.paul2708:worm:0.0.1")
}
```
