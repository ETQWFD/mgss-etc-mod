# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v37（免登录 · 联机内核加载失败修复 + 神秘房间空引用崩溃修复）

- 版本：`v17.2.1-etc.37`（`mgss-17.2.1-etc-v37.apk`，230,837,101 B，MD5 `1cbecb216829acfe8072620009f7f6f7`，versionCode 45）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.37>
- 更新：① 修复点击“创建房间/加入房间”报 `UnsatisfiedLinkError: cannot locate symbol "__emutls_get_address" referenced by libnode.so`：核心 APK 的 `arm64-v8a` / `armeabi-v7a` 均替换为 NDK r28 的 `libc++_shared.so`（原 LayaNative 旧版缺该符号），并核验 `liblayaair.so` 原需 libc++ 符号全部覆盖；② 修复进入神秘隐藏房间报 `TypeError: Cannot set property 'visible' of undefined`：`sft()` 增加 `deq/lpb` 空值保护，节点不存在时直接隐藏 `mysteryLock` 并执行开门回调，不再中断游戏；③ 同步 PC v1.0.7 与网页完整版 <https://etqwfd.github.io/mgss-etc-web/>。延续免登录直接玩与全部已有修复。

### 驱动器 v2.6.1（内嵌 v37 内核 · 三架构）

- 版本：`17.2.1-v2.6.1`（`mgss-levi-driver-v2.6.1.apk`，219,386,496 B，MD5 `fb174a4187ccbc4483e3eef87136fda4`，versionCode 57）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>
- 更新：内嵌与核心 v37 一致的 runtime 与最新 `lan_core.js`（已修复神秘房间空引用崩溃）；保留 arm64-v8a / armeabi-v7a / x86_64 nodejs-mobile 原生库与 NDK r28 `libc++_shared.so`；动态宿主免登录直接启动。

### PC 免登录版 v1.0.7（Windows x64 · 神秘房间崩溃修复）

- 版本：`pc-v1.0.7`（`mgss-etc-pc-v1.0.7-win64.zip`，232,010,105 B，MD5 `b0aa9e9bdec730e711b3bf65079852de`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.7>
- 更新：同步 v37 游戏脚本，修复 `Cannot set property 'visible' of undefined` 神秘房间崩溃；保持固定 480×854 竖屏窗口、本地局域网内核与全部已有修复。

### 网页完整版

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>
- 特性：手机全屏适配、电脑居中竖屏画框；单机全关卡/修改器/魔盒/黑市/存档完整；纯静态站无法运行 Node，桌面联机可下载仓库内 `helper/lan_core.js` 启动本机助手，安卓客户端可直接与运行助手的电脑互通。

### 验证与平台说明

- v37 已通过 ELF 符号校验（两个 ABI 的 `libc++_shared.so` 均导出 `__emutls_get_address`，`libnode.so` 可解析；`liblayaair.so` 原需符号全部覆盖）、Node 模拟单测（`deq/lpb` 为空时 `sft()` 不抛异常、隐藏门锁并回调开门）、JS 语法检查、PC Web 浏览器实测进入对局；核心/驱动器/PC 包的签名、16KB zipalign 与 bundle 哈希完成静态校验。
- 当前 Linux 构建环境无安卓真机/KVM，本轮未做华为真机复测；若仍失败请反馈机型与 `getconf PAGE_SIZE`。预编译 `libnode.so` 仍为 4KB 对齐，Android 15+ 16KB 内存页设备有加载风险。
- iOS 无 Xcode/苹果签名证书，无法生成可安装 IPA；本版不提供伪造 IPA。

## 历史版本记录

- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
