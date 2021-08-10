# AreaControl Manual

AreaControl 是针对 TeaCon2020 的实际需求制作的区域保护 Mod，长期目标是一套功能灵活的 Forge/Fabric 下的服务器领地解决方案。

这里是它的临时说明书。

## 申领领地

在 AreaControl 中，领地是一块长方体区域，由两个方块坐标决定：背面左下角和正面右上角。所以，要申领领地，需要确定这两个坐标。

  1. 首先确定好要申领的区域。
  2. 然后，拿着一根原版木棍（注：这个物品以后会有配置文件可供修改）右键敲击这个区域角落的一个方块。你的快捷栏上方此时会提示你敲击了什么地方。
  3. 接着还是用原版木棍，敲击对角线上另一端的方块。两个方块最终可以确定一个长方体区域。同样的，快捷栏上方会有提示你敲击了什么地方。
  4. 输入命令 `/ac claim` 并执行。

## 我现在在哪个领地里？

执行命令 `/ac current` 可知。

## 圈错了怎么办！

站在圈错的领地里执行命令 `/ac unclaim` 放弃该领地。

## 领地保护控制

领地保护控制可由 `/ac set [属性名] [属性值]` 修改。执行该指令时需要站在目标领地中。
你可以通过 `/ac current`（上面提到过了）得知你是不是站在目标领地中。

目前可用的属性如下表：

|属性名|值|效果|
|:----|:----|:----|
|`area.allow_spawn`|`true`/`false`|允许/禁止生物生成。|
|`area.allow_special_spawn`|`true`/`false`|允许/禁止生物通过刷怪笼等“特殊方式”生成。|
|`area.allow_pvp`|`true`/`false`|允许/禁止玩家攻击玩家（PvP）|
|`area.allow_attack`|`true`/`false`|允许/禁止玩家攻击不是玩家的实体（PvE）。|
|`area.allow_interact_entity_specific`|`true`/`false`|允许/禁止玩家与实体的“某一部分”进行交互。|
|`area.allow_interact_entity`|`true`/`fasle`|允许/禁止玩家与实体进行交互。和上面那个有微妙差异，具体差异暂时不明确。|
|`area.allow_break_block`|`true`/`false`|允许/禁止玩家破坏方块。|
|`area.allow_click_block`|`true`/`false`|允许/禁止玩家通过左键点击方块交互。|
|`area.allow_activate_block`|`true`/`false`|允许/禁止玩家通过右键点击方块交互。|
|`area.allow_use_item`|`true`/`false`|允许/禁止玩家右击使用物品。|
|`area.allow_place_block`|`true`/`false`|允许/禁止玩家放置方块。|
|`area.allow_trample_farmland`|`true`/`false`|允许/禁止耕地被踩回普通泥土。|
|`area.allow_explosion`|`true`/`false`|允许/禁止爆炸。|
|`area.allow_explosion_affect_blocks`|`true`/`false`|允许/禁止爆炸破坏方块。和上面那个禁止爆炸不一样的是，此时爆炸已经发生。|
|`area.allow_explosion_affect_entities`|`true`/`false`|允许/禁止爆炸波及实体。和上面那个禁止爆炸不一样的是，此时爆炸已经发生。|
|`area.display_name`|字符串|执行 `/ac current` 时显示的领地名称，未来也会在其他地方用作领地的显示名。|