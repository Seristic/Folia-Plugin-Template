# Folia Plugin Template

This template provides a starting point for creating Minecraft plugins compatible with both Paper and Folia servers.

## Features

- Gradle build system with centralized configuration in `gradle.properties`
- Support for both Paper and Folia servers
- Custom Gradle tasks for running Folia server with your plugin
- Java toolchain configuration for JDK 21 (or as specified in properties)

## Usage

1. Copy this template directory to a new location
2. Update the following files:
   - `settings.gradle`: Change the project name
   - `gradle.properties`: Update group, version, and other properties
   - `src/main/resources/plugin.yml`: Update plugin name, description, main class
3. Add your plugin code in `src/main/java`

## Available Gradle Tasks

- `./gradlew build` - Build the plugin
- `./gradlew runServer` - Run Paper server with the plugin
- `./gradlew runFoliaServer` - Run Folia server with the plugin
- `./gradlew downloadFoliaServer` - Download the Folia server jar
- `./gradlew prepareFoliaRun` - Prepare the Folia server environment

## Configuration

Key properties in `gradle.properties`:
- `group` - Maven group ID (usually your package name)
- `version` - Plugin version
- `javaVersion` - Java version to use (defaults to 21)
- `minecraftVersion` - Minecraft version
- `paperApiVersion` - Paper API version
- `foliaVersion` - Folia server version

## Tips

- Ensure your plugin.yml includes `folia-supported: true` to work with Folia servers
- Test your plugin with both Paper and Folia to ensure compatibility
- Use the Paper API docs for development guidance
