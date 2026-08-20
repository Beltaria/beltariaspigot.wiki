# BeltariaSpigot

A Minecraft 1.8.8 server fork built on [PandaSpigot](https://github.com/hpfxd/PandaSpigot),
focused on PvP correctness, crash and dupe fixes, and performance.

## Documentation

- **[Configuration reference](Configuration)** — all 149 options in `pandaspigot.yml`,
  with defaults and descriptions
- **[Commands](Commands)** — the 4 commands this fork adds
- **[Javadoc](https://beltaria.github.io/beltariaspigot/beltariaspigot-api/latest/)** — the plugin API
- **[What the API adds](https://beltaria.github.io/beltariaspigot/)** — everything this fork adds
  on top of PandaSpigot, deep-linked into the javadoc

## Using the API in a plugin

The API is published to [Beltaria/beltariaspigot](https://github.com/Beltaria/beltariaspigot). The server
itself is private; the API is just interfaces.

```kotlin
repositories {
    maven("https://raw.githubusercontent.com/Beltaria/beltariaspigot/main/") {
        content { includeGroup("net.beltaria") }
    }
}

dependencies {
    compileOnly("net.beltaria:beltariaspigot-api:1.8.8-R0.1-SNAPSHOT")
}
```

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.
