# 猛鬼宿舍 17.2.1 ETC 修改版

仅发布编译后的安装包，不包含源代码。

- 原作者保留全部版权，修改人：ETC
- 本仓库用于应用内“检查更新”与最新版本下载；应用内更新读取 `latest.json`。

- 自建排行榜数据位于 `leaderboard/current.json`，每日北京时间 00:00 由 GitHub Actions 重置，详见 `leaderboard/README.md`。


## ETC 云端账号公开资料

排行榜提交时，Actions 会把账号公开资料写入 `accounts/`（不含密码/存档），详见 `accounts/README.md`。


## 最新版本

### 安卓核心 v43（局域网联机真实同步修订 · 真实语音开麦 · 三端同步更新）

- 版本：`v17.2.1-etc.43`（`mgss-17.2.1-etc-v43.apk`，230,886,253 B，MD5 `0d2c546f79d48328c6a7a726aa2da4e0`，versionCode 51）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/v17.2.1-etc.43>（CDN：<https://aka.doubaocdn.com/s/fAnVXKQO58>）
- 更新：① 联机身份去重：重名昵称由服务端自动追加 `·2/·3`（最多 10 字），标签/聊天/送礼/播报统一显示「昵称 · 房主 / 队员N」，改名与 `renamed` 事件同步；② 移动真实同步：玩家状态 15Hz 上报、网页端信号进入有序队列并每批 24 条串行发送，安卓桥改为持久 HTTP/1.1 keep-alive 与 `/api/cmd batch` 合批，双浏览器实测双方移动坐标精确一致；③ 淘汰播报：房主权威检测死亡并广播 `evt elim`，两端显示顶部 4 秒播报、屏幕提示、聊天系统消息、淘汰列表并隐藏死亡标签与实体，修复死亡后角色引用清空导致不上报的问题；④ 赠礼幂等：冻结待结算金额、唯一 `txid`、2.2s 重发/20s 取消、`giftResults`/`giftSeen` 去重、镜像钱包 `wrev` 防旧快照回滚，余额不足自动失败不扣款；⑤ 真实语音开麦：新增 `voice` 信号与聊天面板「局域网连麦 · 实时语音开麦」，网页用 WebAudio 采集/播放 16k PCM16，安卓新增原生 `EtcVoice`（AudioRecord/AudioTrack）与 `RECORD_AUDIO` 权限；⑥ 保留 v42 炮台伤害、加特林/物品修复、冰雪喵喵魔盒 182 项全池、全模式页与全部既有联机修复。

### 驱动器 v2.6.7（内嵌 v43 内核 · 三架构）

- 版本：`17.2.1-v2.6.7`（`mgss-levi-driver-v2.6.7.apk`，219,435,648 B，MD5 `a24f0edc20d153803c581f9508f6e954`，versionCode 63）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/driver-v2>（CDN：<https://aka.doubaocdn.com/s/MTYR4bRCmV>）
- 更新：内嵌与核心 v43 完全一致的 runtime（bundle MD5 `b298c2773fee1731d5b85b2b391572f7`、`classes2.dex` MD5 `2106d45c1f94…`）与最新 `lan_core.js`（MD5 `f4364d44674aaab07be3108ae37f0137`）；新增 `RECORD_AUDIO` 权限与 `EtcVoice`/持久连接/合批发送；保留 arm64-v8a / armeabi-v7a / x86_64 原生库与 NDK r28 `libc++_shared.so`。

### PC 免登录版 v1.0.13（Windows x64 · 同步 v43）

- 版本：`pc-v1.0.13`（`mgss-etc-pc-v1.0.13-win64.zip`，140,182,667 B，MD5 `744a8f1b0e2ce40243e578a9d6da6727`）
- 下载：<https://github.com/ETQWFD/mgss-etc-mod/releases/tag/pc-v1.0.13>（CDN：<https://aka.doubaocdn.com/s/6gEHBVZl2b>）
- 更新：同步 v43 全部联机修复与最新网页包；`app.asar` 内 package.json 1.0.13、lan_core.js（MD5 `f4364d44674aaab07be3108ae37f0137`）、bundle.js（MD5 `ca94cb8277b83be97b65d6478ee3d267`）、index.html 已核对；`main.js` 放行麦克风权限；PE 文件版本 1.0.13.0。

