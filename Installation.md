# 安装

## 支持情况

| 平台 | 状态 |
|---|---|
| Windows | ✔️ |
| Android | ⚠️ |
| Linux | ⚠️ |
| macOS (OSX) | ❌ |

## Windows

### 前置条件

- 通过 Steam 安装的《环行旅舍》
- Windows 10/11 x64

### 安装步骤

1. 从 [GitHub Releases](https://github.com/kleins-community/OpenKleins-CSharp/releases) 下载 `windows.zip`

2. 解压到一个可写目录，不要直接解压到游戏目录。解压后应该有以下内容

   ```text
   OpenKleins.Launcher.exe
   loader/
   plugin/
   server/
   licenses/
   README.md
   ```

3. 运行 `OpenKleins.Launcher.exe`

4. 选择语言，然后选择游戏目录。启动器会执行以下步骤

   - 校验是否为正确目录
   - 如果游戏目录下没有 `BepInEx`, 复制 `loader/` 中的 BepInEx 和 doorstop 文件
   - 把 `plugin/` 复制到 `BepInEx/plugins/OpenKleins`
   - 可选启动本地服务端

5. 如果启动器没有启动服务端，请手动运行 `server/OpenKleins.Server.exe`

6. 从 Steam 启动游戏

### 更新

1. 退出游戏和服务端
2. 下载新版本压缩包并覆盖旧目录
3. 重新运行 `OpenKleins.Launcher.exe`

启动器会比较已安装插件和游戏目录中插件的程序集版本，较旧时自动更新

`server/data` 保存配置、存档和日志，覆盖时不要删除它



## Linux (实验性, Proton)

> [!WARNING]
> Linux 用户必须通过 Steam Proton 运行 Windows 客户端，游戏本体没有 Linux 原生版本

### 前置条件

- 《环行旅舍》 Windows 版本
- 为游戏启用 Proton (Proton Experimental / GE-Proton)
- `protontricks` / `protontricks-launch`, 用于在游戏的 Proton prefix 中运行启动器和服务端

### 安装步骤

1. 在 Steam 中右键游戏 -> 属性 -> 兼容性，勾选“强制使用特定 Steam Play 兼容工具”，选择一个 Proton 版本

2. 先启动一次游戏，让 Steam 创建 Proton prefix, 然后退出

3. 找到 Steam 库中的 Windows 游戏目录

4. 安装 OpenKleins，二选一：

   - 通过 Proton 运行启动器：把 `OpenKleins.Launcher.exe` 添加为非 Steam 游戏，兼容性设置为 Proton, 运行后选择游戏目录
   - 使用 `protontricks-launch` 在游戏的 Proton prefix 中运行下列命令

     ```bash
     protontricks-launch --appid <AppID> OpenKleins.Launcher.exe
     ```

   - 手动安装：把 `loader/` 的内容复制到游戏根目录，把 `plugin/` 复制到 `BepInEx/plugins/OpenKleins`

5. 启动服务端，然后从 Steam 启动游戏



## Android (实验性)

> [!WARNING]
> Android 必须使用完整的游戏资源包，仅安装 APK 通常不足以运行。如果启动后卡在资源校验或进入登录界面后报配置表错误，优先检查资源包是否完整
>
> Android 已经内嵌服务端，不需要手动启动

### 前置条件

- 已安装并可正常工作的 LemonLoader
- 与当前游戏版本匹配的完整 Android 资源包 (`File_res` / `AB`)
- 已下载 `OpenKleins-android.zip` 和 `android-lib.zip`

### 安装步骤

1. 使用 LemonLoader 对游戏 APK 打补丁，然后重新安装游戏。请务必备份游戏资源数据！

2. 解压 `android.zip`

   ```text
   Mods/OpenKleins/OpenKleins.Patcher.Melon.dll
   Mods/OpenKleins/lua/
   ```

3. 解压 `android-lib.zip`

   ```text
   UserLibs/*.dll
   ```

4. 把 `Mods` 和 `UserLibs` 复制到以下目录

   ```text
   /storage/emulated/0/MelonLoader/com.bingkolo.kleins.cn/
   ```

5. 启动游戏 (初次启动会有几分钟的黑屏，此期间请不要息屏或退出)
