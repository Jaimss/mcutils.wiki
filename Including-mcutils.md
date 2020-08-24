## How to Include
[![Stable Release](https://img.shields.io/github/v/release/jaimss/mcutils?color=brightgreen&label=stable)](https://github.com/Jaimss/mcutils/releases) [![Latest Release](https://img.shields.io/github/v/release/jaimss/mcutils?color=ffaa00&include_prereleases&label=latest)](https://github.com/Jaimss/mcutils/releases)
- Platform:
    - `bungee` for Bungeecord Development
    - `bukkit` for Bukkit Development

### Gradle
###### For Releases (will be fine in most cases):
```gradle
repositories {
    maven { url 'https://repo.jaims.dev/repository/maven-releases/' }
}
```
###### For Snapshots (If you need to use experimental features for some reason):
```gradle
repositories {
    maven { url 'https://repo.jaims.dev/repository/maven-snapshots/' }
}
```
###### Finally, add the dependency.
```gradle
dependencies {
    implementation 'dev.jaims.mcutils:PLATFORM:VERSION'
}
```
### Maven
###### For Releases (will be fine in most cases):
```xml
<repository>
  <id>jaims-releases</id>
  <url>https://repo.jaims.dev/repository/maven-releases/</url>
</repository>
```
###### For Snapshots(if you need to use experimental features):
```xml
<repository>
  <id>jaims-releases</id>
  <url>https://repo.jaims.dev/repository/maven-snapshots/</url>
</repository>
```
###### Finally, add the dependency:
```xml
<dependency>
    <groupId>dev.jaims.mcutils</groupId>
    <artifactId>PLATFORM</artifactId>
    <version>VERSION</version>
</dependency>
```