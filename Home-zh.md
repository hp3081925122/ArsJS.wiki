# ArsJS 中文文档

> 语言：[English](Home) | **简体中文**

**ArsJS** 是面向 **新生魔艺（Ars Nouveau）** 的全功能 KubeJS 附属模组（当前版本面向 `1.21.1 NeoForge`、Ars Nouveau 5.x 与 KubeJS 7）。

## 文档目录

| 页面 | 内容简介 |
|---|---|
| [全量 18 种配方](Recipes-zh) | 全部 18 种 `event.recipes.ars_nouveau.*` 配方写法、概率简写与旧附属共存配置 |
| [事件系统（ArsEvents）](Events-zh) | 20 组服务端事件（施法/魔力消耗/属性修正/魔符结算/伤害/驱散/魔力回复/召唤/仪式/源质） |
| [运行时工具 API](Runtime-APIs-zh) | `ArsMana`、`ArsSource`、`ArsSpell`、`ArsRegistry`、`ArsColor`、`ArsCrushOutput` |
| [自定义内容、法术书与护甲](Custom-Content-zh) | 自定义魔符、仪式、护甲线、任意护甲挂载天赋槽、自定义高阶法术书、通用施法器与魔艺护甲 |

## 配置文件（`config/arsjs-common.toml`）

```toml
[recipes]
# AUTO（默认）：单装 ArsJS 时注册全部 18 种配方；检测到 kubejsarsnouveau 时自动避让重叠的 6 种配方。
# FORCE_ALL：强制由 ArsJS 注册全部 18 种配方 Schema。
# DISABLE_RECIPES：关闭配方 Schema，仅启用事件、运行时 API 与自定义内容。
recipeSchemaMode = "AUTO"
```

## 快速示例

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
