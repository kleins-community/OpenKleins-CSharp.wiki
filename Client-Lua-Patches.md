# 客户端 Lua 补丁

本文介绍如何为游戏 Lua 5.1 增加运行时补丁，不需要修改游戏原版 Lua 文件，补丁文件随插件放在 `lua/patches`

## 1. 补丁模板

```lua
-- Example feature patch.
local K = rawget(_G, "OpenKleins")
if type(K) ~= "table" or type(K.registerPatch) ~= "function" then
    return "common not ready"
end

return K.registerPatch({
    id = "example_feature",
    marker = "__openkleins_example_feature_v1",
    apply = function(self)
        local module = self:require("logic/example/module", "example_module")
        if type(module) ~= "table" then
            return "not ready"
        end

        -- 这里执行替换、包装或 UI 修改

        return "applied"
    end
})
```

### 返回值

补丁 `apply` 的返回值决定加载器行为

| 返回值 | 含义 |
|---|---|
| `"applied"` | 应用成功 |
| `"already applied"` | 已经应用过 |
| `"not ready"` | 当前依赖未准备好 |
| `nil` | 视为失败 |
| 其他值 | 视为失败 |

### 幂等标记

每个补丁必须有唯一 `marker`, 补丁成功后会写入全局标记

```lua
marker = "__openkleins_example_feature_v1"
```

## 2. 加载模块

使用

```lua
local module = self:require("logic/example/module", "example_module")
```

两个参数分别是 Lua require 路径和全局模块名

`self:require` 会优先查找全局模块，找不到时再 `require`

如果模块还没加载，应该返回 `not ready`, 不要直接访问未准备好的模块字段

## 3. 替换方法

```lua
self:replace(module, "Init", function(original)
    return function(...)
        local result = original(...)
        -- 原方法执行后
        return result
    end
end, self:key("init"))
```

## 4. 原方法之后执行

```lua
self:wrapAfter(module, "Refresh", function(...)
    -- 原方法已经执行
end)
```

## 5. 安全包装

`self:guard` 会给方法加上 `pcall`

```lua
self:guard(module, "Refresh")
```

## 6. 查找 UI 节点

```lua
local node = self:find("SomeButton")
if node ~= nil then
    self:hideNode(node)
end
```

或者直接用 `self:hide("SomeButton")`

不要在模块加载时永久缓存按钮节点，场景切换后节点会重建，可以改成下面的示例

```lua
local accountView = nil

local function hideRows()
    if accountView == nil or accountView.transform == nil then
        return
    end

    local root = accountView.transform
    local node = K.findDeep(root, "SomeRow")
    if node ~= nil then
        self:hideNode(node)
    end
end
```

## 7. 事件

可用事件

```text
home_init
home_refresh
home_unlock_refresh
home_show
```

注册事件

```lua
self:on("home_refresh", function(...)
    self:hide("SomeButton")
end)
```

### 注意事项

- 回调参数由游戏原方法决定
- 事件回调应该在补丁 apply 阶段注册

## 8. 等待对象

```lua
self:whenReady(
    function()
        return self:find("SomeButton") ~= nil
    end,
    function(ready)
        if ready then
            self:hide("SomeButton")
        end
    end,
    { timeout = 10, interval = 0.1 }
)
```

`predicate` 返回 `true` 时调用 callback

超时后 callback 仍会收到 `false`

## 9. 日志

```lua
K.log("example patch applied")
```

## 10. 示例

### 隐藏按钮

```lua
local K = rawget(_G, "OpenKleins")
if type(K) ~= "table" or type(K.registerPatch) ~= "function" then
    return "common not ready"
end

return K.registerPatch({
    id = "example_hide_button",
    marker = "__openkleins_example_hide_button_v1",
    apply = function(self)
        local home = self:home()
        if home == nil then
            return "not ready"
        end

        self:on("home_refresh", function()
            self:hide("ExampleButton")
        end)

        self:hide("ExampleButton")
        return "applied"
    end
})
```

### 包装刷新方法

```lua
local K = rawget(_G, "OpenKleins")
if type(K) ~= "table" or type(K.registerPatch) ~= "function" then
    return "common not ready"
end

return K.registerPatch({
    id = "example_refresh",
    marker = "__openkleins_example_refresh_v1",
    apply = function(self)
        local ui = self:require(
            "logic/example/view_example",
            "view_example")

        if type(ui) ~= "table" or type(ui.Refresh) ~= "function" then
            return "not ready"
        end

        self:wrapAfter(ui, "Refresh", function(...)
            self:hide("ExampleDisabledButton")
        end)

        return "applied"
    end
})
```

