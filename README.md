# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v42（炮台伤害 / 加特林与物品修复 / 冰雪魔盒全池 / 全模式页 · 三端同步更新）

- 版本：`v17.2.1-etc.42`（`mgss-17.2.1-etc-v42.apk`，230,869,869 B，MD5 `9d602f1c77f56e5ae4f92ac1735c49bb`，versionCode 50）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.42>（CDN：<https://aka.doubaocdn.com/s/UjiNVgYUXe>）
- 更新：① 修改器「对局」页新增「炮台伤害倍率（×，全炮台）」，命中结算前对己方子弹统一乘算、结算后还原，存档 `ETC_TURRET_DMG_V1`；② 修复加特林在冰雪/剧情模式不显示、不能用的根因：`cms.ydi` 查不到时按冰雪表 `bto` → 原版完整表 `izo` 回退真实等级配置（加特林 1–13 级等），并增加 `nh.evh` 显示兜底；③ 修复 ET 盲盒卡片建造接口取不到地图 API 的问题，并修正剧情地图快捷按钮错标；④ 冰雪地图喵喵魔盒自选池由 32 项扩为 182 项全物品池，加特林 1–13 级置顶，可搜索翻页，未选则取消不消耗；⑤ 新增「模式」页，可直接启动经典、全部 8 张真实剧情图、猎梦者/彻底疯狂、伥鬼与天使/火力不足、七怪夜谈、森林有鬼（免时段限制）、孙小美不能死、局域网联机大厅，并解锁地图列表全部卡片；原版双人模式未实装不做假；⑥ 版本号统一 ETC v42，保留 v41 全部联机修复与网页外壳竖屏保护。

### 驱动器 v2.6.6（内嵌 v42 内核 · 三架构）

- 版本：`17.2.1-v2.6.6`（`mgss-levi-driver-v2.6.6.apk`，219,419,264 B，MD5 `480b8374c051946d52412fb3aa115609`，versionCode 62）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>（CDN：<https://aka.doubaocdn.com/s/1DnkU5YFkD>）
- 更新：内嵌与核心 v42 完全一致的 runtime（bundle MD5 `a05cdd458c25bd274b946cf3fbc16d68`）与最新 `lan_core.js`（MD5 `dae42e0663460b6510609f392e0de612`）；保留 arm64-v8a / armeabi-v7a / x86_64 原生库与 NDK r28 `libc++_shared.so`。

### PC 免登录版 v1.0.12（Windows x64 · 同步 v42）

- 版本：`pc-v1.0.12`（`mgss-etc-pc-v1.0.12-win64.zip`，140,775,365 B，MD5 `a35722bce180f74430736a7b71c3db39`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.12>（CDN：<https://aka.doubaocdn.com/s/7T8ziUUyF7>）
- 更新：同步 v42 全部修复与最新网页包；`app.asar` 内 package.json 1.0.12、lan_core.js、bundle.js（MD5 `befe0737bccf1508cacf88ab8bc507b9`）、index.html 已核对；PE 文件版本 1.0.12.0。

### 网页完整版 v42

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>
- 同步 v42 游戏包与修复脚本；Service Worker 缓存 `mgss-etc-web-v42-20270101`；外壳版本行「v42 全面修订 2027-01-01」；bundle MD5 `befe0737bccf1508cacf88ab8bc507b9`，保留 v41 外壳与双层全屏竖屏锁定。
- 特性：手机全屏适配、电脑居中竖屏画框；单机完整；纯静态站无 Node 后端，联机请使用电脑版/安卓版，或在电脑运行仓库内 `helper/lan_core.js` 后网页连接本机助手。

### 验证与平台说明

- v42 已验证（云主机 Chromium 实测）：修改器 v42 面板与「对局」页炮台伤害倍率显示/保存/ hook 安装（`xaf`、`hhu`，存档 `ETC_TURRET_DMG_V1`）；模式页「剧情·冰雪 2」到剧情地图弹窗全部解锁、进入冰雪地图；冰雪地图喵喵魔盒 182 项含加特林 1–13 级，`gatling_1` 放置后 `cmsChildren=1`、`yxc=1.2`、`gZ[0].skin=build/gatling_1.png visible=true`、`kvo 219×219` 可显示；`doubleAt_13`、`icehockey_1` 放置成功；「森林有鬼」直接进入匹配（免时段）；APK/驱动器内 bundle 与 `mod.js` 哈希一致、签名与版本号校验通过；PC `app.asar` 关键文件与最新构建一致。
- 未实测边界：本机 Linux 无 KVM/安卓真机，未做安卓真机安装/跨设备 Wi-Fi 局域网联机实测；Windows exe 未在 Windows 实机启动（仅校验 asar 与 PE 资源）；纯静态网页不能裸跑联机房；“连麦”为实时文字而非语音；炮台伤害倍率已校验 hook 安装与存档，未做实战怪物掉血逐点对比；猎梦者·彻底疯狂/伥鬼与天使各子图仅验证真实入口链路，未逐张图打完一整局。

## 历史版本记录

- v41（`v17.2.1-etc.41`）：真实联机连接/房号手动输入/全员同步开局/权威时间与门钱包同步；同步 PC v1.0.11、驱动器 v2.6.5 与网页版 v41。
- v40（`v17.2.1-etc.40`）：优化局域网事件队列与轮询、缓解手机进房闪退；联机双身体/赠礼/退出审批修复；新增技能获取开关与三选一刷新 3 次；门严格 15 级粉色门上限；河神/肌肉蜜獾/喵喵魔盒修复；同步 PC v1.0.10、驱动器 v2.6.4 与网页版。
- v37（`v17.2.1-etc.37`）：修复联机内核 `libc++_shared.so` 缺少 `__emutls_get_address` 导致 `libnode.so` 加载失败；修复神秘房间 `sft()` 的 `Cannot set property 'visible' of undefined`；同步 PC v1.0.7、驱动器 v2.6.1 与网页版。
- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
