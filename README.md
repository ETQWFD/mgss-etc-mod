# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v39（局域网真实联机全面修复 · 三端同步更新）

- 版本：`v17.2.1-etc.39`（`mgss-17.2.1-etc-v39.apk`，230,853,485 B，MD5 `228ca00c978a9d1fa2265df1c3817081`，versionCode 47）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.39>（CDN：<https://aka.doubaocdn.com/s/UIFOgIVEhZ>）
- 更新：① 修复真人进房后被防穿墙逻辑拉回出生点/无法移动；房主与队员独立 `vuh` 身体、各自站在自己房间床位、WASD 实时同步、互见真实坐标与独立“玩家xxx·真人”头顶标签；② AI 不再抢占真人床位（房主端自动改派空床并重算路径）；③ 优化局域网发现：UDP 多次探测 + 超时 2.4s/2.6s，点击发现的房间直连 TCP，修复等很久才进房或进房时房间已解散；④ 队员退出需房主审批（拒绝保留/同意离开），房主退出自动解散并通知全员；准备状态按玩家独立记录不再串人；房主唯一权威同步，修复两套系统不同步/门与隐藏房状态；⑤ 首页左上角昵称按钮可真实保存自定义昵称；局内顶部“连麦/送礼/静音/大厅”工具条：实时文字喊话（非语音）+ 快捷短语，支持赠送金币/蜜露并由房主校验同步；⑥ ET 盲盒单次扣费/防重入/奖励去重、屏蔽异常河神池项（代码层修复，未做完整 UI 点击验收）；⑦ 应用内检查更新正确解析完整下载 URL（apkUrl/pcUrl/webUrl）。v37 内核与神秘房间修复、v38 网页无声/触摸/崩溃修复全部保留。

### 驱动器 v2.6.3（内嵌 v39 内核 · 三架构）

- 版本：`17.2.1-v2.6.3`（`mgss-levi-driver-v2.6.3.apk`，219,402,880 B，MD5 `2fcbe7c52b7a275f9b857d1e550c9140`，versionCode 59）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>（CDN：<https://aka.doubaocdn.com/s/PkkyMLkwVS>）
- 更新：内嵌与核心 v39 完全一致的 runtime（bundle MD5 `3e67146fabe076b13d64630a36c8944e`）与最新 `lan_core.js`；保留 arm64-v8a / armeabi-v7a / x86_64 原生库与 NDK r28 `libc++_shared.so`。

### PC 免登录版 v1.0.9（Windows x64 · 同步 v39）

- 版本：`pc-v1.0.9`（`mgss-etc-pc-v1.0.9-win64.zip`，140,758,037 B，MD5 `9c60364cdda7ae23bf174754ba50656c`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.9>（CDN：<https://aka.doubaocdn.com/s/1OY0kb3BIZ>）
- 更新：同步 v39 全部联机修复与最新网页包；`app.asar` 内 package.json 1.0.9、lan_core.js、bundle.js、index.html 已核对与最新构建一致；保留固定 480×854 竖屏窗口、免登录与本地联机。

### 网页完整版 v39

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>（仓库提交 `cf60add`）
- 同步 v39 游戏包与修复脚本；Service Worker 缓存 `mgss-etc-web-v39-20261227`。
- 特性：手机全屏适配、电脑居中竖屏画框；单机完整；纯静态站无 Node 后端，联机请使用电脑版/安卓版，或在电脑运行仓库内 `helper/lan_core.js` 后网页连接本机助手。

### 验证与平台说明

- v39 已验证（双独立 Chromium + 两个真实 Node 联机内核进程）：双方各自进房独立站立与 WASD 移动，房主实时同步看到对方坐标与 `vuh`；头顶“玩家xxx·真人”标签位置正确；AI 改派不占真人床；赠送 50 蜜露双方钱包一致；退出申请 pending→拒绝保留→同意离开；房主关闭后双方自动退出；昵称按钮真实点击保存“小明同学”；APK/驱动器内 bundle 与 `mod.js` 哈希一致、签名与版本号校验通过；PC `app.asar` 四个关键文件与最新构建一致。
- 未实测边界：本机 Linux 无 KVM/安卓真机，未做安卓真机安装复测；Windows exe 未在本机启动（仅校验 asar 与 PE 资源）；未做真实跨设备 Wi-Fi 局域网联机测试；纯静态网页不能裸跑联机房；“连麦”为实时文字而非语音；ET 盲盒为代码层修复未做完整 UI 点击验收；“躺平秘方”未在源码/资源中找到对应条目，待进一步确认。

## 历史版本记录

- v37（`v17.2.1-etc.37`）：修复联机内核 `libc++_shared.so` 缺少 `__emutls_get_address` 导致 `libnode.so` 加载失败；修复神秘房间 `sft()` 的 `Cannot set property 'visible' of undefined`；同步 PC v1.0.7、驱动器 v2.6.1 与网页版。
- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
