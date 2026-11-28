# OpenKleins-CSharp Wiki

OpenKleins-CSharp 是《环行旅舍》的本地服务端、运行时补丁和安装器

项目目标是在不修改游戏本体文件的前提下，通过 Harmony 和 Lua 运行时补丁，让合法持有的客户端连接本地服务端

## 项目架构

```text
OpenKleins.Model      客户端和服务端共享的数据包、数据结构
OpenKleins.Client     游戏协议命令处理器和本地网络客户端
OpenKleins.Server     本地服务端和业务数据处理
OpenKleins.Patcher    游戏进程内的 BepInEx 插件
OpenKleins.Launcher   安装器和启动器
OpenKleins.Tests      集成测试
```

## 数据协议

项目里有两种不同层次的协议，开发时请注意区分

### 项目内部数据包

```text
OpenKleins.Patcher
    <-> LiteNetLib / MessagePack
OpenKleins.Server
```

数据包定义在 `OpenKleins.Model/Packets/Client` 和 `OpenKleins.Model/Packets/Server`

- `Packets.Server` 表示客户端发往服务端的请求
- `Packets.Client` 表示服务端返回给客户端的响应

需要同时在 `Packet.cs` 注册 `Union`

### 游戏业务命令包

```text
游戏客户端
    <-> protobuf body / CSPKG 命令号
OpenKleins.Client
```

处理器定义在 `OpenKleins.Client/Packets`

- 使用游戏原始命令号
- 用 `[GameCommand(...)]` 标注
- body 是游戏 protobuf 的原始字节
- 负责 protobuf 字段解析和响应 body 生成

## 开发教程

1. [客户端/服务端数据包解析器](Packet-Parsers)
2. [客户端命令包解析器](Client-Command-Parsers)
3. [客户端 Harmony 补丁](Client-Harmony-Patches)
4. [客户端 Lua 补丁](Client-Lua-Patches)
