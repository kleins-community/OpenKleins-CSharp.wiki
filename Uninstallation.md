# 卸载

> [!CAUTION]
> 删除 `server/data` 会同时删除本地服务端的配置、存档和日志。卸载前请先备份需要保留的存档

## Windows / Linux

1. 退出游戏和服务端

2. 删除插件

    删除 `<游戏目录>\BepInEx\plugins\OpenKleins`

3. 删除 BepInEx loader

    如果安装 OpenKleins 之前游戏目录中没有 `BepInEx`, 那么 loader 是启动器安装的，可以删除

    ```text
    <游戏目录>\BepInEx
    <游戏目录>\dotnet
    <游戏目录>\winhttp.dll
    <游戏目录>\doorstop_config.ini
    <游戏目录>\.doorstop_version
    ```

4. 删除启动器和服务端目录

    删除解压出来的 OpenKleins 目录

    ```text
    OpenKleins.Launcher.exe
    loader/
    plugin/
    server/
    launcher-settings.json
    ```



## Android

1. 删除 Mod

    ```text
    /storage/emulated/0/MelonLoader/com.bingkolo.kleins.cn/Mods/OpenKleins
    ```

2. 清理 UserLibs

    删除以下 OpenKleins 相关文件 (如果存在)

    ```text
    UserLibs/OpenKleins.Client.dll
    UserLibs/OpenKleins.Model.dll
    UserLibs/OpenKleins.Server.dll
    ```

    其余依赖 (`LiteNetLib`, `MessagePack`, `Serilog`, `Microsoft.Extensions.*`) 如果只有 OpenKleins 使用，也可以删除

3. 删除服务端数据

    ```text
    /storage/emulated/0/MelonLoader/com.bingkolo.kleins.cn/UserData/OpenKleins/server
    ```

    该目录包含配置、存档和日志，删除前请备份

4. LemonLoader

    LemonLoader 是独立组件，不会随 OpenKleins 卸载。如果不再需要，请按 LemonLoader 自己的说明卸载
