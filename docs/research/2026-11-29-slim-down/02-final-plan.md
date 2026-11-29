# 1.5.0 瘦身定稿（Opus v2，吸收 Neon R1）

日期：2026-11-29　依据：`00-draft-plan.md`（草案）、`01-neon-review-r1.md`（Neon R1 评审，证据与行号以它为准）。本文与两者冲突时以本文为准。

## 一、Opus 对 R1 第 8 节的拍板

| # | 问题 | 裁决 |
|---|---|---|
| 1 | 未支持设备列表 | **(A) 整删**：扫描器、列表、面板底部提示、反馈链接生成器全删，从 Must-Have #3 移除。通用兜底卡已覆盖有可控项的设备 |
| 2 | P9 深度 | **A1 彻底拆除**能力清单 + 引用判决引擎 + 设备类型裁剪（含「按类型批量隐藏」）。保留：连接启停 / 移除、单设备隐藏。安全告警照常读取全部设备。ADR-0023 标为已取代 |
| 3 | 定时指令 | **删**（含本地口令延时 / 取消短语、错过补执行通知）。明确豁免横切契约第 3 条：`intent_golden.json` 的 `delayCases` / `cancelCases`、`scheduled_command_golden.json` 随之删除。ADR-0019 标为已取代 |
| 4 | 米家摄像机 / Windows 画面窗口 | 米家摄像机保留 `.camera` 卡，只剩电源开关（开 / 关都二次确认、不参与全关，`confirmation_golden.json` 不变），点击无画面。Windows 只保留面板内模态实况框，删独立置顶画中画窗口；macOS 保留现有单个实况窗口（仅 HA 源），删摄像机切换、双摄、云台、自动弹出 |
| 5 | 插座电量 | **(A) 当前功率 + 累计电量**，整删电量账本与电费设置 |
| 6 | 加码删减 | 采纳 **A2**（设置页搜索，Wave 0 先做）、**A3**（10 分钟撤销胶囊与第二套助手撤销）、**A4**（面板新手任务清单与全关演练，保留首次连接向导与演示家庭）、**A5**（孤儿脚本 / HUD 等，随所属包删）、**A6**（自定义分组文件夹，保留编辑模式内拖拽排序与半行 / 整行两档）、**A7**（同裁决 5） |
| 7 | 反对项 | 全部采纳：保留空面板诊断；保留「允许 URL 直控」开关（默认关、附风险说明），任何带 `token=` 的链接 fail-closed 拒绝并提示令牌已停用；统一的 10 / 15 秒撤销横幅保留现有消费者（全关、3 个快捷动作、本地口令、可逆「更多设置」写入），不为删 Facet 撤销花工夫 |
| 8 | `ask` URL 命令 | 删（它是 AI 入口），同步改 `app_url_command_golden.json` |

## 二、执行纪律（每包必守）

1. **当包同步门禁与锚点**（R1 陷阱 4）：被删对象在 `scripts/check.sh`、`check_*.py`、`ci.yml` / `release.yml` / 其他工作流、`ci_relevant_paths.sh`、`build_app.sh`、`tauri.conf.json`、`Cargo.toml`、`Package.swift` / `scripts/linux-check/Package.swift`、`docs/feature-map.md`、`docs/capabilities.json`、`docs/platform-matrix*.md`、`Shared/capability-manifest.json`（P9 前）里的引用，在**同一个 PR** 里改掉。`nas-safety` 每个 PR 都会跑。P10 只收 README / GLOSSARY / ADR / 官网 / CHANGELOG。
2. **不可误删清单**（R1 陷阱 2、3 与证据）：URL 执行层（`RaycastControls.swift` 剥离伴生后改名 `URLControls.swift`）、Windows 单实例 + IPC + 协议注册（`companion.rs` 剥离后改名 `single_instance.rs`）、`SystemActivityMonitor.swift`、`system_events.rs` 的电源 / 息屏唤醒桥接、`ManualControlPolicy`（含 Windows `actionPolicy.ts`）、变更预览（`AssistantDiffPreview` / `assistantDiffPreview.ts` / `AssistantResponseArea`，可改名去掉 Assistant 前缀）、`CameraHLSLoopbackRelay.swift` + `HAHLSPlaylistPolicy.swift`、门铃通知链路、`EmptyPanelDiagnosis`、登录项、URL 协议注册、`ipc-endpoint.json`。
3. **安全零回归**：保留的跨端黄金语料（确认策略、口令非延时部分、URL、去重、告警分级、区域、会话过期等）语义一条不改；每个 PR 的 CI 必须证明。
4. **体量**：删除行不计入约 800 行上限；新增 / 修改行守约 800。超出就拆（P7 已预拆）。
5. **快照**：按 R1 第 7 节现行流程（删视图 → 删断言 + `git rm` PNG；像素变化 → 从 CI `snapshot-failures` artifact 取 `macos-26-intel` 渲染图、目视核对后单独提交）。**不得提交本机渲染的 PNG 作为基准**。
6. **升级清理不在各包里做**：各包只删功能；残留密钥 / 文件 / 进程 / Spotlight 的一次性清理统一放 Wave 7 的 `PC` 包，按 R1 第 6 节清单实现（被删前缀的凭据走内部清理函数，不经前端 IPC）。
7. **与已接受 ADR 冲突**：在 PR 描述写明，ADR 状态在 P10 统一改。
8. **PR 描述**：列「删掉的用户可见能力」一节，供 1.5.0 发版文案汇总。

