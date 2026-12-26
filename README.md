# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v34（免登录 · 真实局域网联机）

- 版本：`v17.2.1-etc.34`（`mgss-17.2.1-etc-v34.apk`，229,186,413 B，MD5 `6ba445a2bd593abcf3732b35691776c0`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.34>
- 更新：内置 Node.js 联机内核，新增真实局域网联机（同一 Wi-Fi 下手机与 PC 互通）；房号 5 位、最多 6 名真人（房主占 1 个名额），真人只当玩家，猎梦者固定 AI，空位自动由 AI 补位；全员准备后房主点击开始，各端自动进入对局并实时同步门/床/猎梦者；真人头顶显示“真人”标签，AI 无标签。延续免登录直接玩、全模式 15 级门、全模式黑店（原版 27 项）、隐藏房亮灯与钥匙、防穿墙、孙小美不能死/御剑、魔盒无限、去广告等修复。

### 驱动器 v2.5.0（内嵌 v34 内核 + Node.js 联机桥接）

- 版本：`17.2.1-v2.5.0`（`mgss-levi-driver-v2.5.0.apk`，219,370,112 B，MD5 `28d7de36c8058cb80181b146abe8a94c`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>
- 更新：动态宿主免登录直接启动，内嵌与核心 v34 逐文件一致的 runtime；增加 nodejs-mobile 原生库（arm64-v8a / armeabi-v7a / x86_64）与 `demo.EtcNodeBridge` 桥接，DexClassLoader 传入宿主原生库目录以便运行时加载 libetcnode.so/libnode.so。

### PC 免登录版 v1.0.4（Windows x64 · 真实局域网联机）

- 版本：`pc-v1.0.4`（`mgss-etc-pc-v1.0.4-win64.zip`，140,729,716 B，MD5 `ff99dc1c6cd9726d1395a8c9afc5d5bd`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.4>
- 更新：内置 Node.js 联机内核（TCP 45912 / UDP 45913 发现 / 本机控制 45911），新增真实局域网大厅与对局实时同步；可与手机版互通（5 位房号 / 最多 6 真人 / 准备后房主开始 / 自动进局 / 真人标签）；保持固定 480×854 竖屏窗口，禁止最大化与全屏。

## 历史版本记录

- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
