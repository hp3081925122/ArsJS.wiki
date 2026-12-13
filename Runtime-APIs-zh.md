# 运行时工具 API（Runtime APIs）

> 语言：[English](Runtime-APIs) | **简体中文**

## `ArsMana` — 魔力、魔符与魔宠进度

```js
ArsMana.get(entity)
ArsMana.getMax(entity)
ArsMana.set(entity, 120)
ArsMana.add(entity, 50)
ArsMana.remove(entity, 30)
ArsMana.getRegen(player)
ArsMana.getReserve(entity) / ArsMana.setReserve(entity, 0.25)
ArsMana.getBookTier(entity) / ArsMana.setBookTier(entity, 3)
ArsMana.getGlyphBonus(entity) / ArsMana.setGlyphBonus(entity, 5)

// 已解锁魔符与魔宠管理（自动同步至客户端）
ArsMana.hasGlyph(player, 'ars_nouveau:glyph_explosion')
ArsMana.unlockGlyph(player, 'ars_nouveau:glyph_explosion')
ArsMana.forgetGlyph(player, 'ars_nouveau:glyph_explosion')
ArsMana.unlockAllGlyphs(player)
ArsMana.getKnownGlyphs(player)
ArsMana.ownsFamiliar(player, 'ars_nouveau:familiar_drygmy')
ArsMana.unlockFamiliar(player, 'ars_nouveau:familiar_drygmy')
ArsMana.getUnlockedFamiliars(player)
```

## `ArsSource` — 源质网络与魔源方块

```js
ArsSource.findAvailable(level, pos, 6)
ArsSource.hasNearby(level, pos, 6, 500)
ArsSource.take(level, pos, 6, 500)        // 默认带粒子流
ArsSource.take(level, pos, 6, 500, false) // 关闭粒子流
ArsSource.send(level, pos, 6, 250)        // 返回实际注入量

// 直接读写指定坐标源质容器
ArsSource.getTileSource(level, pos)
ArsSource.getTileMaxSource(level, pos)
ArsSource.setTileSource(level, pos, 5000)
ArsSource.addTileSource(level, pos, 200)
ArsSource.removeTileSource(level, pos, 200)
```

## `ArsSpell` — 法术构筑、主动施放与物品槽位读写

```js
const spell = ArsSpell.of([
  'ars_nouveau:glyph_projectile',
  'ars_nouveau:glyph_harm',
  'ars_nouveau:glyph_amplify'
])
  .name('奥术飞弹')
  .color('#9933FF')
  .sound('ars_nouveau:fire_family')
  .build()

// 让生物/玩家施放（第三个参数决定是否消耗魔力，默认 false）
ArsSpell.cast(player, spell, false)
// 直接对目标实体或方块结算
ArsSpell.resolveOnEntity(player, targetEntity, spell)
ArsSpell.resolveOnBlock(level, player, blockPos, spell)

// 读写法术书、羊皮纸、魔杖上的法术
ArsSpell.hasCaster(itemStack)
ArsSpell.setItemSpell(itemStack, spell)       // 当前槽位
ArsSpell.setItemSpell(itemStack, spell, 2)    // 指定槽位
ArsSpell.getItemSpell(itemStack)
ArsSpell.getItemSpell(itemStack, 2)
```

## `ArsRegistry` / `ArsColor` / `ArsCrushOutput`

```js
ArsRegistry.getAllGlyphIds()
ArsRegistry.getAllRitualIds()
ArsRegistry.getAllPerkIds()
ArsRegistry.getAllSoundIds()
ArsRegistry.setGlyphCost('ars_nouveau:glyph_harm', 30)
ArsRegistry.setGlyphEnabled('ars_nouveau:glyph_explosion', false)
ArsRegistry.setGlyphTier('ars_nouveau:glyph_blink', 3)

ArsColor.fromHex('#FF8800')
ArsColor.rgb(255, 136, 0)
ArsCrushOutput.of('minecraft:diamond', 0.25, 2)
```
