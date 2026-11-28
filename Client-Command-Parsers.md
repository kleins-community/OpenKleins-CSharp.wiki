# 客户端命令包解析器

本文介绍如何为游戏原始业务命令增加客户端处理器

这里的“命令包”是游戏客户端发出的 CSPKG 业务命令, body 是游戏自己的 protobuf 数据

## 1. 调用链

```text
Kleins
  -> Net.SendMsg
  -> OpenKleins.Patcher.BusinessSendHook
  -> GameBridge
  -> OpenKleins.Client.NetworkClient.HandleGameAsync
  -> PacketHandler
  -> [GameCommand(...)] 处理器
  -> 生成 protobuf 响应 body
  -> 原游戏回调
```

处理器只负责

- 读取游戏命令 body
- 调用本地服务端接口
- 把服务端结果转换成游戏期望的 protobuf body

## 2. 处理器模板

下面的 `ExampleRequestPacket` 和 `ExampleResponsePacket` 在实际开发时替换成已经注册的数据包类型

```csharp
using OpenKleins.Client.Packets.Abstract;
using OpenKleins.Client.Serialization;

namespace OpenKleins.Client.Packets
{
    [GameCommand(1234)]
    internal sealed class ExampleCommandPacketProcessor : ClientPacketProcessor
    {
        internal ExampleCommandPacketProcessor(ClientPacketSession session)
            : base(session)
        {
        }

        internal override async Task<byte[]> HandleAsync(
            GameCommandPacket packet,
            CancellationToken token)
        {
            var fields = ProtoReader.ReadFields(packet.Body);

            var id = ProtoReader.GetVarint(fields, 1, 0);

            var response = await Session.RequestAsync<ExampleResponsePacket>(
                new ExampleRequestPacket
                {
                    ExampleId = (uint)id
                },
                token).ConfigureAwait(false);

            var writer = new ProtoWriter();
            writer.WriteVarint(1, response.Value);
            return writer.ToArray();
        }
    }
}
```

## 3. 注册

`PacketHandler.Discover` 会扫描程序集自动注册

## 4. 命令号

- 命令号来自游戏客户端实际发送的值，例如 `[GameCommand(1156)]`
- 响应命令号由 `PacketHandler` 自动加一
- 处理器返回的只是响应 body，不要自己构造完整命令头，也不要自己设置命令号

## 5. 读取 protobuf

游戏 body 使用 protobuf wire format

读取入口

```csharp
var fields = ProtoReader.ReadFields(packet.Body);
```

常用方法

```csharp
ProtoReader.GetVarint(fields, 字段号, 默认值);
ProtoReader.GetString(fields, 字段号);
ProtoReader.GetBytes(fields, 字段号);
```

字段号来自游戏协议，必须通过抓包、反编译或现有代码确认

### 示例

```csharp
var actorId = ProtoReader.GetVarint(fields, 1, 0);
var name = ProtoReader.GetString(fields, 2);
var payload = ProtoReader.GetBytes(fields, 3);
```

如果字段缺失, `GetVarint` 返回默认值, `GetString` 返回空字符串, `GetBytes` 返回空数组，处理器必须自己判断必填字段是否合法

## 6. 读取嵌套消息

嵌套消息的 wire type 是 2，读取字节后再次解析

```csharp
var nestedBytes = ProtoReader.GetBytes(fields, 1);
var nestedFields = ProtoReader.ReadFields(nestedBytes);
var id = ProtoReader.GetVarint(nestedFields, 1, 0);
```

例如 `CSPlayerCenterData` 的 `AccId` 就是嵌套消息

```csharp
var dataFields = ProtoReader.ReadFields(packet.Body);
var accountBytes = ProtoReader.GetBytes(dataFields, 1);
var accountFields = ProtoReader.ReadFields(accountBytes);
var accountId = ProtoReader.GetVarint(accountFields, 1, 0);
```

## 7. 写入 protobuf

响应使用 `ProtoWriter`

```csharp
var writer = new ProtoWriter();
writer.WriteVarint(1, 123);
writer.WriteString(2, "OpenKleins");
writer.WriteInt32(3, 100);
writer.WriteBool(4, true);
```

嵌套消息

```csharp
var nested = new ProtoWriter();
nested.WriteVarint(1, accountId);

var body = new ProtoWriter();
body.WriteMessage(1, nested);
return body.ToArray();
```

### 注意事项

- 字段号必须和游戏协议一致
- `WriteVarint` 使用无符号 `ulong`
- `WriteInt32` 写入 `uint` 的 varint 表示
- `WriteString` 使用 UTF-8
- `WriteMessage` 会自动写入长度

## 8. 未知命令

如果没有匹配的处理器，`PacketHandler.HandleAsync` 返回

```text
命令号 + 1
原始序号
空 body
```

这保证游戏不会因为未知命令卡死，但游戏侧可能仍然需要有效数据。对于重要命令，应该补处理器，而不是长期依赖空响应

## 9. 常见错误

### 命令没有进入处理器

检查

- 游戏是否走了 `Net.SendMsg` 的 byte[] 重载
- 命令号是否写错

如果游戏走的是别的 Native 方法或 Overload, 需要编写 Harmony 补丁

### 字段解析为空

检查：

- protobuf 字段号
- wire type
- 是否把嵌套消息当成普通 varint
- 是否使用了错误的请求 body

### 响应后游戏没有反应

检查：

- 响应命令号是否自动加一
- body 是否缺少游戏必需的字段
- 是否返回了空 body
- 字段顺序是否影响游戏解析
- 嵌套消息是否写入了正确的字段号

### 请求超时

客户端命令处理器等待内部服务端响应，默认超时较短。

检查：

- 服务端是否注册了对应的 `RequestPacket`
- 服务端是否返回了正确类型的 `ResponsePacket`
- 服务端 Handler 是否抛异常
- 游戏命令是否在服务端处理完成前被取消
