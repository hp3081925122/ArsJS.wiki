# 自定义内容、法术书与护甲

> 语言：[English](Custom-Content) | **简体中文**

以下全部自定义内容均在 `startup_scripts/` 中注册。

## 1. 自定义魔符（`ArsStartupEvents.glyph`）

```js
ArsStartupEvents.glyph(event => {
  event.createEffect('kubejs:glyph_soul_burn')
    .displayName('灵魂灼烧')
    .description('点燃并凋零目标。')
    .tier(2)
    .defaultManaCost(50)
    .school('fire')
    .compatibleAugments(['ars_nouveau:glyph_amplify', 'ars_nouveau:glyph_extend_time'])
    .onResolveEntity(ctx => {
      const amp = ctx.stats.getAmpMultiplier()
      ctx.entity.setRemainingFireTicks(100 + amp * 40)
    })
    .onResolveBlock(ctx => {
      // 可选：命中方块回调
    })

  event.createAugment('kubejs:glyph_overcharge')
    .displayName('过载')
    .tier(3)
    .defaultManaCost(100)
    .applyModifiers((builder, spellPart) => {
      builder.addAmplification(1.0)
      builder.addDamageModifier(3.0)
    })
})
```

## 2. 自定义仪式（`ArsStartupEvents.ritual`）

```js
ArsStartupEvents.ritual(event => {
  event.create('kubejs:ritual_blood_moon')
    .displayName('血月仪式')
    .description('将时间切换为午夜。')
    .sourceCost(500)
    .color(0xCC1122, 0x330011)
    .canConsumeItem(stack => stack.id == 'minecraft:redstone_block')
    .onTick(ctx => {
      ctx.incrementProgress()
      if (ctx.progress >= 20) {
        ctx.level.setDayTime(18000)
        ctx.finish()
      }
    })
})
```

## 3. 自定义护甲线（`ArsStartupEvents.perk`）

```js
ArsStartupEvents.perk(event => {
  event.create('kubejs:thread_vitality')
    .displayName('生命之线')
    .description('按槽位阶位增加最大生命值。')
    .minSlot(1)
    .attribute('minecraft:generic.max_health', 4.0, 'addition')
    .onSpellCast((event, tier) => {
      // 佩戴者施法时触发
    })
    .onTick(ctx => {
      // 佩戴时每 tick 触发
    })
})
```

## 4. 为任意护甲挂载天赋槽（`ArsStartupEvents.perkSlots`）

支持给任意原版护甲、其他模组护甲或 KubeJS 自定义护甲挂载 1~3 阶天赋槽（自动补齐 `ARMOR_PERKS` 组件、生效改造台镶嵌与升阶、注入线槽属性、显示 Tooltip 并运行 `ITickablePerk`）：

```js
ArsStartupEvents.perkSlots(event => {
  event.register('minecraft:diamond_chestplate', [
    [1],          // 一阶槽位
    [1, 2],       // 二阶槽位
    [1, 2, 3]     // 三阶槽位
  ])
})
```

## 5. 自定义法术书、通用施法器与魔艺护甲

```js
StartupEvents.registry('item', event => {
  // 自定义高阶法术书（支持 >3 阶、自定义槽位数、属性加成与 3D 换皮/自定义模型）
  event.create('kubejs:void_spell_book', 'ars_nouveau:spell_book')
    .displayName('虚空法术书')
    .tier(4)
    .maxSlots(12)
    .defaultColor('black')
    .manaDiscount(15)
    .maxManaBonus(150)
    .manaRegenBonus(3.0)
    .spellPowerBonus(2.5)
    // 可选换皮：.bookTexture('kubejs:textures/item/void_book.png')
    // 可选 3D 模型：.geoModel('kubejs:geo/void_book.geo.json')

  // 自定义通用施法器（普通 2D 贴图即可做魔杖/法器）
  event.create('kubejs:arcane_wand', 'ars_nouveau:caster_item')
    .displayName('奥术魔杖')
    .maxSlots(2)
    .manaDiscount(10)
    .spellPowerBonus(1.5)

  // 自定义带天赋槽魔艺护甲（支持三档模型）
  // 档位 A（默认）：原版标准护甲模型 + 魔力自修复 + 天赋槽
  event.create('kubejs:mage_chestplate', 'ars_nouveau:chestplate')
    .displayName('法师胸甲')
    .perkSlots([[1], [1, 2], [1, 2, 3]])
    .maxManaBonus(80)

  // 档位 B：一键复用新生魔艺内置 3 套 3D 法袍模型（'light' | 'medium' | 'heavy'）
  event.create('kubejs:battlemage_royal_chest', 'ars_nouveau:chestplate')
    .displayName('皇家战法战袍')
    .geoPreset('heavy')
    .defaultColor('blue')
    .initialTier(1)
    .perkSlots([[1], [1, 2], [1, 2, 3]])
    .maxManaBonus(100)
    // 可选换皮：.armorTexture('kubejs:textures/armor/royal_heavy.png')
    // 档位 C（自定义 3D 模型）：.geoModel('kubejs:geo/custom_armor.geo.json').armorTexture('...')
})
```
