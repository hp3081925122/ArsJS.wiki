# ArsJS Wiki

> Language: **English** | [简体中文](Home-zh)

**ArsJS** is a full-featured KubeJS addon for **Ars Nouveau** (`1.21.1 NeoForge`, targeting Ars Nouveau 5.x & KubeJS 7).

## Navigation

| Page | Description |
|---|---|
| [Recipes](Recipes) | All 18 `event.recipes.ars_nouveau.*` schemas, chance shorthand, and `kubejsarsnouveau` coexistence config |
| [Events](Events) | All 20 `ArsEvents` runtime hooks (spell lifecycle, mana calc, summons, rituals, source extraction) |
| [Runtime APIs](Runtime-APIs) | `ArsMana`, `ArsSource`, `ArsSpell`, `ArsRegistry`, `ArsColor`, `ArsCrushOutput` |
| [Custom Content](Custom-Content) | Custom Glyphs, Rituals, Armor Threads (`perk`), Perk Slots on Any Armor (`perkSlots`), Custom Spell Books, Caster Items & Magic Armor |

## Configuration (`config/arsjs-common.toml`)

```toml
[recipes]
# AUTO: Registers all 18 schemas standalone, or skips the 6 overlapping schemas if kubejsarsnouveau is loaded.
# FORCE_ALL: Always register all 18 schemas.
# DISABLE_RECIPES: Disable all recipe schemas (keep events, APIs, and custom content).
recipeSchemaMode = "AUTO"
```

## Quick Example

```js
// server_scripts/arsjs_demo.js
ArsEvents.spellDamagePre(event => {
  if (event.caster && event.caster.isPlayer()) {
    event.damage = event.damage * 1.25
  }
})

ArsEvents.maxManaCalc(event => {
  if (event.entity.isPlayer()) {
    event.max = event.max + 100
  }
})
```
