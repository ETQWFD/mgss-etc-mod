# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v38（网页无声/卡顿延迟/崩溃/手机触摸修复 · 三端同步更新）

- 版本：`v17.2.1-etc.38`（`mgss-17.2.1-etc-v38.apk`，230,837,101 B，MD5 `f437bef49d137d202e5a6f4646f2da42`，versionCode 46）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.38>
- 更新：① 网页版无声修复：新增 Web 音频解锁层，任意触摸/点击/按键手势恢复 AudioContext、重新播报被浏览器拦截的 BGM/媒体元素（支持 iframe 与手机浏览器）；② 手机网页触摸修复：新增 `__ETC_PC_DESKTOP__`，手机浏览器不再启用 PC 鼠标拖拽保护与 WASD 键盘，恢复原始触摸拖拽；③ 静态网页无本地联机助手时不再无限连接 SSE/轮询 localhost，只做一次 `/api/health` 探测并显示清晰提示；有 helper 时正常连接；`lan_core.js` 增加 `Access-Control-Allow-Private-Network` 支持 HTTPS 页面访问本机 helper；④ 网页易崩溃修复：WebGL 上下文丢失自动重载恢复（15 秒最多 2 次，之后显示重新加载按钮），加载遮罩等待游戏主场景 ready 消息后收起，10 秒未完成显示“重新加载游戏”，Service Worker 缓存升级 v38；⑤ 同步核心 APK v38、驱动器 v2.6.2、PC v1.0.8 与网页完整版 <https://etqwfd.github.io/mgss-etc-web/>。v37 的 `libc++_shared.so` 符号修复与神秘房间 `sft()` 空值保护全部保留。

### 驱动器 v2.6.2（内嵌 v38 内核 · 三架构）

- 版本：`17.2.1-v2.6.2`（`mgss-levi-driver-v2.6.2.apk`，219,386,496 B，MD5 `5809efb03aa4b7efbb0785213ca076e7`，versionCode 58）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>
- 更新：内嵌与核心 v38 一致的 runtime（bundle 哈希一致）与最新 `lan_core.js`；保留 arm64-v8a / armeabi-v7a / x86_64 nodejs-mobile 原生库与 NDK r28 `libc++_shared.so`；动态宿主免登录直接启动。

### PC 免登录版 v1.0.8（Windows x64 · 网页修复同步）

- 版本：`pc-v1.0.8`（`mgss-etc-pc-v1.0.8-win64.zip`，140,139,467 B，MD5 `7838d0e624615a07a9451f214507af59`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.8>
- 更新：同步 v38 网页与修复脚本；重新打包并写入 1.0.8.0 版本信息；压缩包不再包含 211MB 的 `.exe.bak`（体积 232MB → 140MB）；保留固定 480×854 竖屏窗口、本地局域网内核与全部已有修复。

### 网页完整版 v38

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>（仓库提交 `5e03d09`）
- 修复：① 手机浏览器/iframe 无声（首次触摸/点击自动解锁 AudioContext 并重试被拦截的 BGM/媒体播放）；② 手机网页触摸拖拽被 PC 鼠标保护误拦；③ 无本地 helper 时联机页无限重试导致卡顿（现在只做一次 health 探测并显示提示，有 helper 可正常建房）；④ WebGL 上下文丢失自动恢复与加载遮罩/重试按钮，避免黑屏假死；⑤ Service Worker 缓存 `mgss-etc-web-v38-20261226`。
- 特性：手机全屏适配、电脑居中竖屏画框；单机全关卡/修改器/魔盒/黑市/存档完整；纯静态站不能运行 Node，联机请使用电脑/安卓版，或在电脑运行仓库内 `helper/lan_core.js`。

### 验证与平台说明

- v38 已验证：Playwright 手机触屏（390×844）与桌面（1280×800）打开网页外壳与游戏本体，欢迎页 → 主菜单 → 进入对局，BGM 正常播放、无 PAGEERROR、加载遮罩 2.3 秒内收起；模拟自动播放被拒绝后首次触摸恢复 BGM；无 helper 只发一次 `/api/health`，有 helper 后 health → SSE → 创建房间成功；桌面/手机 `__ETC_PC_DESKTOP__` 分别为 true/false。
- 已静态校验：核心 APK 与驱动器 APK 签名、版本号、16KB zipalign；核心 APK 与驱动器 runtime 的 bundle 均与 `mod.js` 一致（MD5 `77ac3ef3f568775810d01a5d67b1b2d8`）；`libc++_shared.so` 导出 `__emutls_get_address`；PC `app.asar` 内含 v38 `pc_shim.js`/bundle 与 `package.json` 1.0.8，PE 版本资源 1.0.8.0。
- 未实测边界：当前 Linux 构建环境无安卓真机/KVM，未做华为真机复测；无 Wine，Windows exe 未在本机实际启动（仅校验 asar 与 PE 资源）；iOS 无 Xcode/签名证书，不提供 IPA。预编译 `libnode.so` 仍为 4KB ELF 页对齐，Android 15+ 16KB 内存页设备有加载风险。

## 历史版本记录

- v37（`v17.2.1-etc.37`）：修复联机内核 `libc++_shared.so` 缺少 `__emutls_get_address` 导致 `libnode.so` 加载失败；修复神秘房间 `sft()` 的 `Cannot set property 'visible' of undefined`；同步 PC v1.0.7、驱动器 v2.6.1 与网页版。
- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
