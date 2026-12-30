# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v41（真实联机连接 / 房号输入 / 同步开局 / 权威时间同步 · 三端同步更新）

- 版本：`v17.2.1-etc.41`（`mgss-17.2.1-etc-v41.apk`，230,869,869 B，MD5 `875abc1fff5165cf84762521744ecdb6`，versionCode 49）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.41>（CDN：<https://aka.doubaocdn.com/s/o7ra5SQN5M>）
- 更新：① 联机不再“换皮单机”：跳过官方 MatchingUI 每秒 70% 随机 AI 匹配动画，房主与加入玩家 flowReady 握手后广播 go，全员约 2 秒内同步进入同一局经典模式，各自独立房间与身体；② 局内倒计时/猎梦者/门/金币权威同步：房主快照补齐 gpp、ghostActive、wallets，客户端停本地倒计时改用房主 20Hz 快照；修复镜像钱包缺失与赠礼失败；③ “加入房间·5 位房号”支持点击/键盘直接输入房号、退格、回车加入，附近房间点击改为填入房号并现场 UDP 发现重连，删除缓存地址直连；④ 房主端口 45912 起回退并跳过 UDP 发现端口，自动换端口，修复 ECONNREFUSED；大厅显示直连地址与 TCP 监听状态；⑤ 保留 v40 全部修复（技能三选一刷新 3 次、门 15 级上限、河神/肌肉蜜獾/喵喵魔盒、内存与联机修复）与网页外壳全屏竖屏保护。

### 驱动器 v2.6.5（内嵌 v41 内核 · 三架构）

- 版本：`17.2.1-v2.6.5`（`mgss-levi-driver-v2.6.5.apk`，219,419,264 B，MD5 `9b46999800ffcfa7e062c189d37151e1`，versionCode 61）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>（CDN：<https://aka.doubaocdn.com/s/qzoMKsZUIU>）
- 更新：内嵌与核心 v41 完全一致的 runtime（Android bundle MD5 `50b204e4f2b37669490fd1f2b43a1394`）与最新 `lan_core.js`（MD5 `dae42e0663460b6510609f392e0de612`）；保留 arm64-v8a / armeabi-v7a / x86_64 原生库与 NDK r28 `libc++_shared.so`。

### PC 免登录版 v1.0.11（Windows x64 · 同步 v41）

- 版本：`pc-v1.0.11`（`mgss-etc-pc-v1.0.11-win64.zip`，140,765,468 B，MD5 `e7c62af4ee19bd8e2ccb150a27e58e28`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.11>（CDN：<https://aka.doubaocdn.com/s/A5J7CReHCp>）
- 更新：同步 v41 全部修复与最新网页包；`app.asar` 内 package.json 1.0.11、lan_core.js、bundle.js（MD5 `228aec9008475331a6b5cc4a29a0d28e`）、index.html 已核对；PE 文件版本 1.0.11.0。

### 网页完整版 v41

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>
- 同步 v41 游戏包与修复脚本；Service Worker 缓存 `mgss-etc-web-v41-20261230`；bundle MD5 `228aec9008475331a6b5cc4a29a0d28e`，保留 v41 外壳与双层全屏竖屏锁定。
- 特性：手机全屏适配、电脑居中竖屏画框；单机完整；纯静态站无 Node 后端，联机请使用电脑版/安卓版，或在电脑运行仓库内 `helper/lan_core.js` 后网页连接本机助手。

### 验证与平台说明

- v41 已验证（双独立 Chromium + 两个真实 Node 联机内核进程）：创建/加入房间、手动键盘输入 5 位房号并加入、准备、房主开始后两端约 2 秒内同步进入经典对局且各自独立身体/房间（host vuh 0、client vuh 1）；双端倒计时/怪物位置一致、移动实时同步、聊天、金币双向赠礼到账、门升级双向同步；房主单独开始可正常进局；APK/驱动器内 bundle 与 `mod.js` 哈希一致、签名与版本号校验通过；PC `app.asar` 关键文件与最新构建一致。
- 未实测边界：本机 Linux 无 KVM/安卓真机，未做安卓真机安装/跨设备 Wi-Fi 局域网联机实测；Windows exe 未在 Windows 实机启动（仅校验 asar 与 PE 资源）；纯静态网页不能裸跑联机房；“连麦”为实时文字而非语音。

## 历史版本记录

- v40（`v17.2.1-etc.40`）：优化局域网事件队列与轮询、缓解手机进房闪退；联机双身体/赠礼/退出审批修复；新增技能获取开关与三选一刷新 3 次；门严格 15 级粉色门上限；河神/肌肉蜜獾/喵喵魔盒修复；同步 PC v1.0.10、驱动器 v2.6.4 与网页版。
- v37（`v17.2.1-etc.37`）：修复联机内核 `libc++_shared.so` 缺少 `__emutls_get_address` 导致 `libnode.so` 加载失败；修复神秘房间 `sft()` 的 `Cannot set property 'visible' of undefined`；同步 PC v1.0.7、驱动器 v2.6.1 与网页版。
- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
