# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v44（房主唯一权威地图 · 中央集合自由选房 · 联机全面修复 · 三端同步）

- 版本：`v17.2.1-etc.44`（`mgss-17.2.1-etc-v44.apk`，230,902,637 B，MD5 `690eb7fa3d88ffad3a0dbba36fbfb819`，versionCode 52，内置 `ETC_BUILD_VERSION = 44`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.44>（CDN：<https://aka.doubaocdn.com/s/4qje3nfdfP>）
- 更新：① 服务端唯一权威地图：房主开局广播 `mapInit`（房间布局/集合点/地图哈希），服务端校验后队员直接加入同一局，不再两端各自生成不同地图；② 所有真人出生在地图正中间集合点（按座位左右/上下错开半个身位），自由移动挑选心仪房间，不再开局被传送进固定房或直接上床；③ 动态选房：真人走到空床正常上床→`roomClaim` 先到先得→房主核验；被其他真人或已睡 AI 占用则拒绝并强制起床回中央，未睡的 AI 自动改去其他空房；④ 修复选房回退后被旧快照写回旧房间号、刚上床瞬间自己的床被旧快照关闭的问题；真人标签按稳定 id 跟随、上下错开、走动时不被顶部任务条遮挡；⑤ 修正内置版本号为 44，检查更新不再误报；保留 v43 的 15Hz 有序移动同步、淘汰播报、赠礼幂等、真实语音开麦，以及 v42 的炮台伤害倍率、加特林/冰雪物品显示与使用修复、182 项魔盒全池与全模式页。

### 驱动器 v2.6.8（内嵌 v44 内核 · 三架构）

- 版本：`17.2.1-v2.6.8`（`mgss-levi-driver-v2.6.8.apk`，219,452,032 B，MD5 `3f369ac9445ece2b7f7544744ed797db`，versionCode 64）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>（CDN：<https://aka.doubaocdn.com/s/HuJkQShk1V>）
- 更新：内嵌与核心 v44 完全一致的 runtime（bundle MD5 `3bc5492643d04a6f1d78b6a71289fb13`，含 `ETC_BUILD_VERSION = 44`）与 v44 `lan_core.js`（MD5 `fc458c5bc67255f47ecc73d57b561d09`）；保留 `RECORD_AUDIO`、`EtcVoice` 原生语音、持久连接/合批发送，以及 arm64-v8a / armeabi-v7a / x86_64 原生库与 NDK r28 `libc++_shared.so`。

### PC 免登录版 v1.0.14（Windows x64 · 同步 v44）

- 版本：`pc-v1.0.14`（`mgss-etc-pc-v1.0.14-win64.zip`，140,796,633 B，MD5 `8f20a53a88dc55655638576a929dfda7`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.14>（CDN：<https://aka.doubaocdn.com/s/CmxMYcDXrK>）
- 更新：同步 v44 全部联机修复与最新网页包；`app.asar` 内 package.json 1.0.14、bundle.js MD5 `517345de19e2f36e6891f4e402720f1b`（含 `ETC_BUILD_VERSION = 44`）、lan_core.js MD5 `fc458c5bc67255f47ecc73d57b561d09`；PE 文件版本 1.0.14.0，已移除 `.exe.bak`。

### 网页完整版 v44

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>（仓库 commit `cb5a40a90642f1f1086eeee1bd9d633312837994`）
- 同步 v44 游戏包与联机内核；Service Worker 缓存 `mgss-etc-web-v44-20270102`；外壳版本行「v44 房主唯一地图 · 中央集合自由选房 2027-01-02」；`play/js/bundle.js` MD5 `517345de19e2f36e6891f4e402720f1b`、`helper/lan_core.js` MD5 `fc458c5bc67255f47ecc73d57b561d09`，保留竖屏保护与双层全屏竖屏锁定。
- 特性：手机全屏适配、电脑居中竖屏画框；单机完整；纯静态站无 Node 后端，联机请使用电脑版/安卓版，或在电脑运行仓库内 `helper/lan_core.js` 后网页连接本机助手；网页语音需要 HTTPS 或 localhost 安全上下文。

### 验证与平台说明

- v44 已验证（云主机 Chromium 双独立浏览器上下文 + 两个 Node 联机内核实测，无控制台 Error）：房主 `(2001,1935)`、队员 `(2049,1949)` 出生于同一 `spawn={2025,1935}`，双方 `mapReady=true`、`mapMismatch=0`、`mapHash=98176b85` 一致；队员左移后 `(1998,1949)` 房主端远端实体实时一致；房主选 4 号房成功，队员选 4 号被拦截、选 7 号成功并把原目标 7 的 AI 重定向到 1 号；强制 AI 睡 6 号后队员强发认领被房主拒绝并强制起床回中央 `(2049,1949)`、`vuh=-1`，随后正常选 7 号成功；双方镜像 4/7 床占用状态一致；产币、赠礼（2 金币双方一致+播报）、淘汰播报与死亡标签隐藏、上床后任务条「领取」均通过；APK/驱动器内 bundle 与 `mod.js` 哈希一致、含 `ETC_BUILD_VERSION = 44`，签名证书一致、versionCode/权限校验通过；PC `app.asar` 关键文件与构建一致，PE 版本 1.0.14.0。
- 未实测边界：本机 Linux 云主机无安卓真机与 Windows 实机，未做两台安卓手机跨设备 Wi-Fi 实机复测；APK/驱动器完成重打包签名与内嵌文件校验但未在真机安装；Windows exe 仅校验 asar 与 PE 资源，未在 Windows 实机启动；纯静态网页不能裸跑联机房；网页麦克风需 HTTPS/localhost。

## 历史版本记录

- v43（`v17.2.1-etc.43`）：联机身份重名去重与标签、15Hz 有序合批移动、淘汰播报与死亡同步、赠礼冻结+txid 幂等、真实语音开麦；同步 PC v1.0.13、驱动器 v2.6.7 与网页版 v43。
- v42（`v17.2.1-etc.42`）：修改器新增炮台伤害倍率；修复加特林在冰雪/剧情模式不显示、不能用与部分物品不可用；冰雪地图喵喵魔盒自选池扩为 182 项全物品池（加特林 1–13 级置顶）；新增全模式直启页并解锁全部地图卡片；同步 PC v1.0.12、驱动器 v2.6.6 与网页版 v42。
- v41（`v17.2.1-etc.41`）：真实联机连接/房号手动输入/全员同步开局/权威时间与门钱包同步；同步 PC v1.0.11、驱动器 v2.6.5 与网页版 v41。
- v40（`v17.2.1-etc.40`）：优化局域网事件队列与轮询、缓解手机进房闪退；联机双身体/赠礼/退出审批修复；新增技能获取开关与三选一刷新 3 次；门严格 15 级粉色门上限；河神/肌肉蜜獾/喵喵魔盒修复；同步 PC v1.0.10、驱动器 v2.6.4 与网页版。
- v37（`v17.2.1-etc.37`）：修复联机内核 `libc++_shared.so` 缺少 `__emutls_get_address` 导致 `libnode.so` 加载失败；修复神秘房间 `sft()` 的 `Cannot set property 'visible' of undefined`；同步 PC v1.0.7、驱动器 v2.6.1 与网页版。
- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
