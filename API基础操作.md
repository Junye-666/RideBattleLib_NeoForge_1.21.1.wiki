`RideBattleAPI` 是 RideBattleLib 对外提供的统一静态入口，包含了变身控制、驱动器操作、状态查询等最常用的方法。大部分常用方法可在服务端或客户端调用（自动处理差异）

以下方法皆可在`RideBattleAPI`类中找到
## 一、变身控制
`transform(Player player)`

尝试让玩家变身。会触发形态匹配并执行变身流程。

```java
Player player = ...;
boolean success = RideBattleAPI.transform(player);
if (success) {
    // 变身指令已发起
}
```
---
`unTransform(Player player)`

解除玩家的变身状态。

```java
if (RideBattleAPI.isTransformed(player)) {
    RideBattleAPI.unTransform(player);
}
```
---
`switchForm(Player player, ResourceLocation newFormId)`

切换到指定形态（玩家必须已变身）。

```java
ResourceLocation formId = ResourceLocation.fromNamespaceAndPath("mymod", "powered_form");
RideBattleAPI.switchForm(player, formId);
```
---
`completeHenshin(Player player)`

完成变身。配合 setShouldPause(true) 使用，用于动画播放完成后调用。

```java
// 在监听 HenshinPauseEvent / HenshinEvent.Pre 或定时任务中调用
RideBattleAPI.scheduleSeconds(2.0f, () -> {
    RideBattleAPI.completeHenshin(player);
});

//或是使用快捷计时完成变身方法
RideBattleAPI.completeIn(player, 40); // 注意使用的是ticks而非seconds
```

## 二、驱动器物品操作
`insertItemToSlot(Player player, ResourceLocation slotId, ItemStack stack)`

将物品插入驱动器指定槽位。

```java
ResourceLocation slotId = ResourceLocation.fromNamespaceAndPath("mymod", "core_slot");
RideBattleAPI.insertItemToSlot(player, slotId, new ItemStack(Items.IRON_INGOT));
```
---
`insertItemToSlot(Player player, ResourceLocation slotId, Item item)`

快捷方法，直接传入物品。

```java
RideBattleAPI.insertItemToSlot(player, slotId, Items.IRON_INGOT);
```
---
`extractItemFromSlot(Player player, ResourceLocation slotId)`

从驱动器指定槽位取出物品。

```java
RideBattleAPI.extractItemFromSlot(player, slotId);
```
---
`returnDriverItems(Player player)`

将驱动器中所有物品返还给玩家（清空驱动器）。

```java
RideBattleAPI.returnDriverItems(player);
```
---
注：**一** 与 **二** 内容皆为在玩家本身键鼠操作外提供代码层面的触发，适用于实现完全自动变身（如Chronos）

## 三、状态查询
`isTransformed(Player player)`

检查玩家是否处于变身状态。

```java
if (RideBattleAPI.isTransformed(player)) {
    // 玩家已变身
}
```
---
`isTransforming(Player player)`
检查玩家是否处于变身过程中（shouldPause 引入的等待状态）。

```java
if (RideBattleAPI.isTransforming(player)) {
    // 变身动画播放中
}
```
---
`getCurrentFormId(Player player)`

获取玩家当前形态的 ID。

```java
ResourceLocation currentForm = RideBattleAPI.getCurrentFormId(player);
if (currentForm != null) {
    // 玩家当前变身的形态
}
```
`getPendingForm(Player player)`

获取玩家正在等待完成的形态 ID（配合 shouldPause 使用）。

```java
ResourceLocation pending = RideBattleAPI.getPendingForm(player);
```
---
`getDriverItems(Player player)

获取玩家驱动器内所有物品（主 + 辅）。

```java
Map<ResourceLocation, ItemStack> items = RideBattleAPI.getDriverItems(player);
for (var entry : items.entrySet()) {
    System.out.println("槽位: " + entry.getKey() + " 物品: " + entry.getValue());
}
```
`getActiveRiderConfig(Player player)`

获取玩家当前装备的骑士配置。

```java
RiderConfig config = RideBattleAPI.getActiveRiderConfig(player);
if (config != null) {
    System.out.println("当前骑士: " + config.getRiderId());
}
```
`getActiveFormConfig(Player player)`

获取玩家当前形态的配置对象。

```java
FormConfig form = RideBattleAPI.getActiveFormConfig(player);
if (form != null) {
    System.out.println("当前形态盔甲: " + form.getHelmet());
}
```

## 四、条件检查（快捷判断）
方法 | 说明
-- | --
`isSpecificRider(player, riderId)` | 玩家是否为指定骑士
`isSpecificForm(player, formId)` | 玩家是否变身为指定形态
`hasDriverEquipped(player)` | 是否装备了驱动器
`hasAuxDriverEquipped(player)` | 是否装备了辅助驱动器
`hasSpecificDriverEquipped(player, riderId)` | 是否装备了特定骑士的驱动器
`canTransform(player)` | 玩家是否可以变身（满足所有条件）
`isDriverEmpty(player)` | 驱动器是否为空
`hasItemInDriver(player, item)` | 驱动器中是否有指定物品
`hasItemInSlot(player, slotId, item)` | 指定槽位是否有指定物品

示例：
```java
if (RideBattleAPI.hasDriverEquipped(player) &&
    !RideBattleAPI.isInCooldown(player) &&
    !RideBattleAPI.isTransformed(player)) {
    
    // 玩家可以变身
    RideBattleAPI.transform(player);
}

// 检查指定槽位是否有铁锭
boolean hasIron = RideBattleAPI.hasItemInSlot(player, slotId, Items.IRON_INGOT);
```

## 五、工具方法
`scheduleTicks(int ticks, Runnable callback)`

延迟指定游戏**刻数**后执行任务。

```java
RideBattleAPI.scheduleTicks(40, () -> {
    // 2秒后执行（20刻 = 1秒）
    System.out.println("延迟执行！");
});
```
---
`RideBattleAPI.scheduleSeconds(float seconds, Runnable callback)`

延迟指定**秒数**后执行任务。

```java
RideBattleAPI.scheduleSeconds(3.5f, () -> {
    RideBattleAPI.completeHenshin(player);
});
```
`RideBattleAPI.playPublicSound(Player player, SoundEvent sound, float volume, float pitch)`

播放一个全服都能听到的音效。

```java
RideBattleAPI.playPublicSound(player, SoundEvents.PLAYER_LEVELUP, 1.0f, 1.0f);
```

## 六、强制同步（非日常使用，仅非常特殊情况）
`RideBattleAPI.syncClientState(ServerPlayer player)`

`RideBattleAPI.syncDriverData(ServerPlayer player)`

`RideBattleAPI.syncHenshinState(ServerPlayer player)`

手动强制同步数据到客户端。

```java
if (player instanceof ServerPlayer serverPlayer) {
    RideBattleAPI.syncClientState(serverPlayer);
}
```
---
`RideBattleAPI.resetPlayerState(Player player)`

重置玩家所有变身相关状态（谨慎使用）。

```java
RideBattleAPI.resetPlayerState(player);
```