### 网页完整版 v43

- 在线游玩：<https://etqwfd.github.io/mgss-etc-web/>
- 同步 v43 游戏包与联机内核；Service Worker 缓存 `mgss-etc-web-v43-20270101`；外壳版本行「v43 联机真实同步修订 2027-01-01」；bundle MD5 `ca94cb8277b83be97b65d6478ee3d267`，保留竖屏保护与双层全屏竖屏锁定。
- 特性：手机全屏适配、电脑居中竖屏画框；单机完整；纯静态站无 Node 后端，联机请使用电脑版/安卓版，或在电脑运行仓库内 `helper/lan_core.js` 后网页连接本机助手；网页语音需要 HTTPS 或 localhost 安全上下文。

### 验证与平台说明

- v43 已验证（云主机 Chromium 双独立浏览器上下文 + 模拟麦克风实测）：重名 `玩家585` 自动变为 `玩家585·2`，标签为「玩家585·房主」「玩家585·2·队员1」；房主向左移动 x=1008、队员向上移动 y=1048 两端坐标精确同步；双向语音持续收发（发送/接收块数持续增长）；双向赠礼余额一致，同一 `txid` 连续 3 次只扣/加一次，余额不足不扣款；房主淘汰队员、队员自行淘汰、房主自行淘汰三种情况两端均收到淘汰播报并隐藏死亡标签；`applyCount`/`snapshotSeq`/`worldSendCount` 持续增长；APK/驱动器内 bundle 与 `mod.js` 哈希一致，`classes2.dex` 含 `EtcVoice`/`EtcNodeTransport`/`EtcNodeBridge`，签名、versionCode 与 `RECORD_AUDIO` 权限校验通过；PC `app.asar` 关键文件与最新构建一致，PE 版本 1.0.13.0。
- 未实测边界：本机 Linux 云主机无安卓真机与 Windows 实机，未做两台安卓手机跨设备 Wi-Fi 实机复测；安卓 `EtcVoice` 完成了编译、dex 打包、类与权限校验，但未在真机验证麦克风权限弹窗、录音与播放延迟；Windows exe 仅校验 asar 与 PE 资源，未在 Windows 实机启动；纯静态网页不能裸跑联机房；网页麦克风需 HTTPS/localhost。

## 历史版本记录

- v42（`v17.2.1-etc.42`）：修改器新增炮台伤害倍率；修复加特林在冰雪/剧情模式不显示、不能用与部分物品不可用；冰雪地图喵喵魔盒自选池扩为 182 项全物品池（加特林 1–13 级置顶）；新增全模式直启页并解锁全部地图卡片；同步 PC v1.0.12、驱动器 v2.6.6 与网页版 v42。
- v41（`v17.2.1-etc.41`）：真实联机连接/房号手动输入/全员同步开局/权威时间与门钱包同步；同步 PC v1.0.11、驱动器 v2.6.5 与网页版 v41。
- v40（`v17.2.1-etc.40`）：优化局域网事件队列与轮询、缓解手机进房闪退；联机双身体/赠礼/退出审批修复；新增技能获取开关与三选一刷新 3 次；门严格 15 级粉色门上限；河神/肌肉蜜獾/喵喵魔盒修复；同步 PC v1.0.10、驱动器 v2.6.4 与网页版。
- v37（`v17.2.1-etc.37`）：修复联机内核 `libc++_shared.so` 缺少 `__emutls_get_address` 导致 `libnode.so` 加载失败；修复神秘房间 `sft()` 的 `Cannot set property 'visible' of undefined`；同步 PC v1.0.7、驱动器 v2.6.1 与网页版。
- v18（`v17.2.1-etc.18`）：全服排行榜修复，注册后自动调起真实提交页、默认展示全服榜并合并已注册账号、原生浏览器打开链接、提交后自动刷新；包含 v17 全部修复。
- v17（`v17.2.1-etc.17`）：修复对局崩溃/猎梦者逻辑/拆除返钱/黑市重复使用/无限建造，重构悬浮窗与魔盒自选 UI，新增盲盒自选开关、黑市与商店勾选批量设定、真实联机功能隔离与自动更新检测。
