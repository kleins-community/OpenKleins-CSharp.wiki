# 客户端 Harmony 补丁

本文介绍如何为《环行旅舍》客户端增加 Harmony 运行时补丁

## 1. 适用场景

Harmony 补丁适合

- 拦截并修改某个 Native / IL2CPP 方法的行为
- 拦截平台 HTTP 请求
- 处理 Lua 无法访问的调用
- 给游戏方法增加日志或旁路逻辑

以下用途应该改写 Lua 补丁

- 修改 UI
- 拦截 Lua 模块函数
- 隐藏按钮
- 改主页刷新逻辑

## 2. Harmony 补丁模板

```csharp
using OpenKleins.Patcher.Patches.Metadata;

namespace OpenKleins.Patcher.Hijack
{
    [GamePatch(nameof(SomeGameTypePatch), order: 100)]
    [HarmonyPatch(typeof(SomeGameType), "SomeMethod")]
    internal static class SomeGameTypePatch
    {
        private static bool Prefix(
            SomeGameType __instance,
            ref bool __result)
        {
            // 返回 false 表示不执行原方法
            __result = true;
            return false;
        }
    }
}
```

带参数的方法需要写完整签名

```csharp
[GamePatch(nameof(SomeGameTypePatch), order: 100)]
[HarmonyPatch(
    typeof(SomeGameType),
    "SomeMethod",
    new Type[] { typeof(int), typeof(string) })]
internal static class SomeGameTypePatch
{
    private static void Postfix(int id, string value)
    {
        // 原方法执行后调用
    }
}
```

## 3. 注册

`PatchRegistry` 会扫描程序集中带 `[GamePatch]` 的类自动注册，不需要手动调用 `PatchAll`

## 4. 回调安全

需要回调时

- 用 `GameBridge` 的回调租约
- 把实际调用投递回 Unity 主线程
- 在插件卸载时释放未完成回调

不要在后台线程中

```csharp
new Il2CppSystem.IO.MemoryStream()
new GameObject()
GetComponent(...)
```

如果确实需要在主线程创建 IL2CPP 对象

```csharp
MainThreadDispatcher.Post(() =>
{
    // 主线程执行
});
```

## 5. 生命周期

补丁的安装和卸载由运行时统一管理，不要在插件里再手动 `UnpatchSelf` 或逐个反向替换

补丁不需要自己手动卸载，但仍需要确保

- 静态事件已经解除
- 后台线程已经停止
- 未完成回调已经释放
- 没有继续引用 Unity 对象

如果需要自己的资源清理，在 `PatcherRuntime.Stop` 调用链之外单独登记清理逻辑

## 6. 示例

以 `BusinessSendHook` 为例，它拦截

```csharp
Net.SendMsg(
    int,
    uint,
    Il2CppStructArray<byte>,
    CMsgDelegate,
    uint,
    uint)
```

并将其改为

```csharp
[GamePatch(nameof(BusinessSendHook), order: 0, Critical = true)]
[HarmonyPatch(typeof(Net), "SendMsg", new Type[]
{
    typeof(int),
    typeof(uint),
    typeof(Il2CppStructArray<byte>),
    typeof(CMsgDelegate),
    typeof(uint),
    typeof(uint)
})]
internal static class BusinessSendHook
{
    public static GameBridge? Bridge { get; set; }

    private static bool Prefix(
        int chnlID,
        uint cmdId,
        Il2CppStructArray<byte> send,
        CMsgDelegate? callBack,
        uint notifyMsgSeqID,
        uint seqIdIndex,
        ref uint __result)
    {
        // 把 IL2CPP 数组复制成普通 byte[] 交给 GameBridge 处理
        return true;
    }
}
```

### 注意事项

- IL2CPP 参数必须复制成托管数据后再跨线程
- 回调对象不能长期缓存
- 业务命令通过 `GameBridge.TryHandle` 处理
- 不要在 Harmony Prefix 中创建 Unity 对象

## 7. 调试

BepInEx 控制台或日志 `BepInEx\LogOutput.log`

如果补丁导致游戏崩溃，先检查

- 方法签名是否完全匹配
- 是否访问了已销毁的 Unity 对象
- 是否在后台线程创建 IL2CPP 对象
- 是否缓存了 Unity 回调
- 是否从不允许的线程调用了 Unity API

