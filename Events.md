# Events (`ArsEvents`)

> Language: **English** | [简体中文](Events-zh)

All 20 runtime events are registered under `ArsEvents` in `server_scripts/` and have **zero overhead** when no listener is registered.

## Event List

| Event | Cancellable | Key Properties / Methods |
|---|:-:|---|
| `ArsEvents.spellCast(e => ...)` | Yes | `e.entity`, `e.level`, `e.spell`, `e.setSpell(spell)`, `e.context`, `e.casterTool` |
| `ArsEvents.spellCostCalc(e => ...)` | No | `e.cost` / `e.currentCost`, `e.setCost(n)`, `e.caster`, `e.spell`, `e.context` |
| `ArsEvents.spellModifier(e => ...)` | No | `e.statsBuilder`, `e.caster`, `e.spellPart`, `e.spellPartId`, `e.hitResult`, `e.level` |
| `ArsEvents.spellResolvePre(e => ...)` | Yes | `e.level`, `e.caster`, `e.hitResult`, `e.targetEntity`, `e.blockHit`, `e.spell`, `e.resolver` |
| `ArsEvents.spellResolvePost(e => ...)` | No | Same as `spellResolvePre` |
| `ArsEvents.effectResolvePre(e => ...)` | Yes | `e.effectId`, `e.resolveEffect`, `e.spellStats`, `e.caster`, `e.targetEntity`, `e.blockHit` |
| `ArsEvents.effectResolvePost(e => ...)` | No | Same as `effectResolvePre` |
| `ArsEvents.spellDamagePre(e => ...)` | Yes | `e.caster`, `e.target`, `e.damage`, `e.setDamage(f)`, `e.damageSource`, `e.spell` |
| `ArsEvents.spellDamagePost(e => ...)` | No | Same as `spellDamagePre` |
| `ArsEvents.spellProjectileHit(e => ...)` | Yes | `e.projectile`, `e.hitResult`, `e.owner`, `e.targetEntity`, `e.level` |
| `ArsEvents.dispelPre(e => ...)` | Yes | `e.level`, `e.caster`, `e.hitResult`, `e.targetEntity`, `e.spellStats` |
| `ArsEvents.dispelPost(e => ...)` | No | Same as `dispelPre` |
| `ArsEvents.maxManaCalc(e => ...)` | No | `e.entity`, `e.max`, `e.setMax(n)`, `e.reserve`, `e.setReserve(f)` |
| `ArsEvents.manaRegenCalc(e => ...)` | No | `e.entity`, `e.regen`, `e.setRegen(d)` |
| `ArsEvents.summon(e => ...)` | No | `e.level`, `e.shooter`, `e.summon`, `e.summonEntity`, `e.stats`, `e.context` |
| `ArsEvents.summonDeath(e => ...)` | No | `e.level`, `e.summon`, `e.summonEntity`, `e.damageSource`, `e.wasExpiration()` |
| `ArsEvents.familiarSummon(e => ...)` | Yes | `e.entity`, `e.owner` |
| `ArsEvents.ritualStart(e => ...)` | Yes | `e.ritualId`, `e.ritual`, `e.tile`, `e.player`, `e.level`, `e.pos`, `e.block`, `e.consumedItems` |
| `ArsEvents.ritualComplete(e => ...)` | No | `e.ritualId`, `e.ritual`, `e.tile`, `e.level`, `e.pos`, `e.block`, `e.consumedItems` |
| `ArsEvents.sourceChange(e => ...)` | Yes | `e.level`, `e.pos`, `e.block`, `e.range`, `e.amount`, `e.setAmount(n)` |

## Examples

```js
// Halve source extraction in the Nether, cancel in the End
ArsEvents.sourceChange(event => {
  if (event.level.dimension == 'minecraft:the_end') {
    event.cancel()
  } else if (event.level.dimension == 'minecraft:the_nether') {
    event.amount = Math.floor(event.amount * 0.5)
  }
})

// Block a specific ritual unless player is sneaking
ArsEvents.ritualStart(event => {
  if (event.ritualId == 'ars_nouveau:ritual_sunrise' && event.player && !event.player.crouching) {
    event.cancel()
  }
})
```
