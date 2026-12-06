# 联机时间控制 · Windows 一键安装

旧用户想启用自动更新，下载新版 Windows 包，全部解压后选「1. 安装玩家版」覆盖一次。以后从原快捷方式启动，扩展会自动检查并更新。网络暂时不可用时，会继续使用已安装的兼容版本。

让联机也能一起暂停、快进。搬物资时少等每件读条后的停顿，煮饭也跟游戏时钟一起走。支持《僵尸毁灭工程》**Build 42.22.2**。

当前搭配为 **工坊模组 MOD-2.2.8**（在 Steam 订阅）与 **引擎扩展 EXT-2.2.7**（在这里下载）。房主或专服和每位玩家都要加载扩展。开启了扩展自动更新的玩家，更新工坊后继续用原快捷方式，启动时会检查扩展。

1. 玩家和游戏内房主先在 Steam 订阅本模组。 [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3845572487)
2. 下载 Windows 安装包，右键选「全部解压缩」，打开解压后的文件夹，双击 **双击开始.cmd**。Windows 隐藏后缀时显示为「双击开始」。 [下载 Windows 安装包](https://github.com/syu2783561491-gif/consensus-fast-forward-full-pause/releases/download/tmp-time-v2.2.7/TMPTime-Extension-2.2.7-Windows.zip) · [免登录备用下载](https://gcore.jsdelivr.net/gh/syu2783561491-gif/consensus-fast-forward-full-pause@9d511b5877c353318ee231fce7c7278e107a27cb/downloads/TMPTime-Extension-2.2.7-Windows.zip)

## 只看你需要的这一段

**加入别人开的房间或专服**。退出游戏后点 **1. 安装玩家版**。先登录 Steam，再从桌面或开始菜单打开 **Project Zomboid - Multiplayer Time**。

**在游戏里点 Host 开房**。也是点 **1. 安装玩家版**，用同一个快捷方式启动。主菜单选「建立服务器 → 服务器设置 → 编辑配置文件」。在「Steam 创意工坊设置」添加本项目，在「模组设置」确认已启用「联机时间控制」。

**自己开 Windows 独立专服**。保存并停服。如果平时双击批处理开服，点 **3. 安装 Windows 独立专服版**，选择原来的启动脚本，再按提示选择要用的世界配置，让安装器启用模组。装好后用原脚本旁的 **Start-TMPTime-Server.cmd** 开服。

**用管理面板开的专服**。保存停服后，直接向支持导入扩展 ZIP 的面板上传面板版。从「模组管理 → 服务器扩展」导入，勾选「导入后立即启用」。在存档配置中添加工坊 ID `3845572487`、启用模组 ID `ConsensusFastForward` 后开服。 [下载面板扩展 ZIP](https://github.com/syu2783561491-gif/consensus-fast-forward-full-pause/releases/download/tmp-time-v2.2.7/TMPTime-Server-Panel-2.2.7.zip)

- **找不到游戏**。Steam 游戏库右键游戏，选「管理 → 浏览本地文件」，再在安装窗口选刚打开的文件夹。
- **卸载**。先退出游戏或停服，回到「双击开始.cmd」，点 **2** 卸载玩家版，或点 **4** 卸载批处理专服版。面板用户在扩展列表删除「联机时间控制 · 引擎扩展」。之后可用原入口启动。

## English quick install

**Windows · Build 42.22.2.** Subscribe to **Workshop mod MOD-2.2.8** on Steam and download **engine extension EXT-2.2.7** from this repository. The extension runs on the host or dedicated server and on each player's PC. If you have automatic extension updates enabled, update the Workshop mod and keep using your existing shortcut.

Extract the Windows ZIP and double-click **Install-TMPTime.cmd** to join or host. Then launch **Project Zomboid - Multiplayer Time** with Steam signed in. For a dedicated server, save and stop it, then run **Install-TMPTime-Server.cmd** or import the panel ZIP. Enable Workshop item `3845572487` and mod `ConsensusFastForward` in host or server settings. The player shortcut checks for compatible extension updates before launching. The matching **Uninstall** scripts remove the extension. [GitHub release](https://github.com/syu2783561491-gif/consensus-fast-forward-full-pause/releases/latest)
