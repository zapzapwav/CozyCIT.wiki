# Installation

## 1. The mod

Pick the file for your Minecraft version and loader:

- **NeoForge** — `CozyCIT-neoforge-1.21.1-<version>.jar` into `mods`
- **Fabric** — `CozyCIT-fabric-1.21.1-<version>.jar` into `mods`, **plus [Fabric API](https://modrinth.com/mod/fabric-api)**
- **Forge**, Minecraft **1.20.1** only — `CozyCIT-forge-1.20.1-<version>.jar` into `mods`

## 2. The packs

The mod converts packs; without them it has nothing to convert. At minimum you need **both** Mizuno packs:

| Pack | Download |
|---|---|
| Mizuno's 16 Craft — **CIT pack** | [bit.ly/3U0AKdL](https://bit.ly/3U0AKdL) (JE CIT 1.19.4-1.1) |
| Mizuno's 16 Craft — **regular resource pack** | [bit.ly/42vM980](https://bit.ly/42vM980) (JE 1.20-1.0) |

Both are Mizuno's own download links from the [official site](https://mizunomcmemo.blogspot.com/). The site's own download page is currently broken, which is why they're linked directly here.

**The pack's Minecraft version doesn't matter.** The mod reads the files directly rather than loading them as a resource pack, and both are verified working on 1.21.1.

**Why the regular pack too?** Several CIT furniture pieces reuse textures from the regular pack. Without it those pieces fall back to vanilla textures and look wrong. Enabling the regular pack as your active resource pack is also the easiest way to get the look the furniture was drawn for — but that's optional, it only has to be *present*.

Other supported packs are optional — see **[[Supported Packs]]**.

## 3. Where the folder is

Drop the `.zip` files into `resourcepacks`. No need to unzip them:

| Launcher | Path |
|---|---|
| Vanilla launcher | `%appdata%\.minecraft\resourcepacks` (Windows) · `~/Library/Application Support/minecraft/resourcepacks` (macOS) · `~/.minecraft/resourcepacks` (Linux) |
| CurseForge app | Right-click the instance → *Open Folder* → `resourcepacks` |
| Prism / MultiMC | Select the instance → *Folder* → `.minecraft/resourcepacks` |
| Modrinth App | Instance → *Open folder* → `resourcepacks` |

You do **not** need to activate the packs in the in-game pack menu. The mod reads them from the folder directly, so it also doesn't matter if the menu marks a pack as made for another version or doesn't list it at all.

## 4. Restart

The mod scans for packs once, while the game is loading. **Adding a pack while the game is running has no effect** — restart Minecraft after you add or remove packs.

## Checking it worked

Open the creative inventory: there should be a **Cozy CIT** tab with a column of pack tabs on its left side. In survival, open a **furniture workbench** and the furniture is listed there.

With **JEI** or **EMI**, type `@cozy` in the search box to see everything from this mod.

If nothing appears, the game will tell you in chat when you join a world, and **[[Troubleshooting]]** covers the rest.
