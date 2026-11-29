VERDICT: BLOCKERS

# 1.5.0 瘦身定稿 R2 复核（仅阻断项）

基线：`02-final-plan.md`（Opus v2）对照仓库现行代码核验。

## 重点 1 复核结论：W3 `P7b` 与 `P6` 并行本身无阻断

- `P3` 已排在 W1，满足 R1 硬依赖（`ddc_ci.rs:122`、`tv_bridge.rs:1`、`TVBridgeClient.swift:25`）。
- `windows/src-tauri/src/system_events.rs` 与摄像机 / 进程守护零耦合；`Cargo.toml` 仅 `P6` 删 `Win32_Devices_Display`/`WiFi`/`UI_Accessibility`/`WindowsProgramming`/`Threading`，`P7b` 不删任何 crate/feature（`tokio_util`/`futures_util`/`Win32_System_Diagnostics_Debug` 仍被 `ha_discovery.rs:13,25`、`home_assistant.rs:3,14`、`camera_hls.rs:2,11`、`desktop_shell.rs:579` 复用）。
- `windows/src-tauri/src/main.rs:8-15,23-26,409-442,530-532,579-581` 与 `scripts/build_app.sh` 仅为邻行编辑，按「逐个合入 + `git merge origin/main`」可正常解决。

---

## 阻断项清单

### B1. W2 `P7a` 提前删云台会直接打断 `nas-safety` / `go2rtc-test` CI（波次拆分错位）
- **问题**：定稿把「云台」放在 W2 `P7a` 删除，而 `scripts/go2rtc-ptz/`、`go2rtc-test` 与发版 go2rtc 校验留到 W3 `P7b`。W2 删云台表/模型代码后，当包 CI 立即失败。另外 `camera_events.rs` 在 W2（本机事件库）与 W3 重复列出。
- **证据**：
  - `scripts/check.sh:335,469-470`（`nas-safety` 每 PR 执行）与 `scripts/go2rtc-ptz/verify.sh:23` 调用 `scripts/go2rtc-ptz/check_model_tables.py:32,53`，硬读 `Tests/Fixtures/camera_ptz_models.json` 与 `Sources/MijiaCore/CameraPTZ.swift`。
  - `Sources/MijiaCore/Models.swift:487` `.liveMP4(..., ptz: CameraPTZBinding?)` 仍在 W2 存活。
- **最小修正**：将云台（`CameraPTZ*`、`camera_ptz_models.json`、`check_model_tables.py`）从 W2 `P7a` 整体移入 W3 `P7b` 与 `scripts/go2rtc-ptz/` 同 PR 删除；从 W3 `P7b` 移除重复的 `camera_events.rs`。

### B2. W1–W5 先改 `capability-manifest.json` 与 W6 `P9` 才删夹具/引擎存在 CI 与编译断点
- **问题**：纪律 #1 要求 W1 `P2` / W2 `P1` / W3 `P6` / W4 `P5` / W5 `P4` 同 PR 修改 `Shared/capability-manifest.json`，但纪律 #3 禁止改保留黄金语料，且 `capability_selection_golden.json`、`HomeStore+Capabilities.swift`、`miAccountControl.ts` 直到 W6 `P9` 才删。W1/W2 改清单即炸黄金语料单测；W3 `P6` 删 `AutomationRuleStore`/`ScheduledCommand` 直接导致双端能力层编不过。
- **证据**：
  - `Tests/MijiaCoreTests/GoldenCorpusTests.swift:2249-2250`、`windows/tests/capabilityReferenceVerdict.test.ts:74`、`windows/tests/firstRunOnboarding.test.ts:72` 强校验 `capability_selection_golden.json`（含全部 8 个 feature 及 timer/automation 用例）与清单全等；`scripts/check_capability_manifest.py:14-20,136-137,198` 硬编码 8 个 feature 与索引自检。
  - `Sources/MijiaCore/HomeStore+Capabilities.swift:609,620,1306,1315,2016-2354`（44 处）与 `windows/src/core/miAccountControl.ts:2,23,557,627`（32 处）直接编译依赖 P6 删除的规则与定时类型。
