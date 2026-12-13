# 全量 18 种配方（Recipes）

> 语言：[English](Recipes) | **简体中文**

全部 18 种新生魔艺 5.x 配方均挂载于 `ServerEvents.recipes(event => { event.recipes.ars_nouveau.* })`。

## 核心加工与法术配方（6 种）

```js
ServerEvents.recipes(event => {
  // 1. 附魔装置：(result, reagent, pedestalItems[, sourceCost[, keepNbtOfReagent]])
  event.recipes.ars_nouveau.enchanting_apparatus(
    'minecraft:nether_star',
    'minecraft:diamond_block',
    ['ars_nouveau:source_gem', 'ars_nouveau:source_gem', 'minecraft:blaze_rod'],
    2000,
    false
  )

  // 2. 附魔书配方：(pedestalItems, enchantmentId, level[, sourceCost])
  event.recipes.ars_nouveau.enchantment(
    ['minecraft:diamond', 'ars_nouveau:air_essence'],
    'minecraft:sharpness',
    6,
    4000
  )

  // 3. 灌注室：(input, output[, source[, pedestalItems]])
  event.recipes.ars_nouveau.imbuement(
    'minecraft:amethyst_shard',
    'ars_nouveau:source_gem',
    500,
    ['minecraft:lapis_lazuli']
  )

  // 4. 粉碎魔符：支持 '2x item @ 50%' 概率简写与 replaceOutput
  event.recipes.ars_nouveau.crush(
    'minecraft:cobblestone',
    ['2x minecraft:gravel @ 50%', ArsCrushOutput.of('minecraft:flint', 0.25, 2)],
    false
  )

  // 5. 抄写台魔符配方：(output, inputs[, exp])
  event.recipes.ars_nouveau.glyph(
    'ars_nouveau:glyph_harm',
    ['minecraft:iron_sword', 'ars_nouveau:source_gem'],
    27
  )

  // 6. 法术典籍：(name, spellGlyphIds[, flavourText[, color[, sound]]])
  event.recipes.ars_nouveau.caster_tome(
    '烈焰箭',
    ['ars_nouveau:glyph_projectile', 'ars_nouveau:glyph_ignite', 'ars_nouveau:glyph_flare'],
    '点燃并引爆目标。',
    '#FF5500'
  )
})
```

## 高级、仪式与无序衍生配方（12 种）

```js
ServerEvents.recipes(event => {
  // 7. 护甲升阶：(tier, pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.armor_upgrade(2, ['minecraft:netherite_ingot', 'ars_nouveau:source_gem_block'], 5000)

  // 8. 反应附魔：(pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.reactive_enchantment(['ars_nouveau:spell_parchment', 'minecraft:lapis_block'], 3000)

  // 9. 法术铭刻：(pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.spell_write(['ars_nouveau:spell_parchment'], 3000)

  // 10. 戏法铭刻：(pedestalItems[, sourceCost])
  event.recipes.ars_nouveau.prestidigitation(['ars_nouveau:spell_parchment', 'ars_nouveau:conjuration_essence'], 0)

  // 11. 源质母岩转化：(inputBlockId, resultBlockId)
  event.recipes.ars_nouveau.budding_conversion('minecraft:gold_block', 'minecraft:budding_amethyst')

  // 12. 阿拉卡基诺斯考古转化：(inputBlockId, lootTableId[, weight])
  event.recipes.ars_nouveau.alakarkinos_conversion('minecraft:red_sand', 'minecraft:archaeology/desert_pyramid', 100)

  // 13. 占卜仪式映射：(augmentTagId, highlightBlockTagId)
  event.recipes.ars_nouveau.scry_ritual('c:ores/diamond', 'c:ores/diamond')

  // 14. 驱散实体掉落：(entityTypeId, lootTableId[, lootConditions])
  event.recipes.ars_nouveau.dispel_entity('minecraft:witch', 'minecraft:entities/witch')

  // 15. 召唤仪式：(augmentIngredient, mobs[, count[, source]])
  event.recipes.ars_nouveau.summon_ritual(
    'minecraft:emerald',
    ['minecraft:villager*2', { mob: 'minecraft:iron_golem', weight: 1 }],
    3,
    'MOB_LIST'
  )

  // 16~18. 无序特殊配方：book_upgrade、potion_flask、dye
  event.recipes.ars_nouveau.book_upgrade('ars_nouveau:apprentice_spell_book', ['ars_nouveau:novice_spell_book', 'minecraft:diamond'])
  event.recipes.ars_nouveau.potion_flask('ars_nouveau:potion_flask', ['ars_nouveau:potion_flask', 'minecraft:potion'])
  event.recipes.ars_nouveau.dye('ars_nouveau:novice_spell_book', ['ars_nouveau:novice_spell_book', '#c:dyes'])
})
```
