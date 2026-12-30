# Totem Excavation

**0.1.17 · Minecraft 26.4** · [GitHub Releases](https://github.com/Yunitrish006006/TotemExcavation/releases) · [更新紀錄](CHANGELOG.md)

## 安裝與操作

用戶端與伺服器請使用 Minecraft 26.4、Java 25 以上、Fabric Loader 0.20.1 以上，以及對應 26.4 的 [Fabric API](https://modrinth.com/mod/fabric-api)。需安裝 TotemCore，建議使用 [0.7.25](https://github.com/Yunitrish006006/TotemCore/releases/tag/v0.7.25)，相容範圍為 `>=0.7.23 <0.8.0`。將 `totem-excavation-0.1.17.jar` 和必要模組放進 `mods`，升級時請移除同模組的舊檔。

1. 主手拿著同一把採掘槌，蹲下並依序左鍵點擊兩個可採掘方塊，設定範圍的兩個角。
2. 放開蹲下鍵，在範圍內按左鍵開始採掘。蹲下再點任一角即可清除選區。
3. 手持鋤頭對成熟作物按右鍵，可收割並預留一份種植物重新播種。

Totem Excavation owns seven area-mining hammers: wood, stone,
copper, iron, gold, diamond and netherite. It requires Fabric API and
TotemCore on Minecraft 26.4 with Java 25.

All hammers use `totem:excavation/<tier>_hammer`. The module does not register
or migrate any `blossom:*` identifiers.

## Controls

Selection is held on the exact hammer stack in the main hand.

- Sneak + left-click an eligible block to set Corner A.
- Sneak + left-click another eligible block to set Corner B.
- Click the same incomplete corner, or either corner of a complete selection,
  to clear the whole selection.
- With a complete selection, click any other eligible block to restart Corner A
  and clear Corner B.
- Left-click normally inside a complete selection to start bounded server-side
  excavation.
- Right-click a mature crop with any hoe to harvest and replant it. This uses the
  normal loot table and Fortune enchantment, reserves one planting item, and
  costs one point of hoe durability. Wheat, carrots, potatoes, beetroot, nether
  wart and cocoa are supported.
- Right-click is never consumed by the hammer, so vanilla offhand use remains
  available.

Selection attacks are cancelled client-side before crack progress, then validated
against server-owned state before changing the selected hammer. Client rendering
only displays the local player's selection outline.