- **最小修正**：在纪律 #3 中明确豁免 `capability_selection_golden.json`：允许 W1–W5 各包同步裁剪其中已删 feature / timer / automation 用例，以及 `check_capability_manifest.py`、`HomeStore+Capabilities.swift`、`miAccountControl.ts` 中对应的编译引用；W6 `P9` 再整拆剩余框架。

### B3. 裁决 4（米家 `.camera` 卡去画面只留开关）在去重、点卡交互、关机确认与合成语料四处断裂
- **问题**：仅删 go2rtc / P2P 后，现有合成与卡片代码无法成立，且会破坏双源 HA 实况与安防确认边界：
  1. **双源 HA 实况被米家无画面卡挤掉**：去重仍硬编码米家摄像机「有实时画面」，且米家侧有 `nightShot`/`motionDetection`/`streamEntityId`，评分可反超带 `camera.*` 实况的 HA 卡。
  2. **点卡无法关机，全部入口仍硬编码打开实况窗**：双端卡片主点击、小窗图标、抽屉按钮、状态文案对所有在线 `.camera` 均走「打开实时画面」；米家摄像机开启时点卡不能关电源，只会弹报错窗。
  3. **违背「开 / 关都二次确认」安全要求**：`confirmation_golden.json:177-205` 校验的是 `ModelActionPolicy`（口令路径），而手动点卡走 `ManualControlPolicy`，现行代码把非 `.cover` 的 `.power(false)` 归为 `deescalatesHazard` 直接免确认；改为点卡切电源后，误点一次即无确认关闭安防摄像机。
  4. **合成与 `miot_golden.json` 冲突**：`MiotSynthesizer` / `synthesis.ts` 仍合成 `nightShot`、`motionDetectionEntityId`、`streamEntityId`、`lenses`，且 `miot_golden.json` 强断言这些字段；若按「只剩电源开关」删除合成字段，将破坏 `miot_golden.json`（其中 `lenses` 在 W2 `P7a` 删双摄时也必受影响）。
- **证据**：
  - 去重：`Sources/MijiaCore/DeviceDeduplicator.swift:555-561,758-773`、`windows/src/core/dualSourceProvider.ts:578-581,597-602,675`、`Sources/MijiaCore/Models.swift:474-479`（`offersMiSignInForVideo`）、`Sources/MijiaCore/MiCloud/MiCloudProvider.swift:2816-2840`（`start-hls-stream`）。
  - 点卡交互：macOS `PanelSplitTileShared.swift:22-25,46-63`、`ClassicDeviceCardView.swift:243,300,316-331`、`ClassicDeviceCardView+Camera.swift:17-27`、`PanelControlGesture.swift:253-255`、`SmartDevice+Presentation.swift:246`；Windows `panelSplitTiles.ts:98-103`、`deviceViews.ts:547-549,1286,1299-1300,1455-1470`、`panelView.ts:427-505`、`bindEvents.ts:1181-1206`。
  - 关机免确认：`Sources/MijiaCore/ManualControlPolicy.swift:106,507-510`、`windows/src/core/assistant/actionPolicy.ts:339-343,446`、`Tests/MijiaCoreTests/GoldenCorpusTests.swift:2139`。
  - 合成语料：`Sources/MijiaCore/MiCloud/MiotSynthesizer.swift:1036-1062`、`windows/src/core/miCloud/synthesis.ts:1800-1827`、`Tests/Fixtures/miot_golden.json:3907-3930,4295-4302,4684-4705`。
