# PlayerEcho

I’m building a Minecraft mod that lets you spar with one bot or lead a whole squad into battle.

![PlayerEcho gameplay showing reinforcements arriving through portals, a close-range duel and a wind charge jump](playerecho.webp)

**Minecraft Java 1.21.11 on Fabric**

[YouTube](https://www.youtube.com/@non-contextual)

### How I test the bots

In one four-minute duel, I landed a 10-hit combo. The bot’s longest was six. It still beat me with 14.9 HP left.

I record each fight tick by tick so I can see what the bot was looking at, when it raised its shield and why a swing missed. I use human duels to tune reaction times and aiming errors.

### How they move

My pathfinder weighs the cost of a detour against building a bridge. If the bot chooses to build, it looks down, sneaks backwards and places blocks one by one. The bot controls the mouse and keys. Minecraft handles the physics.

### PlayerEcho Kit Protocol

The [kit protocol](https://github.com/non-contextual/playerecho-kits-unstablesmp/blob/main/spec/kit-protocol-v1.md) and its examples are public. The main mod isn’t on GitHub yet.

This [example kit](https://github.com/non-contextual/playerecho-kits-unstablesmp/blob/main/data/unstablesmp/playerecho/kits/example_variant.json) locks one armor slot and randomizes the rest. You can check your own kit with the [validator](https://github.com/non-contextual/playerecho-kits-unstablesmp/blob/main/tools/validate.py).
