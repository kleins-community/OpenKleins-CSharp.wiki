# 客户端/服务端 数据包解析器

本文介绍 OpenKleins 内部的数据包、服务端处理器和客户端请求链路

这里说的是 `OpenKleins.Model` 中通过 LiteNetLib 和 MessagePack 传输的内部数据包，不是游戏原始 protobuf 命令包

## 1. 数据包方向

客户端发给服务端的请求

```text
OpenKleins.Model/Packets/Client
```

服务端返回给客户端的响应

```text
OpenKleins.Model/Packets/Server
```

一个完整功能通常需要一对数据包

```text
GetExampleRequestPacket
GetExampleResponsePacket
```

## 2. 新建请求包

在 `OpenKleins.Model/Packets/Server` 中

```csharp
using MessagePack;
using OpenKleins.Model.Packets.Abstract;

namespace OpenKleins.Model.Packets.Server
{
    [MessagePackObject]
    public sealed class GetExampleRequestPacket : Packet
    {
        public override string TypeId { get; set; } = "get_example_request";

        [Key(2)]
        public uint ExampleId { get; set; }
    }
}
```

### 注意事项

- 必须继承 `Packet`, 重写  `TypeId` 且不能和别的数据包一致
- `Packet` 基类已经使用 `Key(0)` 和 `Key(1)`, 因此新字段从 `Key(2)` 开始

## 3. 新建响应包

在 `OpenKleins.Model/Packets/Client` 中

```csharp
using MessagePack;
using OpenKleins.Model.Packets.Abstract;

namespace OpenKleins.Model.Packets.Client
{
    [MessagePackObject]
    public sealed class GetExampleResponsePacket : Packet
    {
        public override string TypeId { get; set; } = "get_example_response";

        [Key(2)]
        public string Name { get; set; } = string.Empty;

        [Key(3)]
        public uint Count { get; set; }
    }
}
```

如果响应需要复用复杂结构，可以放到 `OpenKleins.Model/DataStructures`, 例如现有的

```text
PlayerProfile
RoleSummary
TeamSummary
```

## 4. 注册 Union

```text
OpenKleins.Model/Packets/Abstract/Packet.cs
```

每个请求和响应都必须出现在 `[Union]` 列表中

```csharp
[Union(77, typeof(GetExampleRequestPacket))]
[Union(78, typeof(GetExampleResponsePacket))]
```

Union 编号必须唯一

## 5. 服务端处理器

下面的 `BuildExample` 是示意接口，需要先在对应的 Provider 和 `PacketDataProvider` 中实现

在 `OpenKleins.Server/Model/Packets` 中

```csharp
using OpenKleins.Server.Model.Configuration.Providers;
using OpenKleins.Server.Model.Packets.Abstract;
using OpenKleins.Server.Service;

namespace OpenKleins.Server.Model.Packets
{
    internal sealed class GetExampleRequestPacketProcessor
        : PacketProcessor<GetExampleRequestPacket>
    {
        private readonly PacketDataProvider data;

        public GetExampleRequestPacketProcessor(
            LiteNetLibServerService network,
            PacketDataProvider data)
            : base(network)
        {
            this.data = data;
        }

        protected override void Handle(
            GetExampleRequestPacket packet,
            int peerId)
        {
            var result = data.BuildExample(packet.ExampleId);

            Send(peerId, new GetExampleResponsePacket
            {
                Name = result.Name,
                Count = result.Count
            });
        }
    }
}
```

### 注册服务端处理器

在 `PacketRegistryService` 的 `StartAsync` 中注册

```csharp
_handler.Register<GetExampleRequestPacket>(
    GetExampleRequestPacketProcessor.CreateHandler(
        new GetExampleRequestPacketProcessor(network, _data)));
```

### 注意事项

- 不要在处理器里创建 LiteNetLib 连接或自己写网络循环
- 业务数据通过 `PacketDataProvider` 获取
- 每个请求包只能注册一次

如果收到数据包但没有处理器，服务端会打印 `No handler registered for packet type: ...`

## 6. 客户端请求响应

客户端处理器通过 `ClientPacketSession` 发起内部请求

```csharp
var response = await Session.RequestAsync<GetExampleResponsePacket>(
    new GetExampleRequestPacket
    {
        ExampleId = 1
    },
    token).ConfigureAwait(false);
```

`RequestAsync<T>` 会

1. 确保已经完成 Hello 握手
2. 序列化请求
3. 发送到服务端
4. 等待指定类型的响应
5. 超时后抛出 `TimeoutException`

客户端不需要为响应包单独写解析器，响应由 `NetworkClient` 反序列化并按类型匹配回对应的请求

## 7. 添加数据提供方法

如果新功能需要读存档或配置，优先在对应的 Provider 中增加方法：

```text
PlayerProvider
RoleProvider
TeamProvider
StageProvider
InventoryProvider
```

然后在 `PacketDataProvider` 暴露一个稳定的入口：

```csharp
public ExampleData BuildExample(uint id) => Examples.BuildExample(id);
```

## 8. 常见错误

### 类型无法反序列化

检查：

- 是否注册了 `Union`
- 请求和响应编号是否唯一
- `TypeId` 是否唯一

### 收到包但没有处理器

检查：

- `PacketRegistryService.StartAsync` 是否注册
- 注册的泛型类型是否与实际包类型一致
- 客户端是否发送了错误的请求包

### 字段值总是默认值

检查：

- `[Key]` 编号是否一致
- 客户端和服务端是否使用同一个字段编号
- 是否误用了 `Key(0)` 或 `Key(1)`

### 客户端一直超时

检查：

- 服务端是否返回了匹配的响应类型
- 服务端是否真的执行了 `Send`
- 请求和响应是否在同一个连接生命周期内

### 修改包结构后旧数据无法读取

内部协议版本由 `ProtocolInfo.ProtocolVersion` 控制，字段新增通常可以保持兼容，但不要随意删除或复用旧字段编号

如果需要不兼容修改，应提升协议版本并同步客户端和服务端
