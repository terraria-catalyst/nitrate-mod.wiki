> [!WARNING]
> The **Nitrate developer wiki** details information for an *unreleased* version of Nitrate. Versions before Nitrate 0.4 are compiled as regular tModLoader mods, while Nitrate 0.4 and after are instead distributed as a fork of tModLoader.

---

**Nitrate** versions 0.4 and above are developed as a fork of [tModLoader](https://github.com/tModLoader/tModLoader) (often referred to internally by Nitrate as **Terraria.ModLoader**).

# Project Architecture

Nitrate is split into three significant components:
- **Terraria.ModLoader.Setup**,
- **Terraria.ModLoader**,
- and **Nitrate**.

## Terraria.ModLoader.Setup

> [!NOTE]
> For instructions on how to use the setup tool to set up a Nitrate developer environment, please see [TODO](TODO).

---

A significantly-modified hard fork of the [tModLoader setup tool](https://github.com/tModLoader/tModLoader/tree/1.4.4/setup), **Terraria.ModLoader.Setup** is tool used for preparing a Nitrate development workspace.

## Terraria.ModLoader

The basis for the actual tModLoader fork, **Terraria.ModLoader** is the name Nitrate uses to refer to tModLoader components internally and is comprised of tModLoader source projects like **tModPorter** and **tModBuildTools** (both of which may be eventually subject to refactoring in Nitrate) as well as the patched **Terraria**, **ReLogic**, and eventually **FNA.Core** projects.

## Nitrate

The **Nitrate** component itself is separate from Terraria.ModLoader. While Terraria.ModLoader provides and implements the Nitrate API, the Nitrate project is just the publishable tModLoader mod that handles installation Nitrate on a user's machine.