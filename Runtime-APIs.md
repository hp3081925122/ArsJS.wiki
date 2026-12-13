# Runtime APIs

> Language: **English** | [简体中文](Runtime-APIs-zh)

## `ArsMana` — Mana, Glyphs & Familiars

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

// Glyph & Familiar progression (auto-synced to client)
ArsMana.hasGlyph(player, 'ars_nouveau:glyph_explosion')
ArsMana.unlockGlyph(player, 'ars_nouveau:glyph_explosion')
ArsMana.forgetGlyph(player, 'ars_nouveau:glyph_explosion')
ArsMana.unlockAllGlyphs(player)
ArsMana.getKnownGlyphs(player)
ArsMana.ownsFamiliar(player, 'ars_nouveau:familiar_drygmy')
ArsMana.unlockFamiliar(player, 'ars_nouveau:familiar_drygmy')
ArsMana.getUnlockedFamiliars(player)
```

## `ArsSource` — Source Network & Source Tiles

```js
ArsSource.findAvailable(level, pos, 6)
ArsSource.hasNearby(level, pos, 6, 500)
ArsSource.take(level, pos, 6, 500)        // with particles (default true)
ArsSource.take(level, pos, 6, 500, false) // without particles
ArsSource.send(level, pos, 6, 250)        // returns actual amount sent

// Direct block entity / capability manipulation
ArsSource.getTileSource(level, pos)
ArsSource.getTileMaxSource(level, pos)
ArsSource.setTileSource(level, pos, 5000)
ArsSource.addTileSource(level, pos, 200)
ArsSource.removeTileSource(level, pos, 200)
```

## `ArsSpell` — Spell Building, Casting & Item Slots

```js
const spell = ArsSpell.of([
  'ars_nouveau:glyph_projectile',
  'ars_nouveau:glyph_harm',
  'ars_nouveau:glyph_amplify'
])
  .name('Arcane Bolt')
  .color('#9933FF')
  .sound('ars_nouveau:fire_family')
  .build()

// Cast from entity (consumeMana defaults to false)
ArsSpell.cast(player, spell, false)
// Resolve immediately on entity or block
ArsSpell.resolveOnEntity(player, targetEntity, spell)
ArsSpell.resolveOnBlock(level, player, blockPos, spell)

// Read / write spell on spell books, parchments, wands, etc.
ArsSpell.hasCaster(itemStack)
ArsSpell.setItemSpell(itemStack, spell)       // current slot
ArsSpell.setItemSpell(itemStack, spell, 2)    // specific slot
ArsSpell.getItemSpell(itemStack)
ArsSpell.getItemSpell(itemStack, 2)
```

## `ArsRegistry`, `ArsColor`, `ArsCrushOutput`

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
