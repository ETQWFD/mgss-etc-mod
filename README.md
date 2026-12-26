# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v36（免登录 · 真机局域网启动/卡顿/房主同步修复）

- 版本：`v17.2.1-etc.36`（`mgss-17.2.1-etc-v36.apk`，229,202,797 B，MD5 `c94492ecbbaaebbf2e6ff85860ba3926`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.36>
- 更新：重构安卓原生 Node 桥接——Node 启动/创建房间/加入/准备/开始全部后台异步队列，JNI 立即返回、轮询取结果，不再阻塞游戏 JS 线程；高频对局同步信号改为非阻塞 fire-and-forget，消除卡顿；事件流改为纯 Java 回环 raw socket 轮询 `/api/poll`（绕开 SSE/HttpURLConnection/代理），只保留最新帧快照并限制单次回传 28 条；新增启动诊断状态与 20 秒超时提示；自动复用 45911 上已有本应用内核，端口被占用则换空闲控制端口；网卡优先 Wi-Fi/有线/私网，避免误选蜂窝网；`/api/health` 增加 `app: etc-lan` 标识，新增强制 `ETC_LAN_AUTOSTART=1` 兜底；`libetcnode.so` 用 NDK r28 重新编译为 16KB 页对齐，Java 预加载 c++_shared/node/etcnode。延续免登录直接玩、猎梦者穿墙不回弹、魔盒解除 3 技能上限、15 级门、原版 27 项黑店、隐藏房亮灯与钥匙、孙小美不能死/御剑、去广告与局域网门/血量/淘汰/转 AI/返回大厅等全部修复。

### 驱动器 v2.6.0（内嵌 v36 内核 + 异步 Node 桥接）

- 版本：`17.2.1-v2.6.0`（`mgss-levi-driver-v2.6.0.apk`，219,386,496 B，MD5 `48562578eaaa589a99a352d8397d75fd`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>
- 更新：内嵌与核心 v36 逐文件一致的 runtime、`lan_core.js` 与 `demo.EtcNodeBridge` 异步桥接；保留 arm64-v8a / armeabi-v7a / x86_64 nodejs-mobile 原生库；动态宿主免登录直接启动；同步核心 v36 全部修复。

### PC 免登录版 v1.0.6（Windows x64 · 局域网启动/卡顿/房主同步修复）

- 版本：`pc-v1.0.6`（`mgss-etc-pc-v1.0.6-win64.zip`，232,010,089 B，MD5 `1cb86df4de8688ff46eb2f2408c1d429`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.6>
- 更新：主进程自动挑选空闲控制端口并等待 Node 内核 ready 后通过 `?lanPort=` 传给界面；同步最新 `lan_core.js` 与 web 资源（异步桥接、`/api/poll`、网卡排序、活跃房间恢复）；保持固定 480×854 竖屏窗口，禁止最大化与全屏；延续免登录与全部修复。

### 验证与平台说明

- 已通过 PC Web 双端（Web+Web、Web+模拟原生桥）创建/加入/准备/开局/实时快照同步验收与 6 人协议容量测试（第 7 人拒绝）；Android APK 完成签名、16KB zipalign 与 bundle/dex/lan_core 哈希静态校验。
- 当前 Linux 构建环境无安卓真机/KVM，未做真机实测；若为 Android 15+ 16KB 内存页设备，预编译 `libnode.so` 仍为 4KB 对齐，若提示 Node 原生库加载失败请反馈 `getconf PAGE_SIZE`。
- iOS 无 Xcode/苹果签名证书，无法生成可安装 IPA；本版不提供伪造 IPA，请按说明使用 macOS + 免费 Apple ID 自签方案（Sideloadly/AltStore）。

## 历史版本记录

- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
