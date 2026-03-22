# Vyn – InteractiveStuff Wiki

**InteractiveStuff** is a client-side Fabric mod for Minecraft 1.21.10+ that adds immersive, interactive behaviors to items and blocks in first-person view — think animated held items, reactive note blocks, sculk sensors, lanterns, and much more. First-person mode is strongly recommended for the best experience.

Starting in **0.7**, InteractiveStuff introduces **Vyn** — a built-in scripting engine that lets resource pack creators script item rendering and behavior in any way they want, with no Java required. This wiki documents the VynAPI: all the types, functions, and statements available to you in a Vyn script.

> **Requires:** Fabric API · **Optional:** Mod Menu, YACL (for config UI)
> **Download:** [Modrinth](https://modrinth.com/mod/interactivestuff) · **Discord:** [Join here](https://discord.gg/8Ap2gGaKbw)

---

## Getting Started

Scripts interact with the game through **VynTypes** — objects that represent in-game data like the player, blocks, sounds, and more. Each type exposes a set of **VynFunctions** you can call in your scripts. Vyn uses `make` to declare variables, `check` for conditionals, `cycle` for loops, and `task` for functions.

## Notes to take care off
- To add Pack IDs add before `file/pack file name` for functions!
- ALWAYS keep the interactiveStuff resource pack before any other resource pack at the bottom if it's using IS's scripts
- It's not a First person animation MOD it's an 1ST Person Item Interaction Mod which currently supports Punchy!
---

```
~ Basic example: tint the held item based on the block you're standing on
make block player.getSteppingBlock()
make item player.getMainHandItem()
check block.hasBlockTag("minecraft:logs") do
    item.setColor(139, 90, 43)
end
```

---

## Type Reference

| Type | Description |
|------|-------------|
| [`Block`](Block) | A block in the world — state, position, light, and properties |
| [`InteractiveStuffConfig`](InteractiveStuffConfig) | Read current mod configuration values at runtime |
| [`ItemModel`](ItemModel) | A renderable item model with full transform, color, and component control |
| [`Key`](Key) | Utility for resolving Minecraft translation keys |
| [`ModLoader`](ModLoader) | Query loaded mods, resource packs, and game version |
| [`Player`](Player) | The local player — position, health, held items, movement state, and sounds |
| [`Position`](Position) | An integer X/Y/Z coordinate in the world |
| [`Sound`](Sound) | A sound with ID, volume, pitch, and optional position |
| [`World`](World) | The current world — blocks, biomes, time, dimension, and colors |

---

## Global Functions & Statements

| Name | Description |
|------|-------------|
| [`importScript`](Global-Functions#importscriptpackid-script) | Import a reusable Vyn script library |
| [`excludeScript`](Global-Functions#excludescriptpackid-script) | Disable an active script |
| [`debugText`](Global-Functions#debugtexttext) | Display debug text on screen |
| [`getDelta`](Global-Functions#getdelta) | Get normalized frame delta time |
| [`wait`](Global-Functions#wait-ticks-do--end) | Execute code after a tick delay |

## Events

| Name | Description |
|------|-------------|
| [`onTick`](Global-Functions-&-Statements#ontick) | Called every game tick |
| [`onSwingHand`](Global-Functions-&-Statements#onswinghand) | Called when the player swings their hand |
| [`onPlaySound`](Global-Functions-&-Statements#onplaysound-takes-sound) | Called when the game plays a sound |
| [`onItemUpdate`](Global-Functions-&-Statements#onitemupdate-takes-itemrendered) | Called every render frame for each item being rendered |
| [`onKeyPress`](Global-Functions-&-Statements#onkeypress-takes-keyinput) | Called when a key is pressed |
---

## Script Libraries

| Library | Description |
|---------|-------------|
| [`Physics Engine`](physics-lib) | Spring-based item sway reacting to movement, camera, and wind |