## 三、工作包与波次（最多 2 路并行，逐个合入，`main` 红即停）

| 波次 | 包 | 范围要点（详见 R1 第 2、4 节证据） | 本地跨模型预审 |
|---|---|---|---|
| W0 | **PS** 设置页搜索 | 双端删设置页搜索引擎与入口 | 否 |
| W1 | **P3** 外设插件 | 电视桥 Go 插件 + 双端宿主 + 协议目录 / 夹具 / schema + 适配器协议 + macOS LG webOS + LG 证书信任 + DDC/CI 双端；清 `lgClientServes` 分支；删 `tv-bridge-test` job、`check.sh` LG 检查、`check_adapter_protocol.py`、`check_tv_catalog.py` | 否 |
| W1 | **P2** 伴生与系统集成 | `raycast/`、`scripts/mijia*`、`scripts/menubarhome`、`test_mijia_cli.py`、伴生快照与令牌、安装包 `cli/`、App Intents（含 `build_app.sh` 元数据提取、`macos-appintents` job、`appintents-cache`）、Spotlight、专注过滤；URL 层按裁决 7 | 是（URL 控制边界） |
| W2 | **P1** AI 与语音 | 按 R1 第 2 节第 1 条精确拆留；`HabitShare` 与 AI 习惯共享一并删；设置页 AI 标签整页删；删麦克风 / 语音权限声明与 entitlement；删 `ask` | 否 |
| W2 | **P7a** 摄像机外围 | 通用摄像机（RTSP / ONVIF / 海康 / 大华 / Tapo）、云台、本机事件库、门铃自动画中画、Windows 独立画中画窗口、macOS 摄像机切换 / 双摄；HA 实况与门铃通知不动 | 否 |
| W3 | **P7b** 米家摄像机与 go2rtc | 米家 P2P 桥、fMP4 链路、go2rtc 打包 / 补丁 / 构建、`camera-bin.yml`、Windows `camera.rs` / `camera_stream.rs` / `camera_events.rs` / `process_supervisor.rs` / `job_object.rs`、相关 CI 与发版步骤；**Windows 新增纯 Rust HA 摄像机回环代理**（复用现有端点地址策略与 DNS 钉扎，抓拍 + MJPEG 流，随机端口 + 128 位路径令牌，仅 127.0.0.1），米家摄像机按裁决 4 退化 | **是**（新网络代理） |
| W3 | **P6** 自动化与定时 | 事件自动化引擎、规则、模板、上下文栈、Mac 情境观察器、Windows Wi-Fi / 电池 / 显示器 / 摄像头占用 / 专注监测、定时指令全链路与延时短语；裁剪保留锁屏与唤醒；删定位 / 专注 / 日历权限与 entitlement（entitlements 若清空可去掉签名参数）；`Cargo.toml` 去掉无用 feature | 是（设备写入路径） |
| W4 | **P5** 诊断与统计 | 每周健康报告与调度、离线历史、反馈诊断生成器、未支持设备扫描 / 列表 / 反馈链接（裁决 1）、电量账本与电费设置（裁决 5）；新增设置里一个「复制诊断信息」（本机脱敏，复用现有脱敏逻辑）；不碰 `safetyAndHealth.ts` 前半段安全告警 | 否 |
| W4 | **P8** 主题收敛 | **前置条件：PR #595 已合入**。按 R1 第 2 节第 8 条：macOS 删液态玻璃视图（迁出 Classic 用到的共享件，`adaptiveGlass` 换原生 Material，删 `.glassEffect` 门禁，迁 `keyboard-search` 锚点）；Windows 删 Fluent 双悬浮岛，折叠 `styles.css` 覆写层，保留 Mica / Acrylic，跑 `verify:ui` | 否 |
| W5 | **P4** 面板花活 | 氛围、房间自动分组胶囊、圆弧尺寸手柄、自定义分组文件夹（A6）、自定义单设备 / 场景全局快捷键与 HUD、习惯短语直达、「猜你想控」→「最近常用 ≤4」（纯频次 + 最近，无衰减 / 序列 / 情境）、10 分钟撤销胶囊与第二套撤销（A3）、面板新手清单与全关演练（A4）、macOS 离线局域网探测 | 是（锁屏 / 撤销 / 全关路径） |
| W6 | **P9** 功能管理拆除 | 按裁决 2 整套拆除，删相关夹具、校验器、资源复制与 CI 步骤；新装默认行为改为：连接按配置启用，全部设备类型显示 | 是（写入门） |
| W7 | **PC** 升级清理 | 双端首次启动一次性、幂等、失败不阻塞、读不到钥匙串不置完成标记；内容按 R1 第 6 节 A / B / C 表（含 Spotlight `deleteAllSearchableItems`、校验归属后再终止孤儿 go2rtc / mbh-tv-bridge 进程）；**严禁误删**表中保留项 | **是**（凭据） |
| W8 | **P10** 文档收口 | README ×2、GLOSSARY、faq ×2、ADR 状态（0009 / 0013 / 0019 / 0023 / 0024 / 0026 已取代，0022 修订为现行 `snapshot-failures` 流程）、官网功能文案、CHANGELOG 1.5.0 段、删本计划之外已无对象的死脚本（如 `probe_lan_gateway.py`，先确认）、全量 `check.sh --script-tests` 与发版文档门禁 | 否 |

