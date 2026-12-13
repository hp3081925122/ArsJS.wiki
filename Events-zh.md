# 事件系统（`ArsEvents`）

> 语言：[English](Events) | **简体中文**

全部 20 组事件在 `server_scripts/` 中通过 `ArsEvents.*` 监听，未注册监听器的事件不会构造任何封装对象（零额外性能开销）。

## 事件总表

| 事件名 | 可取消 | 核心属性与方法 |
|---|:-:|---|
| `ArsEvents.spellCast(e => ...)` | 是 | `e.entity`、`e.level`、`e.spell`、`e.setSpell(spell)`、`e.context`、`e.casterTool` |
| `ArsEvents.spellCostCalc(e => ...)` | 否 | `e.cost` / `e.currentCost`、`e.setCost(n)`、`e.caster`、`e.spell`、`e.context` |
| `ArsEvents.spellModifier(e => ...)` | 否 | `e.statsBuilder`、`e.caster`、`e.spellPart`、`e.spellPartId`、`e.hitResult`、`e.level` |
| `ArsEvents.spellResolvePre(e => ...)` | 是 | `e.level`、`e.caster`、`e.hitResult`、`e.targetEntity`、`e.blockHit`、`e.spell`、`e.resolver` |
| `ArsEvents.spellResolvePost(e => ...)` | 否 | 同 `spellResolvePre` |
| `ArsEvents.effectResolvePre(e => ...)` | 是 | `e.effectId`、`e.resolveEffect`、`e.spellStats`、`e.caster`、`e.targetEntity`、`e.blockHit` |
| `ArsEvents.effectResolvePost(e => ...)` | 否 | 同 `effectResolvePre` |
| `ArsEvents.spellDamagePre(e => ...)` | 是 | `e.caster`、`e.target`、`e.damage`、`e.setDamage(f)`、`e.damageSource`、`e.spell` |
| `ArsEvents.spellDamagePost(e => ...)` | 否 | 同 `spellDamagePre` |
| `ArsEvents.spellProjectileHit(e => ...)` | 是 | `e.projectile`、`e.hitResult`、`e.owner`、`e.targetEntity`、`e.level` |
| `ArsEvents.dispelPre(e => ...)` | 是 | `e.level`、`e.caster`、`e.hitResult`、`e.targetEntity`、`e.spellStats` |
| `ArsEvents.dispelPost(e => ...)` | 否 | 同 `dispelPre` |
| `ArsEvents.maxManaCalc(e => ...)` | 否 | `e.entity`、`e.max`、`e.setMax(n)`、`e.reserve`、`e.setReserve(f)` |
| `ArsEvents.manaRegenCalc(e => ...)` | 否 | `e.entity`、`e.regen`、`e.setRegen(d)` |
| `ArsEvents.summon(e => ...)` | 否 | `e.level`、`e.shooter`、`e.summon`、`e.summonEntity`、`e.stats`、`e.context` |
| `ArsEvents.summonDeath(e => ...)` | 否 | `e.level`、`e.summon`、`e.summonEntity`、`e.damageSource`、`e.wasExpiration()` |
| `ArsEvents.familiarSummon(e => ...)` | 是 | `e.entity`、`e.owner` |
| `ArsEvents.ritualStart(e => ...)` | 是 | `e.ritualId`、`e.ritual`、`e.tile`、`e.player`、`e.level`、`e.pos`、`e.block`、`e.consumedItems` |
| `ArsEvents.ritualComplete(e => ...)` | 否 | `e.ritualId`、`e.ritual`、`e.tile`、`e.level`、`e.pos`、`e.block`、`e.consumedItems` |
| `ArsEvents.sourceChange(e => ...)` | 是 | `e.level`、`e.pos`、`e.block`、`e.range`、`e.amount`、`e.setAmount(n)` |

## 示例

```js
// 下界源质消耗减半，末地禁止抽取源质
ArsEvents.sourceChange(event => {
  if (event.level.dimension == 'minecraft:the_end') {
    event.cancel()
  } else if (event.level.dimension == 'minecraft:the_nether') {
    event.amount = Math.floor(event.amount * 0.5)
  }
})

// 拦截特定仪式启动
ArsEvents.ritualStart(event => {
  if (event.ritualId == 'ars_nouveau:ritual_sunrise' && event.player && !event.player.crouching) {
    event.cancel()
  }
})
```
