dsh-session-tools —— macOS 安装包
原创作者：Weilong　·　MIT 开源（保留署名即可自由使用、修改、再分发）
==========================================================

这个包里有三样东西：
  install-mac.command    安装器（双击运行）
  patch-manifest.mjs     改 profile/package.json 用的小脚本，安装器自己会调
  dsh-session-tools/     插件本体（版本号看它自己的 package.json）

--------------------------------------------------------------
先说清楚：没在真 Mac 上验证过
--------------------------------------------------------------
插件本体是纯 Node + 浏览器 bundle，代码里没有 Windows 专属逻辑（打开文件那步
已经按 win32 / darwin / linux 分了支），所以在 macOS 上应该能用。
但安装器是我在 Windows 的 Git Bash 里跑通的，**没有在真 Mac 上跑过**。
装完如果菜单没出现，把终端输出发给作者，照着修。

基础要求：DeepSeek Harness 桌面端（macOS 版）已装好并至少启动过一次
（要让它先把 ~/.dsh 目录建出来）。

--------------------------------------------------------------
怎么装
--------------------------------------------------------------
1. 完全退出 DeepSeek Harness（⌘Q，不是关窗口）。
2. 解压这个 zip，进入解压出来的文件夹，双击 install-mac.command。
   · 提示"无法打开，因为来自身份不明的开发者"：
     右键点这个文件 → 打开 → 仍要打开；或者打开"终端"后执行：
       cd <这个文件夹> && bash install-mac.command
   · 提示没有执行权限（zip 解压后可能丢）：
       chmod +x install-mac.command
   注意：install-mac.command 必须和 dsh-session-tools 文件夹在同一层，
   单独把它拎出来放别处会报"找不到插件内容"。
3. 看到「安装完成」后，重新打开 DeepSeek Harness。

安装器只动 ~/.dsh 里的三处：
    plugins/dsh-session-tools/                        插件源码
    profiles/<profile>/package.json                   加一条依赖 + 一条 bundles 条目（先备份 .bak-*）
    profiles/<profile>/node_modules/dsh-session-tools/ 实际被加载的那份

插件零外部依赖：pnpm 装不上时安装器会自动退化成"直接复制"，
这条路在 macOS 上通常更稳（不需要联网、不会卡在 registry）。

--------------------------------------------------------------
其它命令
--------------------------------------------------------------
  bash install-mac.command --status      看看装到哪一步了
  bash install-mac.command --uninstall   卸载（会话数据一个都不碰）

校验装好没有：
  curl -s -X POST http://127.0.0.1:19387/session-tools/api \
       -H 'content-type: application/json' -d '{"op":"ping"}'
  返回里 version 应该等于插件 package.json 里的版本，author 是 Weilong。

--------------------------------------------------------------
mac 上已知的差异（不影响使用）
--------------------------------------------------------------
· 「可能被占用」标记基本不会出现：Windows 有强制共享锁，macOS 没有，
  那里探测不到占用是正常的，删除照样能删。
· 「在文件夹中显示」走 Finder 的 open -R。
· 回收站是插件自己的 ~/.dsh/trash/，不是 macOS 的"废纸篓"。
· 强制结束并删除在 macOS 上同样可用：先取消回合，再硬拆宿主里的会话对象。
· 0.5.16 起删除的判定改了：只有"正开在主面板"或"真有 agent 在跑"才等一下，
  其它情况点一次直接删，不再要求先点强制。