并行组合：同一波次两包可并行开发，但**逐个合入**，后合入者 `git merge origin/main` 后重跑检查（快照 PNG 冲突时重取 CI artifact，不手改二进制）。

## 四、明确不做（维持草案）

更新链路、历史数据迁移、Windows reconciler、全局状态大对象重构、Windows 内存调优、官网 / NAS / Homebrew 的删除，均不在 1.5.0 范围。

## 五、完成定义

全部包合入 `main` 且 `main` CI 全绿 → 用户冒烟测试 → 用户确认后打 `v1.5.0`（`VERSION` 已是 1.5.0）。

## 六、R2 阻断项修正（Opus 全部采纳，优先于上文）

依据 `03-neon-review-r2.md`。

- **B1**：云台（`CameraPTZ*`、`camera_ptz_models.json`、`check_model_tables.py`）从 P7a 移到 **P7b**，和 `scripts/go2rtc-ptz/` 放在同一个 PR 删除。`camera_events.rs`（本机事件库）只在 P7a 删，P7b 不再列。
- **B2**：执行纪律第 3 条豁免 `capability_selection_golden.json`。W1–W5 各包可以在当包里同步裁剪已删 feature、timer、automation 对应的用例，以及 `check_capability_manifest.py`、`HomeStore+Capabilities.swift`、`miAccountControl.ts` 里的编译引用。剩余框架由 W6 P9 整体拆除。
- **B3**（米家摄像机，修订裁决 4）：
  1. 双端 `CameraSpec` 增加显式的 `supportsLiveView`：只有 HA 源，且 `streamEntityId` 或 `snapshotPath` 非空时为 true，`miot:` 源一律为 false。无实况的卡片主点击改为切换电源，并隐藏实况按钮、实况文案和快速实况卡。
  2. 双源去重的 `hasLiveView`：米家源返回 false，不能挤掉 HA 的实况卡。删除 `offersMiSignInForVideo` 和米家 `start-hls-stream`。
  3. 双端 `ManualControlPolicy`：`.camera` 和 `.cover` 一样，不享受「关闭即免确认」，手动开和关都要二次确认。新增对应黄金用例。
  4. 合成口径：保留米家摄像机的夜视、侦测等抽屉项，只删 `lenses`（P7a）和米家 `streamEntityId`（P7b）。豁免 `miot_golden.json` 里这两类字段的断言。
- **B4**（P9，修订裁决 2）：P9 只拆能力清单、引用判决引擎、功能开关和设备类型裁剪。每端抽离并保留一层极简的「启动身份 + 连接停用」，约 150 行：
  1. 保留钥匙串不可读或移除记录损坏时的 fail-closed 护栏，以及唤醒或重试后的恢复（`isIdentityUncertain`、`identityMigrationDiagnostic`、`retryIdentityMigration`、`rereadIdentityOnWake`），并保留新装与升级的引导判定。
  2. 连接停用改用极简存储。启动时兼容读取旧的 `capability_selection_v1` 和 `menumijia.windows.capabilitySelection.v1` 里的停用连接和停用账号，其余字段忽略。只有没有被显式停用的已配置连接才启用。
  3. 保留停用连接的运行态清理，以及 fail-closed 的写入和传输闸门（`haCommandWriteRejection`、`miotCommandWriteRejection`、`haTransportGate.ts`）。
