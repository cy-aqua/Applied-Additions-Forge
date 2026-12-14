# Applied Additions (Forge Edition)

> **Forge + Java 21 Fork Notice**
>
> This repository (`cy-aqua/Applied-Additions-Forge`) is a **Minecraft 1.12.2 Forge (`14.23.5.2860`) + Java 21 + GameFixerUpper (RFB)** adaptation fork of [FormlessDragon/Applied-Additions](https://github.com/FormlessDragon/Applied-Additions) (`v1.0.2`), licensed under **LGPL-3.0**.
>
> ### Requirements
> - Minecraft `1.12.2` + Forge `14.23.5.2860`
> - Java 21 + RetroFuturaBootstrap (RFB) + GameFixerUpper (`lwjgl3ify`) + MixinBooter
> - [Applied-Energistics-2-Supergiant-Forge](https://github.com/cy-aqua/Applied-Energistics-2-Supergiant-Forge) (`modid: ae2`)
>
> ### Key Fork Changes vs Upstream `v1.0.2`
> 1. **Java 21 Bytecode (`major 65.0`)**: Replaced the two Java 22 unnamed `_` lambda parameters (`GuiAssemblerMatrix`, `ModGuiHandler`) and compiled with `--release 21`.
> 2. **Forge FML Discovery**: Changed `META-INF/MANIFEST.MF` `ModType` from `CRL` (Cleanroom-only) to `FML`.
> 3. **Shared `ae2.shadow.fastutil` Relocation**: Relocated all `it.unimi.dsi.fastutil.*` bytecode references to `ae2.shadow.fastutil.*` (matching `Applied-Energistics-2-Supergiant-Forge` and `AppliedCompatibility`, without bundling duplicate fastutil classes) so `KeyCounter` / `Object2LongMap.Entry` interop in `TileAssemblerMatrixCrafter`, `TileAdvCraftingBlock`, and `ImportExportCardHandler` never throws `ClassCastException` and uses Supergiant's fastutil 8.5.x ABI.
> 4. **LWJGL3/SDL Compatibility**: Made Windows desktop notification handle lookup in `WindowsShellNotifier` reflective so environments without GLFW/Cleanroom `lwjglx` degrade gracefully without errors.
> 5. **Wireless Universal Terminal Import/Export Card Support**: Registered `import_card` and `export_card` via `WirelessTerminalUpgradeHelper.addUpgradeToAllTerminals(..., 1)` and generalized `ImportExportGuiHooks` to all `AEBaseGui` wireless terminal hosts so `WirelessUniversalTerminalItem` (and all its tabs) supports Import/Export Cards.

---

An addon mod of Applied Energistics 2 Supergiant.

## Infinity Cells

The mod registers exactly one item, `<ae2additions:infinity_cell>`, and does not add a recipe for it. Each stack stores
its configured AE keys in NBT. The built-in cobblestone and water variants, as well as variants returned by the
CraftTweaker API, are separate NBT stacks of this same item and are listed in the mod creative tab and JEI.

```zenscript
import mods.ae2additions.InfinityCell;
import mods.ae2additions.AEKeyHelper;
import mods.ae2additions.KeyList;

// The first argument is an NBT variant name; no new Forge item is registered.
InfinityCell.register("infinity_iron", [<minecraft:iron_ingot>]);

// Mixed item and fluid keys.
InfinityCell.register("infinity_iron_redstone_water",
    [<minecraft:iron_ingot>, <minecraft:redstone>],
    [<liquid:water>]);

// Item NBT is part of the AE key (1.12.2 uses the legacy NBT form).
InfinityCell.register("infinity_potion",
    AEKeyHelper.item("minecraft:potion", "{Potion:\"minecraft:long_night_vision\"}"));

// KeyList is useful when keys are assembled incrementally.
InfinityCell.register("infinities_cell",
    KeyList.create().add(<minecraft:diamond>).add(<liquid:water>));
```

## Integrated
* [GlodBlock/ExtendedAE](https://github.com/GlodBlock/ExtendedAE): integrated Quantum Computer behavior with partial code reuse under the LGPL-3.0 License.
* [pedroksl/AdvancedAE](https://github.com/pedroksl/AdvancedAE): integrated Wireless Hub, Wireless Connector, Assembler Matrix behavior with partial code reuse under the LGPL-3.0 License;

## Credits

Thanks to Team Applied Energistics, AlgorithmX2, the upstream AE2 contributors, and everyone involved in the original project:
[AppliedEnergistics/Applied-Energistics-2](https://github.com/AppliedEnergistics/Applied-Energistics-2).
