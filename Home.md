# The Wiki

discordia-components is a [Discordia](https://github.com/SinisterRectus/Discordia/) 2.x extension that when required, it injects and patches some classes which in turn provide you the capabilities of creating [Message Components](https://discord.com/developers/docs/interactions/message-components), such as buttons and select menus. This extension depends on yet another extension [discordia-interactions](https://github.com/Bilal2453/discordia-interactions) which offers enables receiving and sending [Interactions](https://discord.com/developers/docs/interactions/receiving-and-responding), so whenever you encounter an `Interaction` object, that's where you should look for its documentations.

Here you will see various tutorials and documentations about everything you need.

## Tutorials

TODO

## Topics

- [[the-module]]; Explains the entry point.
- [[Input-resolution]]; Refer to this anytime you see `-Resolvable` type.

## New Classes

- [[Components]] (the builder)
- [[Component]] (abstract class)
- [[Button]]
- [[SelectMenu]]

## Patched Classes

- [[Client]] (to provide waitComponent)
- [[TextChannel]] (to provide sending and receiving components)
- [[Message]] (to provide editing and reading components)

## New Events

None. Only used event is `interactionCreate` provided by [discordia-interactions](https://github.com/Bilal2453/discordia-interactions). You can also use `client:waitFor()` as a shortcut.
