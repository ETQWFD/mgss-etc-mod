# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v40（联机同步 / 技能三选一 / 门上限 / 盲盒与道具修复 · 三端同步更新）

- 版本：`v17.2.1-etc.40`（`mgss-17.2.1-etc-v40.apk`，230,853,485 B，MD5 `23f185ac97bef7d87c7f20925150c2a7`，versionCode 48）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.40>（CDN：<https://aka.doubaocdn.com/s/OS0zv26xje>）
- 更新：① 手机进房闪退/内存过高：事件日志只保留最新 snapshot + 160 条并新增 1.25MB 上限，SSE 背压丢旧事件，安卓原生桥轮询与网页状态轮询降频；② 联机连接/实时同步：修复进房被误判解散、客户端身份被房主覆盖、双身体与两套系统不同步；赠送前同步最新钱包，金币/蜜露对方实时收到；保留退出审批、房主解散全退、自定义昵称、实时文字连麦；③ ETC 面板“对局”新增“技能获取”开关：开启后每局经典结束必弹三选一（不受新手等级/概率限制），三选一新增“刷新（剩余 3 次）”，每局可刷新 3 次，候选不足自动补足 3 个；④ 门升级严格锁定原版最高 15 级粉色门，不再无限升级；⑤ 河神自建/时间窗自动 appear 可用；肌肉蜜獾修正真实骨架路径并补空值/血量守卫，召唤后正常攻击；喵喵魔盒支持自选奖励；⑥ 保留 v37 内核与神秘房间修复、v38 网页无声/触摸/崩溃修复、v39 联机修复。

### 驱动器 v2.6.4（内嵌 v40 内核 · 三架构）

- 版本：`17.2.1-v2.6.4`（`mgss-levi-driver-v2.6.4.apk`，219,402,880 B，MD5 `05c70232365bb23eb5ae291dad5c3f01`，versionCode 60）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>（CDN：<https://aka.doubaocdn.com/s/ir1Vv1BKGH>）
- 更新：内嵌与核心 v40 完全一致的 runtime（bundle MD5 `59d70b23fef35275f0f22ac9f07064de`）与最新 `lan_core.js`（事件队列内存优化）；保留 arm64-v8a / armeabi-v7a / x86_64 原生库与 NDK r28 `libc++_shared.so`。

### PC 免登录版 v1.0.10（Windows x64 · 同步 v40）

- 版本：`pc-v1.0.10`（`mgss-etc-pc-v1.0.10-win64.zip`，140,757,378 B，MD5 `c7e8af5d2f870088ee52683241267720`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.10>（CDN：<https://aka.doubaocdn.com/s/6MP45moSWi>）
- 更新：同步 v40 全部修复与最新网页包；`app.asar` 内 package.json 1.0.10、lan_core.js、bundle.js、index.html 已核对与最新构建一致；保留固定 480×854 竖屏窗口、免登录与本地联机。

### 网页完整版 v40（2026-12-29 网页修订：全屏竖屏锁定 + UI 重设计）

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>
- 同步 v40 游戏包与修复脚本；Service Worker 缓存 `mgss-etc-web-v40-r2-20261229`；bundle MD5 `59d70b23fef35275f0f22ac9f07064de`。
- 网页修订：修复手机/浏览器全屏后被系统转横屏、Laya 竖屏画面被旋转导致“只能歪头玩”：外壳与 `play/index.html` 双层竖屏保护 + 全屏后自动 `screen.orientation.lock('portrait')`，竖屏保护层放进全屏元素内部，全屏横屏时显示“请保持竖屏游玩”而绝不显示侧翻画面；重设计外壳 UI（品牌顶栏、加载卡片、桌面信息面板、手机顶部悬浮全屏/刷新条、青金配色）。
- 特性：手机竖屏全屏铺满、电脑全屏居中竖屏画框；单机完整；纯静态站无 Node 后端，联机请使用电脑版/安卓版，或在电脑运行仓库内 `helper/lan_core.js` 后网页连接本机助手。

### 验证与平台说明

- v40 已验证（双独立 Chromium + 两个真实 Node 联机内核进程）：创建/加入房间、准备、开始后双方各自进房独立站立与移动实时同步、头顶“房主A·真人/队员B·真人”标签、聊天、金币互赠（5/2）两端钱包变化且对方收到、退出申请需房主同意、房主解散全员退出；技能三选一弹窗与刷新 3 次（3→2→1、卡片重抽）实测；网页外壳页 iframe 加载正常；APK/驱动器内 bundle 与 `mod.js` 哈希一致、签名与版本号校验通过；PC `app.asar` 关键文件与最新构建一致。
- 未实测边界：本机 Linux 无 KVM/安卓真机，未做安卓真机安装/低内存闪结实测；Windows exe 未在 Windows 实机启动（仅校验 asar 与 PE 资源）；未做真实跨设备 Wi-Fi 局域网联机；纯静态网页不能裸跑联机房；“连麦”为实时文字而非语音；门 15 级上限、河神自建、肌肉蜜獾召唤、喵喵魔盒自选为代码层/浏览器实测，未做完整真机对局长流程点击回归。

## 历史版本记录

- v37（`v17.2.1-etc.37`）：修复联机内核 `libc++_shared.so` 缺少 `__emutls_get_address` 导致 `libnode.so` 加载失败；修复神秘房间 `sft()` 的 `Cannot set property 'visible' of undefined`；同步 PC v1.0.7、驱动器 v2.6.1 与网页版。
- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
