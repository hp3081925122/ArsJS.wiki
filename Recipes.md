# Recipes (All 18 Schemas)

> Language: **English** | [简体中文](Recipes-zh)

All 18 Ars Nouveau 5.x recipe types are supported under `event.recipes.ars_nouveau.*` inside `ServerEvents.recipes(event => { ... })`.

## Core Crafting & Spell Recipes

```js
ServerEvents.recipes(event => {
  // 1. Enchanting Apparatus
  // (result, reagent, pedestalItems[, sourceCost[, keepNbtOfReagent]])
  event.recipes.ars_nouveau.enchanting_apparatus(
    'minecraft:nether_star',
    'minecraft:diamond_block',
    ['ars_nouveau:source_gem', 'ars_nouveau:source_gem', 'minecraft:blaze_rod'],
    2000,
    false
  )

  // 2. Enchantment
  // (pedestalItems, enchantmentId, level[, sourceCost])
  event.recipes.ars_nouveau.enchantment(
    ['minecraft:diamond', 'ars_nouveau:air_essence'],
    'minecraft:sharpness',
    6,
    4000
  )

  // 3. Imbuement Chamber
  // (input, output[, source[, pedestalItems]])
  event.recipes.ars_nouveau.imbuement(
    'minecraft:amethyst_shard',
    'ars_nouveau:source_gem',
    500,
    ['minecraft:lapis_lazuli']
  )

  // 4. Crush Glyph — supports '2x item @ 50%' chance shorthand & replaceOutput
  // (input, outputs[, skipBlockPlace])
  event.recipes.ars_nouveau.crush(
    'minecraft:cobblestone',
    ['2x minecraft:gravel @ 50%', ArsCrushOutput.of('minecraft:flint', 0.25, 2)],
    false
  )

  // 5. Scribe's Table Glyph
  // (output, inputs[, exp])
  event.recipes.ars_nouveau.glyph(
    'ars_nouveau:glyph_harm',
    ['minecraft:iron_sword', 'ars_nouveau:source_gem'],
    27
  )

  // 6. Caster Tome
  // (name, spellGlyphIds[, flavourText[, color[, sound]]])
  event.recipes.ars_nouveau.caster_tome(
    'Flame Bolt',
    ['ars_nouveau:glyph_projectile', 'ars_nouveau:glyph_ignite', 'ars_nouveau:glyph_flare'],
    'Ignites and bursts targets.',
    '#FF5500'
  )
})
```

## Advanced & Ritual Recipes

```js
ServerEvents.recipes(event => {
  // 7. Armor Upgrade: (tier, pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.armor_upgrade(2, ['minecraft:netherite_ingot', 'ars_nouveau:source_gem_block'], 5000)

  // 8. Reactive Enchantment: (pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.reactive_enchantment(['ars_nouveau:spell_parchment', 'minecraft:lapis_block'], 3000)

  // 9. Spell Write: (pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.spell_write(['ars_nouveau:spell_parchment'], 3000)

  // 10. Prestidigitation: (pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.prestidigitation(['ars_nouveau:spell_parchment', 'ars_nouveau:conjuration_essence'], 0)

  // 11. Budding Conversion: (inputBlockId, resultBlockId)
  event.recipes.ars_nouveau.budding_conversion('minecraft:gold_block', 'minecraft:budding_amethyst')

  // 12. Alakarkinos Conversion: (inputBlockId, lootTableId[, weight])
  event.recipes.ars_nouveau.alakarkinos_conversion('minecraft:red_sand', 'minecraft:archaeology/desert_pyramid', 100)

  // 13. Scry Ritual: (augmentTagId, highlightBlockTagId)
  event.recipes.ars_nouveau.scry_ritual('c:ores/diamond', 'c:ores/diamond')

  // 14. Dispel Entity: (entityTypeId, lootTableId[, lootConditions])
  event.recipes.ars_nouveau.dispel_entity('minecraft:witch', 'minecraft:entities/witch')

  // 15. Summon Ritual: (augmentIngredient, mobs[, count[, source]])
  event.recipes.ars_nouveau.summon_ritual(
    'minecraft:emerald',
    ['minecraft:villager*2', { mob: 'minecraft:iron_golem', weight: 1 }],
    3,
    'MOB_LIST'
  )

  // 16–18. Special Shapeless: book_upgrade, potion_flask, dye
  event.recipes.ars_nouveau.book_upgrade('ars_nouveau:apprentice_spell_book', ['ars_nouveau:novice_spell_book', 'minecraft:diamond'])
  event.recipes.ars_nouveau.potion_flask('ars_nouveau:potion_flask', ['ars_nouveau:potion_flask', 'minecraft:potion'])
  event.recipes.ars_nouveau.dye('ars_nouveau:novice_spell_book', ['ars_nouveau:novice_spell_book', '#c:dyes'])
})
```
