# Custom Content, Spell Books & Armor

> Language: **English** | [简体中文](Custom-Content-zh)

All custom content below is registered in `startup_scripts/`.

## 1. Custom Glyphs (`ArsStartupEvents.glyph`)

```js
ArsStartupEvents.glyph(event => {
  event.createEffect('kubejs:glyph_soul_burn')
    .displayName('Soul Burn')
    .description('Ignites and withers the target.')
    .tier(2)
    .defaultManaCost(50)
    .school('fire')
    .compatibleAugments(['ars_nouveau:glyph_amplify', 'ars_nouveau:glyph_extend_time'])
    .onResolveEntity(ctx => {
      const amp = ctx.stats.getAmpMultiplier()
      ctx.entity.setRemainingFireTicks(100 + amp * 40)
    })
    .onResolveBlock(ctx => {
      // Optional block hit behavior
    })

  event.createAugment('kubejs:glyph_overcharge')
    .displayName('Overcharge')
    .tier(3)
    .defaultManaCost(100)
    .applyModifiers((builder, spellPart) => {
      builder.addAmplification(1.0)
      builder.addDamageModifier(3.0)
    })
})
```

## 2. Custom Rituals (`ArsStartupEvents.ritual`)

```js
ArsStartupEvents.ritual(event => {
  event.create('kubejs:ritual_blood_moon')
    .displayName('Blood Moon')
    .description('Turns time to midnight.')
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

## 3. Custom Armor Threads (`ArsStartupEvents.perk`)

```js
ArsStartupEvents.perk(event => {
  event.create('kubejs:thread_vitality')
    .displayName('Vitality')
    .description('Grants extra max health per slot tier.')
    .minSlot(1)
    .attribute('minecraft:generic.max_health', 4.0, 'addition')
    .onSpellCast((event, tier) => {
      // Fires when wearer casts a spell
    })
    .onTick(ctx => {
      // Fires every tick while worn
    })
})
```

## 4. Add Perk Slots to Any Armor (`ArsStartupEvents.perkSlots`)

Attach Ars Nouveau perk slots to any vanilla, modded, or KubeJS armor (auto-attaches `ARMOR_PERKS`, applies attributes, renders tooltips, and ticks `ITickablePerk`):

```js
ArsStartupEvents.perkSlots(event => {
  event.register('minecraft:diamond_chestplate', [
    [1],          // Tier 1
    [1, 2],       // Tier 2
    [1, 2, 3]     // Tier 3
  ])
})
```

## 5. Custom Spell Books, Caster Items & Magic Armor

```js
StartupEvents.registry('item', event => {
  // Custom Spell Book (supports tiers > 3, custom slots, bonuses, custom 3D texture/model)
  event.create('kubejs:void_spell_book', 'ars_nouveau:spell_book')
    .displayName('Void Spell Book')
    .tier(4)
    .maxSlots(12)
    .defaultColor('black')
    .manaDiscount(15)
    .maxManaBonus(150)
    .manaRegenBonus(3.0)
    .spellPowerBonus(2.5)
    // Optional: .bookTexture('kubejs:textures/item/void_book.png')
    // Optional: .geoModel('kubejs:geo/void_book.geo.json')

  // Custom Caster Item (wand / staff using standard 2D texture)
  event.create('kubejs:arcane_wand', 'ars_nouveau:caster_item')
    .displayName('Arcane Wand')
    .maxSlots(2)
    .manaDiscount(10)
    .spellPowerBonus(1.5)

  // Custom Magic Armor — 3 model modes:
  // Mode A (Default): Vanilla armor model + mana repair + perk slots
  event.create('kubejs:mage_chestplate', 'ars_nouveau:chestplate')
    .displayName('Mage Chestplate')
    .perkSlots([[1], [1, 2], [1, 2, 3]])
    .maxManaBonus(80)

  // Mode B: Built-in Ars Nouveau 3D robe preset ('light' | 'medium' | 'heavy')
  event.create('kubejs:battlemage_royal_chest', 'ars_nouveau:chestplate')
    .displayName('Royal Battlemage Tunic')
    .geoPreset('heavy')
    .defaultColor('blue')
    .initialTier(1)
    .perkSlots([[1], [1, 2], [1, 2, 3]])
    .maxManaBonus(100)
    // Optional reskin: .armorTexture('kubejs:textures/armor/royal_heavy.png')
    // Mode C custom 3D model: .geoModel('kubejs:geo/custom_armor.geo.json').armorTexture('...')
})
```
