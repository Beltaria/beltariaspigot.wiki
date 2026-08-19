# BeltariaSpigot

A Minecraft 1.8.8 server fork built on [PandaSpigot](https://github.com/hpfxd/PandaSpigot),
focused on PvP correctness, crash and dupe fixes, and performance.

## Documentation

- **[Configuration reference](Configuration)** — all 146 options in `pandaspigot.yml`,
  with defaults and descriptions
- **[Javadoc](https://beltaria.github.io/maven/beltariaspigot-api/latest/)** — the plugin API
- **[What the API adds](https://beltaria.github.io/maven/)** — everything this fork adds
  on top of PandaSpigot, deep-linked into the javadoc

## Using the API in a plugin

The API is published to [Beltaria/maven](https://github.com/Beltaria/maven). The server
itself is private; the API is just interfaces.

```kotlin
repositories {
    maven("https://raw.githubusercontent.com/Beltaria/maven/main/") {
        content { includeGroup("net.beltaria") }
    }
}

dependencies {
    compileOnly("net.beltaria:beltariaspigot-api:1.8.8-R0.1-SNAPSHOT")
}
```

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.