- **最小修正**：
  1. 双端为 `CameraSpec` 引入显式 `supportsLiveView`（仅 HA 源且非空 `streamEntityId`/`snapshotPath` 为 `true`，排除 `miot:`）；无实况卡主点击改走 `.togglePower`，隐藏实况按钮/文案/快速实况卡；`DeviceDeduplicator` & `dualSourceProvider` 的 `hasLiveView` 对 `.xiaomiCloud` 改返回 `false`；删 `offersMiSignInForVideo` 与米家 `start-hls-stream`。
  2. 双端 `ManualControlPolicy.requiresConfirmation` 将 `.camera` 与 `.cover` 并列排除出 `deescalatesHazard` 免确认，确保手动开/关机均二次确认。
  3. 明确合成口径并在纪律 #3 豁免 `miot_golden.json` 对应摄像机字段：建议保留米家夜视/侦测抽屉（仅删 `lenses` 与米家 `streamEntityId`）；若坚持「只剩电源开关」，则同步删 `miot_golden.json:3911-3915,4297-4298,4692-4705` 用例。

### B4. 裁决 2（P9 整套拆除）会打断 `HomeStore.swift` 启动护栏、升级引导与「连接启停」持久化
- **问题**：定稿要求 P9 整套拆除能力管理并改为「连接按配置启用」，但三条保留的核心行为目前直接寄生在 `CapabilitySelectionStore` / `CapabilityReferenceEngine` 上：
  1. **钥匙串不可读 / 损坏移除记录的 fail-closed 护栏丢失**：启动时若钥匙串被拒或 `connection_removal_v1` 损坏，目前靠 `resolveLaunchCapabilities` 产出 `identityMigrationDiagnostic`（`isIdentityUncertain`），防止误删 `mi_selected_home_id`、防止老用户误进新装引导、阻断网络轮询/发现/破坏性移除并在唤醒或重试后恢复。
  2. **新装 vs 升级引导判定断裂**：`HomeStore.swift` 靠 `capResolution.mode` 区分新装（写 `has_completed_onboarding = false` 且禁止自动 HA LAN 发现）与老用户无标记升级（静默置 `true`，避免误弹引导及误注册开机自启）。
  3. **保留的「连接启停」失去持久化、升级兼容与写/传输闸门**：1.4.x 用户手动停用的 HA 连接或米家账号保存在 `capability_selection_v1`（macOS）与 `menumijia.windows.capabilitySelection.v1`（Windows，且被 `haTransportGate.ts` 传输层直读）。直接改为「按配置启用」会导致升级用户原本停用的连接静默复活外联，且停用后的写入拦截失效。
- **证据**：
  - `Sources/MijiaCore/HomeStore.swift:711-714,1470,1566-1666`、`HomeStore+Onboarding.swift:52-71,97-284`、`HomeStore+Backend.swift:1127,1213,1927,2299`、`HomeStore+Resume.swift:9`、`HomeStore+ConnectionRemoval.swift:36,194,237,273,333`、`OnboardingChecklist.swift:76`。
  - `Sources/MijiaCore/CapabilitySelectionStore.swift:183,194-195,216-227,283-293`、`HomeStore+Capabilities.swift:1111-1240`。
  - `windows/src/core/haTransportGate.ts:38,101-122`、`windows/src/core/miAccountControl.ts:26,150-240`、`windows/src/ui/app.ts:795-798,849-864`。
- **最小修正**：P9 仅拆能力清单、引用判决引擎、功能开关与设备类型裁剪；**明确保留/抽离极简启动身份与连接停用层**（每端 ~150 行）：（1）保留 `isIdentityUncertain` / `identityMigrationDiagnostic` / `retryIdentityMigration` / `rereadIdentityOnWake` 与新装/升级 `hasCompletedOnboarding` 判定；（2）保留极简连接停用存储，启动时兼容读取旧 `capability_selection_v1` / `menumijia.windows.capabilitySelection.v1` 的停用连接与账号列表（忽略其余字段），仅未显式停用的已配置连接按配置启用；（3）保留停用连接的运行态清理与 fail-closed 写/传输闸门（`haCommandWriteRejection`、`miotCommandWriteRejection`、`haTransportGate.ts`）。
