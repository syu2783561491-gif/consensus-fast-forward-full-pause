# 联机时间控制 · Windows 一键安装

默认开启个人快进。自己读书、搬东西时，队友还能照常行动。也能切换到全服暂停和快进。搬物资时少等每件读条后的停顿，煮饭也跟游戏时钟一起走。支持《僵尸毁灭工程》**Build 42.23.0 和 42.22.2**。

当前版本为 **工坊模组 MOD-2.3.0**、**引擎扩展 EXT-2.2.9** 和 **启动面板 1.0.2**。房主或专服和每位玩家都要加载扩展。玩家和服务器请使用相同的游戏版本。Steam 更新后，已装启动面板的玩家选「带扩展启动」或「检测更新」就能升级。专服管理员请先保存停服，再安装新版扩展。

1. 玩家和游戏内房主先在 Steam 订阅本模组。 [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3845572487)
2. 下载 **TMPTime-Extension-2.2.9-Windows.zip**，右键选「全部解压缩」。打开解压后的文件夹，双击 **双击开始.cmd**。Windows 隐藏后缀时显示为「双击开始」。 [下载 Windows 安装包](https://github.com/syu2783561491-gif/consensus-fast-forward-full-pause/releases/download/tmp-time-v2.2.9/TMPTime-Extension-2.2.9-Windows.zip) · [免登录备用下载](https://gcore.jsdelivr.net/gh/syu2783561491-gif/consensus-fast-forward-full-pause@3fdee8eb4a6b65af5c9548f90020972608076bb3/downloads/TMPTime-Extension-2.2.9-Windows.zip)

## 只看你需要的这一段

**加入别人开的房间或专服**。退出游戏，点 **1. 安装玩家版**，按提示退出 Steam。装好后重新打开并登录 Steam。双击桌面的 **Project Zomboid - Multiplayer Time**，或在 Steam 游戏库点「开始游戏」，然后选「带扩展启动」。面板也可原版启动、检测更新和卸载扩展。

**Steam 启动时没有弹出面板**。用安装器提供的「复制 Steam 启动选项」，打开 Steam 游戏库中本游戏的「属性 → 通用 → 启动选项」，将选项粘贴进去。桌面快捷方式也可以直接打开面板。 [Steam 启动选项说明](https://help.steampowered.com/en/faqs/view/7D01-D2DD-D75E-2955)

**在游戏里点 Host 开房**。也是点 **1. 安装玩家版**，从任一入口选择「带扩展启动」。主菜单选「建立服务器 → 服务器设置 → 编辑配置文件」。在「Steam 创意工坊设置」添加本项目，在「模组设置」确认已启用「联机时间控制」。

**自己开 Windows 独立专服**。保存并停服。如果平时双击批处理开服，点 **3. 安装 Windows 独立专服版**，选择原来的启动脚本，再按提示选择要用的世界配置，让安装器启用模组。装好后用原脚本旁的 **Start-TMPTime-Server.cmd** 开服。

**用管理面板开的专服**。保存停服后，直接向支持导入扩展 ZIP 的面板上传面板版。从「模组管理 → 服务器扩展」导入，勾选「导入后立即启用」。在存档配置中添加工坊 ID `3845572487`、启用模组 ID `ConsensusFastForward` 后开服。 [下载面板扩展 ZIP](https://github.com/syu2783561491-gif/consensus-fast-forward-full-pause/releases/download/tmp-time-v2.2.9/TMPTime-Server-Panel-2.2.9.zip) · [免登录备用下载](https://gcore.jsdelivr.net/gh/syu2783561491-gif/consensus-fast-forward-full-pause@3fdee8eb4a6b65af5c9548f90020972608076bb3/downloads/TMPTime-Server-Panel-2.2.9.zip)

- **旧版提示「发现其他程序创建的同名文件夹」**。下载 **启动面板 1.0.2**，解压后双击「双击开始」并选 **1**。如果弹出「恢复安装」，点「是」，安装器会先完整备份旧安装目录。
- **找不到游戏**。Steam 游戏库右键游戏，选「管理 → 浏览本地文件」，再在安装窗口选刚打开的文件夹。
- **选「带扩展启动」后游戏退出**。覆盖安装启动面板 **1.0.2**。新版会显示启动错误，并在 `%LOCALAPPDATA%\TMPTime\Workshop3845572487` 中保存最近一次带扩展启动的日志。
- **卸载**。退出游戏后，在启动面板选择「卸载扩展」，也可打开「双击开始.cmd」点 **2**。按提示退出 Steam，使原有 Steam 启动选项恢复。批处理专服停服后点 **4**。面板用户在扩展列表删除「联机时间控制 · 引擎扩展」。

## English quick install

**Windows · Build 42.23.0 and 42.22.2.** Subscribe to **Workshop mod MOD-2.3.0** on Steam. **Launcher 1.0.2** bundles **engine extension EXT-2.2.9**. Existing players can update through the launcher after the Workshop download finishes.

Extract the Windows ZIP and run **Install-TMPTime.cmd** to join or host. If setup offers to repair the installation, choose Yes to back up the previous folder and reinstall. Exit Steam when prompted, reopen it after setup, and sign in. Use **Project Zomboid - Multiplayer Time** on the desktop or **Play** in the Steam library. The launch panel lets you start with the extension, start the original game, check for updates or uninstall the extension. If setup cannot apply the Steam setting, copy its provided launch options into **Properties → General → Launch Options**.

For a dedicated server, save and stop it, then run **Install-TMPTime-Server.cmd** or import the panel ZIP. Enable Workshop item `3845572487` and mod `ConsensusFastForward` in host or server settings. [GitHub release](https://github.com/syu2783561491-gif/consensus-fast-forward-full-pause/releases/latest)
