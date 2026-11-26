# 联机时间控制 · Windows 一键安装

[打开 GitHub 下载页](https://github.com/syu2783561491-gif/consensus-fast-forward-full-pause/releases/latest) · [订阅 Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3845572487)


适用于《僵尸毁灭工程》**Build 42.22.2**。本包带有支持 **40× 分钟补算**的房主和专服扩展。玩家、房主以及运行独立专服的电脑按各自场景安装即可。

如果窗口提示版本不匹配，请先在游戏主菜单核对版本号。确保 Steam 游戏和专服都处于 **42.22.2** 再安装。

2.1.1 修复了快进时批量搬运每组仍按现实时间等候的问题。游戏内房主和专服更新扩展即可启用，入服玩家可继续使用原兼容扩展。

## 下载哪个文件

- **TMPTime-Extension-2.1.1-Windows.zip** 给加入房间的玩家、游戏内房主，以及平时用批处理开服的 Windows 专服管理员。打开上面的下载页，在 **Assets（附件）** 中下载。右键 ZIP，点 **全部解压缩**，打开解压出的文件夹，双击 **双击开始.cmd**。Windows 隐藏扩展名时，文件显示为 **双击开始**。
- **TMPTime-Server-Panel-2.1.1.zip** 给支持导入扩展 ZIP 的专服管理面板。下载后直接交给面板导入。

## 选与你对应的用法

| 你要做什么 | 安装 | 安装后怎么用 |
| --- | --- | --- |
| **加入别人的房间或专服** | 订阅工坊，退出游戏，在菜单选 **1** | 打开并登录 Steam，再用桌面或开始菜单的 **Project Zomboid - Multiplayer Time** 启动，照常进服 |
| **在游戏里点 Host 开房** | 订阅工坊，退出游戏，在菜单选 **1**，和普通玩家用同一个快捷方式 | 主菜单点「建立服务器 → 服务器设置 → 编辑配置文件」，在「Steam 创意工坊设置」添加该项目，并在「模组设置」确认启用「联机时间控制」。保存后开房 |
| **Windows 独立专服，用批处理开服** | 保存并停服，在菜单选 **3**，选择平时用的 `.bat` 或 `.cmd`。按提示选择对应世界的 `.ini`，自动启用模组 | 用原脚本旁生成的 **Start-TMPTime-Server.cmd** 开服 |
| **Windows 独立专服，用管理面板开服** | 保存并停服，在面板导入 **TMPTime-Server-Panel-2.1.1.zip**，勾选启用 | 用面板添加工坊项目并确认模组启用，再启动 |

[订阅「联机时间控制」](https://steamcommunity.com/sharedfiles/filedetails/?id=3845572487)

专服的工坊 ID 是 **3845572487**，模组 ID 是 **ConsensusFastForward**。如果你用记事本设置专服，在对应世界的 `.ini` 中，给 `WorkshopItems=` 补上 `3845572487`，给 `Mods=` 补上 `ConsensusFastForward`。已有内容时，用英文分号追加。仅作为玩家加入别人专服时，选 **1** 即可。

## 怎么更新或卸载

- **更新**。退出游戏或停服后再运行对应的安装项。批处理专服可以选择原启动脚本或之前生成的 **Start-TMPTime-Server.cmd**。面板用户导入新 ZIP，再启动服务器。
- **卸载玩家版**。退出游戏后，在「双击开始.cmd」选 **2**。之后可以从 Steam 启动游戏。
- **卸载批处理专服版**。停服后在「双击开始.cmd」选 **4**，选择原来的启动脚本。安装器会还原它填入且后来未经修改的配置项。以后回原脚本开服。
- **卸载面板版**。停服后在面板的服务器扩展列表关闭或删除「联机时间控制 · 引擎扩展」。要停用工坊模组时，在对应世界的模组设置移除它。

游戏里的时间设置默认收起，点倍率条左侧 `+` 展开，点 `-` 收起。黄色 `!` 提示有投票或同键请求。

## English quick start

Download the Windows ZIP under **Assets**, select **Extract All**, then open the extracted folder. Joining players and in-game hosts can use **Install-TMPTime.cmd** and launch from **Project Zomboid - Multiplayer Time**. For a Windows dedicated server with a batch-file launcher, stop the server and run **Install-TMPTime-Server.cmd**. Select your original launcher and optionally the world's `.ini` to enable the mod. Start the server using **Start-TMPTime-Server.cmd**. If your panel supports importing extension ZIPs, import **TMPTime-Server-Panel-2.1.1.zip** and enable it. The Workshop item is **3845572487** and the mod ID is **ConsensusFastForward**. The matching **Uninstall** scripts remove the extension. The ZIP includes step-by-step instructions.
