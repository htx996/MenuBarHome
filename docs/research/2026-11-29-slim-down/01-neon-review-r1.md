# 1.5.0 瘦身方案评审报告（Neon R1）

日期：2026-11-29　评审基线：`origin/main` `892f7dce`　对象：`docs/research/2026-11-29-slim-down/00-draft-plan.md`

---

## 1. 结论摘要

1. **方向完全正确，体量收益巨大**：当前仓库生产代码约 **27.8 万行**（`Sources/` 133,028 + `windows/src/` & `src-tauri/src/` 134,117 + `adapters/` 2,899 + `raycast/` 1,759 + `scripts/mijia*` 等）。按修订后的 10 个包执行，预计可净删 **~8.5 万–10.5 万行生产代码（约占 31%–38%）** 及 **~5.5 万–6.5 万行测试与夹具**，同时永久移除 `go2rtc` / `ffmpeg` / `mbh-tv-bridge` / `Metadata.appintents` 四条最重、最脆的构建与发版链路。
2. **发现 6 处会直接打断核心功能或 CI 的真实陷阱（必须按本评审修订）**：
   - **陷阱 1（P7 Windows HA 摄像机实时流依赖 go2rtc）**：macOS HA 实时流走 `CameraHLSLoopbackRelay` + `AVPlayer`，不依赖 `go2rtc` / `FragmentedMP4Demuxer`；但 **Windows 目前连 HA 原生 `/api/camera_proxy_stream/` 都被 `cameraLive.ts:1301-1322` 强行路由到 `bridge_hls_camera_stream` → `go2rtc.exe` + `go2rtc_jpeg_frame`**（受 `tauri.conf.json:33` CSP 与 DNS 钉扎策略约束）。直接删 `go2rtc` 会让 Windows HA 实时画面彻底挂掉，P7 必须在 Rust 侧补一个 ~120 行纯 Rust 的 HA MJPEG 回环代理（复用 `camera_hls.rs` 现有 DNS 校验）。
   - **陷阱 2（P2 不能整删 `RaycastControls.swift` 与 `companion.rs`）**：`Sources/MijiaCore/RaycastControls.swift`（864 行）是 `URLCommandHandler.swift` 参数化 URL 命令的实际执行层；`windows/src-tauri/src/companion.rs`（1,461 行）约 80% 是 **Windows 单实例互斥锁 + 本地 IPC 转发 + 注册表 `menumijia://`/`menubarhome://` 协议注册**（也是交互式通知 `menumijia://notification/...` 的底座）。只能剥离伴生快照/MCP 部分并更名保留核心层。
   - **陷阱 3（P6 不能整删 `SystemActivityMonitor.swift` 与 `system_events.rs`）**：前者负责 macOS 锁屏拦截与休眠唤醒重连；后者 `PowerRegisterSuspendResumeNotification` 负责向 `network_monitor.rs:365` 通知唤醒重连（必须裁剪保留 ~180 行，删掉电池/显示器/摄像头/专注监测）。
   - **陷阱 4（门禁与文档锚点不能拖到 P10）**：`.github/workflows/ci.yml:107-132` 的 `nas-safety` 在**每个 PR** 都运行 `check.sh --lint-only`、`check_doc_links.py`、`check_capability_matrix.py`、`check_capability_manifest.py`、`check_adapter_protocol.py`、`check_tv_catalog.py`，且 `check.sh:167` 硬编码检查 `LGWebOSClient.swift`、`check_capability_matrix.py:85` 锚定 `ControlCenterPanel.swift`。每个工作包必须在当包 PR 内同步维护相关门禁、CI job、打包脚本与 `docs/feature-map.md` / `docs/capabilities.json` / `docs/platform-matrix*.md`，P10 仅负责 README / GLOSSARY / ADR / 官网 / CHANGELOG 收口。
   - **陷阱 5（P5 与 Must-Have #3 存在直接矛盾）**：Must-Have #3 要求保留「未支持设备列表」，但 P5 要求删除「未支持设备扫描」。代码中两者是同一套实现（`UnsupportedDeviceCollector` + `UnsupportedDeviceScanner`），需拍板取舍。
   - **陷阱 6（快照重录流程已变更，ADR-0022 已过期）**：`.github/workflows/record-snapshots.yml` 和 `snapshot-guard.yml`（含 `no-snapshot-change` 标签）已于 `#354`（`1eb7aa2c`）删除。现行唯一官方路径是通过 `ci.yml` 的 `macos-test` 上传 `snapshot-failures` artifact 下载回写，且新基线缺失时 `SnapshotAssertion.swift:224-227` 不会写入 `SNAPSHOT_ARTIFACTS`。
3. **关键跨包依赖顺序**：`P3` 必须在 `P6` 和 `P7` 之前（`ddc_ci.rs:122` 依赖 `system_events.rs`；`tv_bridge.rs:1` 依赖 `job_object.rs`；`TVBridgeClient.swift:25` 依赖 `SupervisedProcess.swift`）；`P1/P2/P4/P6/P7` 全部落地后，`P9` 才能彻底清空 `CapabilityManifest` / `CapabilityReferenceVerdict`；`P8` 仍须等 PR #595 合入。
4. **最大增量瘦身机会**：草案对 P9 偏保守；P1–P8 完成后，整个 `CapabilityManifest` + `CapabilityReferenceVerdict` + 设备类型裁剪体系（生产 **~8,660 行** + 测试 **~11,300 行**）已失去全部暂停/恢复消费者，建议**整套拆除**，仅留连接开关/移除与单设备隐藏；此外强烈建议同步删掉 **设置页搜索引擎**（`SettingsSearch.swift` 754 行 + `settingsSearch.ts` 961 行）与 **10 分钟常驻撤销胶囊 / `lastAssistantUndo` 第二套撤销链路**（~500 行生产 + 重复测试）。

---

## 2. 逐包波及面与行数表

> 行数说明：均由本 checkout `wc -l` 实测统计。**删除行**区分「生产/脚本/打包」与「测试/夹具」；**新增/修改行**指改造存留文件及升级清理代码的工作量，用于对照草案约 800 行新增/修改上限。

| 包 | 预计删生产/脚本行 | 预计删测试/夹具行 | 预计新增/改行 | 共享热点文件 | 黄金语料变更 | CI / 打包 / 门禁影响（须当包同步） |
|---|---:|---:|---:|---|---|---|
| **P1 AI 与语音** | ~7,800 | ~9,200 | ~350 | `HomeStore.swift`, `HomeStore+Assistant.swift`, `AssistantCommandBar.swift`, `SettingsWindowView.swift`, `app.ts`, `settingsViews.ts`, `settingsEvents.ts`, `bindEvents.ts`, `naturalCommand.ts`, `speechGuard.ts`, `reconciler.ts`, `KeychainAndPrefs.swift`, `secureStore.ts`, `credentials.rs` | 删 `ai_request_golden.json` (316), `prompt_injection_golden.json` (1326), `provider_golden.json` (80)；改 `app_url_command_golden.json`（若删 `ask`）；改 `habit_golden.json`（删 `shareCases`） | `build_app.sh` 删麦克风/语音 `Info.plist` 文案、`MenuBarMijia.entitlements` 删 `audio-input`；`check.sh:153` 清 `AssistantTests` 白名单；同步 `check_capability_matrix.py` / `capabilities.json` / `capability-manifest.json` |
| **P2 伴生端与系统集成** | ~6,800 | ~5,100 | ~300 | `HomeStore.swift`, `HomeStore+Spotlight.swift`, `MenuBarMijiaApp.swift`, `URLCommandHandler.swift`, `AppURLCommand.swift`, `RaycastControls.swift`（保留改名）, `SettingsWindowView.swift`, `app.ts`, `speechGuard.ts`, `appUrlCommand.ts`, `companion.rs`（保留单实例/URL 改名）, `main.rs` | 改 `app_url_command_golden.json`（移除 `bridgeTokenCases` 与 `token`/`requestId` 期望） | **删** `ci.yml` 的 `raycast` & `macos-appintents` job；**删** `build_app.sh:333-480` App Intents 提取与 `cli/` 打包；**删** `tauri.conf.json:42-43` `cli/` 资源；**删** `release.yml:121-129` `appintents-cache`；**删** `check.sh` 的 `raycast_npm` & `test_mijia_cli.py`；同步 `ci_relevant_paths.sh`、`check_capability_*` |
| **P3 外设插件（电视桥 + LG + DDC）** | ~10,800 | ~3,400 | ~300 | `HomeStore.swift`, `HomeStore+Backend.swift`, `HomeStore+Controls.swift`, `HomeStore+ControlWrite.swift`, `HomeStore+Security.swift`, `HomeStore+Undo.swift`, `HomeStore+Capabilities.swift`, `HomeStore+Onboarding.swift`, `HomeStore+Resume.swift`, `TVDetailDrawer.swift`, `SettingsWindowView.swift`, `MenuBarMijiaApp.swift`, `app.ts`, `commandDispatch.ts`, `tvMediaDrawer.ts`, `main.rs`, `Cargo.toml` | 删 `Tests/Fixtures/adapter-protocol/` (17 文件, 653 行), `Tests/Fixtures/tv-plugin/` (2 文件, 341 行)；删 `Shared/tvProtocolCatalog.json` (579), `Shared/adapterManifest.schema.json` (390) | **删** `ci.yml` `tv-bridge-test` job；**删** `check.sh:167-170`（`LGWebOSClient` 检查）及 `check_adapter_protocol.py` / `check_tv_catalog.py`；`ci_relevant_paths.sh` 删 `tv_bridge`；`Cargo.toml`（P6 后可删 `Win32_Devices_Display`） |
| **P4 面板花活** | ~4,600 | ~4,200 | ~450 | `HomeStore.swift`, `HomeStore+Undo.swift`, `HomeStore+Controls.swift`, `MiCloudProvider.swift`, `LocalMiIOClient.swift`, `DeviceTransportDiagnostics.swift`, `HotkeyAndNotificationManager.swift`, `MacOSPrivacyAndHUD.swift`, `ClassicControlCenterPanel*.swift`, `ClassicLayoutEditing.swift`, `SettingsWindowView.swift`, `app.ts`, `bindEvents.ts`, `panelView.ts`, `styles.css`, `main.rs` | 删 `mood_snapshot.schema.json` (50), `mood_snapshot_golden.json` (36)；大幅精简/替换 `habit_golden.json` (1611) | 同步 `check_capability_matrix.py`（`proactive-suggestions`、`layout-resize` 等行）；重录受影响的 macOS 面板/设置快照 |
| **P5 诊断与统计合并** | ~5,500–7,000 | ~3,500 | ~300 | `HomeStore.swift`, `SettingsWindowView.swift`, `HotkeyAndNotificationManager.swift`, `ClassicControlCenterPanel*.swift`, `connectionsAndDiagView.ts`, `safetyAndHealth.ts`, `diagnosticsAndScanner.ts`, `activityStackView.ts`, `app.ts`, `settingsViews.ts`, `settingsEvents.ts` | 视反对项决定：若留 `EmptyPanelDiagnosis` 则留 `empty_panel_diagnosis_golden.json` (230)；确认不误伤 `safetyAndHealth.ts` 的安全告警逻辑 | 同步 `check_capability_matrix.py`（`plug-energy`）；重录 `settings-about-light.png` / `settings-privacy-light.png` |
| **P6 自动化与定时指令** | ~13,200 | ~11,500 | ~350 | `HomeStore.swift`, `HomeStore+Assistant.swift`, `HomeStore+Capabilities.swift`, `HotkeyAndNotificationManager.swift`, `MenuBarMijiaApp.swift`, `SettingsWindowView.swift`, `PanelSearch.swift`, `app.ts`, `activityStackView.ts`, `appLifecycle.ts`, `speechGuard.ts`, `miAccountControl.ts`, `panelSearch.ts`, `assistant/intent.ts`, `system_events.rs`（裁剪保留休眠/唤醒）, `main.rs`, `Cargo.toml` | 删 `automation_run_golden.json` (13), `context_stack_golden.json` (24), `scheduled_command_golden.json` (63)；改 `intent_golden.json`（删 `delayCases`/`cancelCases`）与 `intent_coverage_corpus.json`（删 `timer` 类） | `build_app.sh` 删定位/专注/日历 `Info.plist` 文案；`MenuBarMijia.entitlements` 清空（可去 `--entitlements`）；`Cargo.toml` 删 `Win32_NetworkManagement_WiFi`、`Win32_Devices_Display`、`Win32_UI_Accessibility`；同步 `check_capability_*` |
| **P7 摄像机收敛** | ~19,500 | ~8,600 | ~550 | `HomeStore+Controls.swift`, `HomeStore+Doorbell.swift`, `HomeProvider.swift`, `DualSourceHomeProvider.swift`, `MiCloudProvider.swift`, `Models.swift`, `MenuBarMijiaApp.swift`, `CameraLivePanelController.swift`, `SettingsWindowView.swift`, `cameraLive.ts`, `cameraLiveModalView.ts`, `app.ts`, `camera.rs`, `camera_hls.rs`, `main.rs`, `tauri.conf.json` | 删 `camera_event_golden.json` (96), `camera_ptz_models.json` (24), `generic_camera_sources_golden.json` (58)；删 `Shared/genericCameraSources.schema.json`, `Shared/go2rtcConfig.json` | **删** `.github/workflows/camera-bin.yml`、`scripts/go2rtc-ptz/`、`windows/scripts/{prepare-camera-bin.sh,build-ffmpeg-min.sh,patch_pe_subsystem.py}`、`windows/src-tauri/camera-bin/`；**改** `ci.yml`（删 `go2rtc-test`、`windows-camera-bin` 及 `download-artifact`）、`release.yml`（删 `camera-bin`、`go2rtc-ptz-cache`、go2rtc 校验）、`scripts/release.sh:129-168`、`build_app.sh:126-191,490-505`、`tauri.conf.json:41`、`check.sh`（删 `run_go2rtc_gate`、`check_model_tables.py`）；改/重录 `camera-switcher-dual-lens-dark.png` |
| **P8 主题收敛（等 #595）** | ~10,500 | ~1,600 | ~450 | `MenuBarPanelController*.swift`, `ThemeAndMotion.swift`, `TransientStackView.swift`, `ApplianceDetailDrawer.swift`, `CoverDetailDrawer.swift`, `SettingsWindowView.swift`, `panelTheme.ts`, `panelView.ts`, `app.ts`, `styles.css`, `winTheme.ts`, `window.rs`, `win_theme.rs` | 无 JSON 语料变更；**删 6 张 `liquid-*.png` 快照** | `check.sh:223-228` 删 `.glassEffect` 门禁；`check_capability_matrix.py:85` 将 `keyboard-search` 锚点从 `ControlCenterPanel.swift` 迁至 `ClassicControlCenterPanel.swift`；更新 `scripts/check_windows_geometry.py`（移除双主题断言） |
| **P9 功能管理收敛** | ~8,600 | ~11,300 | ~350 | `HomeStore.swift`, `HomeStore+Capabilities.swift`, `HomeStore+Controls.swift`, `HomeStore+ControlWrite.swift`, `HomeStore+Backend.swift`, `HomeStore+Undo.swift`, `HomeStore+ConnectionRemoval.swift`, `SettingsWindowView.swift`, `OnboardingGuideView.swift`, `miAccountControl.ts`, `app.ts`, `commandDispatch.ts`, `settingsViews.ts`, `Package.swift`, `scripts/linux-check/Package.swift` | 删 `Tests/Fixtures/capability_selection_golden.json` (1501)；删 `Shared/capability-manifest.json` & `Sources/MijiaCore/Resources/capability-manifest.json` | **删** `scripts/check_capability_manifest.py`、`check.sh` 对应调用、`ci.yml:124`、`Package.swift:27` & `scripts/linux-check/Package.swift:12` 资源复制 |
| **P10 文档与收口** | ~2,500（文档/死脚本） | — | ~600（文档重写） | `README*.md`, `docs/platform-matrix*.md`, `GLOSSARY.md`, `docs/feature-map.md`, `docs/adr/*`, `docs/faq*.md`, `website/`, `CHANGELOG.md` | 核对剩余全部黄金语料与 `docs/capabilities.json` | 最终全量 `check.sh --script-tests` + 官网构建 + 核验发版文档门禁 `docs/agents/release-checklist.md` |

### 各包关键深度核实证据

1. **P1（AI 与语音）—— 变更预览完全独立于 AI，但须拆留共享文件**
   - **变更预览（`>=2` 台或高风险）不挂在 AI 上**：
     - macOS `Sources/MijiaCore/AssistantDiffPreview.swift:31-90` 仅调用 `ManualControlPolicy.requiresConfirmation`、`HomeStore.assistantEffect`、`IntentCatalog.stateSummary`（定义于 `Sources/MijiaCore/CommandIntent.swift:601`，保留该静态方法即可，不依赖 `ModelIntentResolver.swift`）。UI 卡片 `diffPreviewCard` 位于 `Sources/MenuBarMijiaApp/AssistantCommandBar.swift:693` 的 `AssistantResponseArea` 内，因此 P1 只能删 `AssistantCommandBar.swift` 中的 `SpeechRuntimeBridge` / `SpeechInputController`（lines 6–579）、`cloudConsentRow`（line 755）和 `AssistantSettingsSection`（lines 1020–1815），保留 `AssistantResponseArea`。
     - Windows `windows/src/core/assistantDiffPreview.ts:1-144` 仅导入 `ManualControlPolicy`（定义在 `windows/src/core/assistant/actionPolicy.ts`，通过 `assistant.ts` 转发——**P1 切勿误删 `actionPolicy.ts` 中的 `ManualControlPolicy`**）和 `i18n.ts`。
   - **顺带可删的 AI 附庸**：`Sources/MijiaCore/HabitShare.swift`（277 行）以及 `windows/src/core/assistant/habits.ts:833-1044`、`settingsEvents.ts:2003` (`refreshHabitSharePreview`)、`reconciler.ts:1545` 仅用于向 AI Prompt 共享习惯摘要，应在 P1 一并移除；macOS `SettingsTab.assistant`（`SettingsWindowView.swift:467`）与 Windows `"assistant"` tab（`settingsViews.ts:68`）整页删除（删 `settingsSnapshots.settings-assistant-light.png`）。
   - **权限清理**：`scripts/build_app.sh:283-284,295-296,311,317,323,329` 删 `NSMicrophoneUsageDescription` & `NSSpeechRecognitionUsageDescription`；`scripts/MenuBarMijia.entitlements:6-7` 删 `com.apple.security.device.audio-input`。

2. **P2（伴生端与系统集成）—— URL 执行层与 Windows 单实例底座不可误删**
   - **不可误删 1**：`Sources/MijiaCore/RaycastControls.swift`（864 行）承载 `URLCommandHandler.swift:580,638-657` 调用的 `executeBuiltInURLScene`、`executeRaycastPower`/`Brightness`/`ColorTemp`/`Temperature`/`Fan`/`CoverPosition`/`Volume`/`Mute`/`MediaPlayPause`、`focusRaycastDevice`。剥离 `companionGeneration` / `recordRaycastCommandFeedback` 后更名为 `URLControls.swift`。
   - **不可误删 2**：`windows/src-tauri/src/companion.rs`（1,461 行）中仅 ~230 行是 Raycast 快照与 `mijia-mcp` 路径解析（lines 113–275）；其余 lines 277–1000 是 **Windows 单实例互斥锁（`Local\MenuBarHome.SingleInstance.Mutex`）、本地防伪 IPC 服务器（`ipc-endpoint.json` 的 `/open-url` 与 `/activate`）和注册表协议注册（`HKCU\Software\Classes\menumijia` / `menubarhome`）**，且 Windows 交互通知按钮（`desktop_shell.rs:361,419`）也依赖 `menumijia://notification/...` 经此转发。须保留并更名 `single_instance.rs`。
   - **草案漏删文件**：`scripts/menubarhome`（28 行，是 `scripts/mijia` 的别名包装器）。
   - **App Intents 对 CI 与 `Info.plist` 的影响**：删 `Sources/MenuBarMijiaApp/AppIntents.swift`（778 行）会直接破坏 `build_app.sh:333-480`（`generate_app_intents_metadata` 强制要求产出 `Metadata.appintents/extract.actionsdata`）与 `ci.yml:444-486`（`macos-appintents` job）以及 `release.yml:121-129`（`appintents-cache`），必须在 P2 同步拆除；`Info.plist`（`build_app.sh:221-306`）无 App Intents 专属 key，仅更新注释并保留 `CFBundleURLTypes`。
   - **去掉 `bridgeToken` 后的 URL Scheme 行为**：
     - 现行 `URLCommandHandler.swift:105-128` 对带 `token=` 的旧链接硬拒绝。去掉伴生后应**继续 fail-closed 硬拒绝任何含 `token=` 查询参数的链接**（明确提示伴生令牌已停用，请去掉 `token=`），避免旧脚本静默降级或绕过预期；
     - 建议**保留「允许 URL 直控（`allow_url_direct_control`）」开关且默认关闭**——高风险设备（车库门、开窗器、插座、加热器、门锁、阀门等）在 `togglePrimary` / `ManualControlPolicy` 仍会强制二次确认，保留该开关才能让 Stream Deck / Alfred / AutoHotkey 用户正常使用保留下来的唯一外部入口。

3. **P3（外设插件）—— 清理 `lgClientServes` 将显著瘦身核心写入路径**
   - 删 `LGWebOSClient.swift`（1,088 行）与 `LGCertificateTrust.swift`（173 行）会连带清除散落在 `HomeStore+ControlWrite.swift`、`HomeStore+Controls.swift`、`HomeStore+Backend.swift`、`HomeStore+Security.swift`、`HomeStore+Undo.swift`、`HomeStore+Capabilities.swift`、`HomeStore+Onboarding.swift`、`HomeStore+Resume.swift` 中的数十处 `lgClientServes(...)` 特判分支。
   - **保留验证**：HA `media_player`/`remote` 与米家 MIoT 电视卡使用 `MediaPlayback.swift`、`MediaArtworkLoader.swift`、`TVDetailDrawer.swift`、`windows/src/core/mediaPlayback.ts`、`tvMediaDrawer.ts`，仅需从 `TVDetailDrawer.swift` / `HomeStore+Controls.swift:2210` 去掉 LG 专属 `screenOffEntityId` 按钮与 `HomeStore+Undo.swift:510-517` 的 LG `allOffChange` 分支，核心电视卡零回归。
   - **必改门禁**：`scripts/check.sh:167-170` 硬编码检查 `LGWebOSClient.swift` 中的 `defaultHost = ""`，P3 必须删除该检查，否则 `pre-commit` 即刻失败。
   - **跨包依赖**：`tv_bridge.rs:1` 引用 `job_object::ManagedCameraProcess`、`TVBridgeClient.swift:25` 引用 `SupervisedProcessIdentity`、`ddc_ci.rs:122` 引用 `system_events::is_internal_output_technology` → **P3 必须在 P6、P7 之前合入**。

4. **P4（面板花活）—— 撤销系统真实调用面 & 离线探测隔离清晰**
   - **撤销系统真实复用路径**：
     - macOS `HomeStore+Undo.swift` 的 `scheduleUndoBanner` + `undoTurnAllOff` + `runBatchCommands` 被 5 条保留路径共用：`turnAllOff`（line 579）、`executeQuickAction` 3 个快捷动作（line 296）、`HomeStore+Controls.swift:1567`（HA/MIoT「更多设置」Facet 写入）、`HomeStore+Assistant.swift:2115`（本地一句话口令）、`HomeStore+Onboarding.swift:604`（新手引导全关演练）。场景 `triggerScene`（lines 109–148）原本就没有撤销。
     - Windows `lastUndoAction` / `performUndo` 被全关、3 个快捷动作、`intentExecution.ts`（本地口令）和 `commandDispatch.ts:1452`（可逆 Facet 写入）共用。
     - **真正冗余的是第二套撤销**：10 分钟常驻顶栏胶囊 `UndoAvailabilityTracker.swift` + `windows/src/ui/undoTracker.ts`（205 行）+ `lastAssistantUndo` / `undoLastAssistantAction`（`HomeStore+Assistant.swift:1192-1399`，207 行重复撤销逻辑）+ `UndoPhrase`。**结论**：保留统一的 10/15 秒 `UndoBanner` 服务 **全关 + 3 个快捷动作 + 本地口令**（并决定是否顺便去掉 Facet 撤销），直接砍掉 10 分钟常驻胶囊与 `lastAssistantUndo`。
   - **离线局域网探测**：仅 macOS 有（`MiCloudProvider.swift:109-115,706,1910-2000`、`LocalMiIOClient.swift:204,316-355`、`DeviceTransportDiagnostics.swift:64-74`、`DeviceTransportReadoutView.swift:167`），与真正的 miIO LAN 混合读写完全解耦，可安全剥离。
   - **顺带清理孤儿**：`HotkeyHUDController`（`MacOSPrivacyAndHUD.swift:43`，全仓仅 `HotkeyAndNotificationManager.swift:369` 供自定义单设备快捷键调用）在 P4 删完自定义快捷键后即成死代码，应同步删除（仅留 `ScreenSharingPrivacy`）。

5. **P5（诊断与统计合并）—— 两处设计坑**
   - **未支持设备列表矛盾**：`UnsupportedDeviceCollector`（383 行）+ `UnsupportedDeviceScanner`（405 行）+ Windows `diagnosticsAndScanner.ts:346-650` 就是 Must-Have #3 所指的「未支持设备列表」，同时在主面板底部提示行（`ControlCenterPanel.swift:588` / `ClassicControlCenterPanel.swift:652`）和设置页展示。不能一边保留列表、一边删扫描器。
   - **「今日电量」不能仅靠删除 `EnergyHistory` 得到**：`PlugSpec.energyKwh`（`Models.swift:192` / `models.ts:72`）是硬件上报的**累计总电量**，不是今日电量（`EnergyHistory.swift:90,209,367` 通过记录每日首次读数算增量得到 `todayKwh`）。若彻底删除 `EnergyHistory`（528 + 761 行）与电费设置页（343 + 675 行），要么改文案/行为为「**当前功率 + 累计电量**」（零持久化），要么保留 ~60 行极简今日基线缓存。
   - **防误伤**：`windows/src/core/safetyAndHealth.ts`（1,529 行）前半部分是核心安全告警策略，仅 lines 832–1529 是 `OfflineHistory` + `WeeklyHealthReport` + `WeeklyHealthReportSchedule`，不可整文件删除。

6. **P6（自动化与定时指令）—— 强烈建议同步删除定时指令，但须保留两处核心底层**
   - **定时指令体量与安全耦合评估**：
     - 体量极大：生产代码 **~2,100+ 行**（`AssistantSchedule.swift` 356 + `HomeStore+Assistant.swift:1400-1942` ~540 + `scheduledCommands.ts` 421 + `ui/scheduledCommands.ts` 362 + `miAccountControl.ts` ~250 行暂停/重验 + `HotkeyAndNotificationManager.swift` 补执行通知 + `speechGuard.ts:857` 锁屏守卫），测试 **~3,500+ 行**。
     - 耦合极深：它是 `ADR-0019` `sourceScopes`、`foreignScheduledCommands`、`missedScheduledCommands`、`PausedScheduledCommand` 和 `CapabilityReferenceVerdict.revalidatePausedTimer` 复杂度的最大来源。**强烈赞成随 P6 一起删除**（米家与 HA App 自身都有原生云端/网关定时，电脑休眠即错过，桌面端做定时本来性价比极低）。
     - **连带影响**：本地口令的延时短语（`DelayPhrase`："10 分钟后关灯"）须同步退场，并删除 `scheduled_command_golden.json` 与 `intent_golden.json` 中的 `delayCases`/`cancelCases`（需 Opus 明确豁免横切契约第 3 条）。
   - **核心底层不可误删**：
     - macOS `SystemActivityMonitor.swift`（375 行）：负责锁屏状态推送（Must-Have #5）与休眠/唤醒/网络恢复（驱动 `HomeStore+Resume.swift`），**必须保留**。
     - Windows `windows/src-tauri/src/system_events.rs`（1,045 行）：`PowerRegisterSuspendResumeNotification` 驱动 `network_monitor.rs:365` 的休眠唤醒重连，**必须裁剪保留 ~180 行电源/息屏唤醒桥接**，仅删除电池、外接显示器、摄像头/麦克风占用与专注/全屏监测（~850 行）以及整个 `wifi.rs`（270 行）。
     - `HotkeyAndNotificationManager.swift:1133,1149` 去掉 `MacContextObserver.focusActive()` 调用，专注模式免打扰直接交给系统 `UNNotificationInterruptionLevel` 处理。

7. **P7（摄像机收敛）—— 双端 HA 实时流依赖关系完全不同**
   - **macOS**：
     - HA 实时流（`HomeProvider.swift:1154-1217`）主路径为 `.hls(hlsURL)` → `CameraHLSPlayerFactory.makePlayerItem`（`CameraLivePanelController.swift:1761,1786`）→ **`CameraHLSLoopbackRelay.swift`（1,100 行）+ `HAHLSPlaylistPolicy.swift`（673 行）** → 系统 `AVPlayer`；兜底 `.mjpeg`（内置 URLSession 解析器）和 `.snapshot`。
     - **完全不依赖** `go2rtc`（`XiaomiCameraBridge.swift` 1,819 行）与 fMP4 链路（`FragmentedMP4Demuxer.swift` 842 行 + `CameraLiveVideoPlayer.swift` 1,322 行 + `CameraLivePlayback.swift` 177 行 + `CameraLivePlaybackClock.swift` 42 行 + `Go2RTCFrameEndpoint.swift` 24 行，全仓仅 `.liveMP4` 使用）。可放心整删 fMP4 / go2rtc / PTZ / 通用摄像机 / 事件库 / 自动画中画，**但必须保留 `CameraHLSLoopbackRelay.swift` + `HAHLSPlaylistPolicy.swift`** 以守住 DNS 重绑定/同源/防重定向安全边界！
     - 保留 `DoorbellNotification.swift`、`DoorbellRing.swift`、`HomeStore+Doorbell.swift`（剥离 `cameraPipPinnedSwitchesKey`）、`DoorbellNotificationThumbnail.swift`。
   - **Windows（关键缺口与修补方案）**：
     - 现行 `cameraLive.ts:653-667` 已将 HA `snapshotPath` 转为 `/api/camera_proxy_stream/<entity>?token=...`，但 `needsHlsTranscodeBridge`（lines 1301–1322）对 `/api/camera_proxy` 刻意返回 `true` → 调 `bridge_hls_camera_stream`（`camera.rs:90-136`）→ 强依赖 `ensure_go2rtc_running` + `go2rtc_jpeg_frame`！原因是 `tauri.conf.json:33` CSP 禁止 WebView2 直连 HA 局域网源，且必须走 Rust 的 `EndpointAddressPolicy` + DNS 钉扎。
     - **修补方案（约 +120 行 Rust）**：保留精简版 `camera_hls.rs`（去掉 M3U8 重写，或改为通用同源安全回环代理 `ha_camera_proxy.rs`），把 HA `/api/camera_proxy_stream/`（原生 MJPEG 流）与 `/api/camera_proxy/`（抓拍）经 `127.0.0.1:<ephemeral_port>/<128bit_token>/...` 转发给 WebView2 `<img src="http://127.0.0.1:...">`（已符合 `tauri.conf.json:33` `img-src ... http://127.0.0.1:*`！）或经 Rust 拆 JPEG 帧走 IPC Base64。这样 Windows 可彻底删除 `go2rtc.exe`、`ffmpeg-silent.exe`、`camera-bin.yml`、`job_object.rs`（726 行）、`process_supervisor.rs`（1,176 行）、`camera.rs`（2,924 行）、`camera_stream.rs`（774 行）、`camera_events.rs`（715 行）、`camera_pip.rs`（672 行）！
   - **米家摄像机退化**：需在 `MiotSynthesizer.swift` & `windows/src/core/miCloud/synthesis.ts` 确认米家摄像机仍合成 `.camera` 还是 `.plug`/`.generic`（若退化为普通卡开关，需核对 `ManualControlPolicy` 对摄像机开关的二次确认与 `joinsAllOffByDefault == false` 黄金语料不被破坏！见第 8 节待拍板问题）。

8. **P8（主题收敛，须等 PR #595 合入）**
   - **macOS**：可整删 10 个 Liquid Glass 视图文件（`ControlCenterPanel.swift` 1,139、`ControlCenterPanelChrome.swift` 1,462、`ControlCenterPanelLayout.swift` 771、`ControlCenterPanelStacks.swift` 758、`DeviceCardView.swift` 1,346、`ClimatePanelModule.swift` 341、`SensorCardView.swift` 939、`SmallDeviceTile.swift` 246、`StackedCardGeometry.swift` 60，合计 ~7,062 行；`ControlCenterPanelActivities.swift` 149 行需保留其中 Classic 用的 `PanelActivityCard` 并迁出）。**注意**：`ThemeAndMotion.swift`（1,486 行）不能整删，Classic 与抽屉仍大量使用 `AppleMotion` 和少量 `adaptiveGlass`/`AdaptiveGlassContainer`（`ClassicPanelDesign.swift:161`、`ApplianceDetailDrawer.swift:34`、`CoverDetailDrawer.swift:298`、`SettingsWindowView.swift:170`），应瘦身保留 `AppleMotion` 并将残余 `adaptiveGlass` 替换为原生 `Material`（随后可删 `check.sh:223-228` `.glassEffect` 检查）。
   - **Windows**：`win_theme.rs`（638 行）与 `winTheme.ts`（111 行）被 Classic 复用（Classic 在 Win11 22H2+ 用 `TransientAcrylic`、设置窗用 `Mica`、托盘图标随浅深色适配），仅删除 `PanelTheme::Fluent` 分支与双悬浮岛逻辑；**`styles.css`（7,286 行）须格外小心**：`data-panel-theme="fluent"` 仅出现 12 次，而 `data-panel-theme="classic"` 覆盖了 131 处——因为 Fluent 是历史基准样式、Classic 是覆写层！需要折叠覆写、删 `.win-island*` 并跑 `npm --prefix windows run verify:ui` 视觉验收。

9. **P9（功能管理收敛）**
   - `Shared/capability-manifest.json` 共 8 个 feature：删完 P1–P8 后，`voice-input`/`ai-assistant`/`companion-integration`/`event-automation` 已删，`proactive-suggestions`/`plug-energy` 已退化为无后台状态，仅剩 `sensor-history`（常开）和 `camera-live`（HA 摄像机）。
   - `CapabilityReferenceVerdict`（macOS 636 + Windows 476 行）和 `HomeStore+Capabilities.swift`（2,399 行）/`miAccountControl.ts`（2,197 行）的核心价值是在停用连接/设备类型时**计算并暂停受影响的定时指令与自动化规则**；P6 删完定时与自动化后，它几乎空转。

---

## 3. 反对项（附理由）

1. **反对删除 `EmptyPanelDiagnosis`（P5）**
   - **代码事实**：`EmptyPanelDiagnosis.swift`（121 行）+ `EmptyPanelDiagnosisSupport.swift`（171 行）+ `emptyPanelDiagnosis.ts`（75 行）+ `empty_panel_diagnosis_golden.json`（230 行），**双端合计仅 ~367 行纯逻辑与文案**，零后台开销、零外部依赖。
   - **理由**：米家扫码多区域（中国/欧/美/新/俄）登录成功后「面板 0 设备」是用户最常见的头号困惑，它能精确区分「会话过期需重扫」「服务器区域选错」「同步报错」「家庭下无设备」并给出一键恢复按钮。删它省不到 400 行，却直接损伤核心米家登录体验。
2. **反对一刀切去掉「允许 URL 直控（`allow_url_direct_control`）」开关（P2 待定项）**
   - **代码事实**：`URLCommandHandler.swift:501` 与 `appUrlCommand.ts` 即使开启直控，高风险设备仍必须过 `ManualControlPolicy` 二次确认且受锁屏拦截保护。
   - **理由**：既然已删掉 Raycast / CLI / MCP / App Intents，URL Scheme 是保留下来的**唯一外部集成入口**。若彻底去掉该开关、强制每次弹 `NSAlert`，Stream Deck / Alfred / AutoHotkey 快捷开关普通台灯都无法无感执行，等于把 URL Scheme 废了一半。建议：**保留开关、默认关闭、附 12pt 风险说明**，同时对带旧 `token=` 参数的链接一律 fail-closed 拒绝。
3. **反对把撤销砍到「只留全关」或完全去掉本地口令/快捷动作撤销（P4）**
   - **代码事实**：`HomeStore+Undo.swift` 的 `RunningBatch` + `scheduleUndoBanner` + `undoTurnAllOff` 是一套统一引擎，全关、3 个快捷动作、本地一句话口令共享 95% 代码；删掉快捷动作/口令的撤销入口省不了多少代码，反而会让误点「全屋关灯」或口令误识别批量关错设备时无法一键恢复。
   - **替代方案**：保留统一 10/15 秒 `UndoBanner` 覆盖 **全关 + 3 个快捷动作 + 本地口令**，改为**狠砍第二套并行撤销**（`UndoAvailabilityTracker` 10 分钟常驻胶囊 + `lastAssistantUndo` / `undoLastAssistantAction` 207 行重复代码 + `UndoPhrase`）。
4. **反对强行维持 P5 的「删未支持设备扫描」与 Must-Have #3 的「保留未支持设备列表」并存**
   - 二者是同一套代码，必须明确二选一（见第 8 节待拍板问题，个人倾向：**整删扫描器与列表，同步从 Must-Have #3 移除**，因为通用兜底卡已覆盖几乎所有带可控属性的设备）。

---

## 4. 新增建议（草案漏掉、可更大胆删或合并的项）

| # | 建议项 | 位置与体量 | 理由与风险 |
|---|---|---|---|
| **A1** | **彻底拆除 `CapabilityManifest` + `CapabilityReferenceVerdict` + 设备类型裁剪（升级 P9）** | `Capability*.swift` + `HomeStore+Capabilities.swift` + `DeviceTypeSelection*` + `capability*.ts` + `miotTypePruning.ts` + `haTypePruning.ts` + `miAccountControl.ts` 等，**生产 ~8,660 行 + 测试 ~11,300 行 + 夹具 1,501 行** | P1–P8 删完后已无定时/自动化需暂停，也无可选功能生命周期管理；连接开关/移除保留 `HomeStore+ConnectionRemoval.swift` / `connectionRemoval.ts` 极简版，隐藏不想要的设备直接用已保留的「隐藏设备（`hiddenDeviceIds`）」。风险：须明确移除「按设备大类屏蔽」功能与 `ADR-0023`（标为已取代），确保单设备隐藏与安全告警（水浸/烟感等）零回归。 |
| **A2** | **删除双端设置页搜索引擎** | `SettingsSearch.swift` (754) + `windows/src/ui/settingsSearch.ts` (961) + 测试 ~600 行，合计 **~2,300 行** | 瘦身后设置页从 6 个庞杂标签收敛为 3–4 个短页面（连接 / 常规 / 安全 / 关于），共十几个选项，根本不需要带拼音打分与不可达原因解释的全文搜索引擎。且若在早期（P1 或单独前置）先删，可大幅减少 P1–P9 在设置页的合并冲突！ |
| **A3** | **删除 10 分钟常驻顶栏撤销胶囊与 `lastAssistantUndo` 第二套撤销** | `UndoAvailabilityTracker.swift` (44) + `HomeStore+Assistant.swift:1192-1399` (207) + `windows/src/ui/undoTracker.ts` (205) + UI 挂载点，合计 **~550 行生产 + 测试** | 统一只保留 10/15 秒撤销横幅（支持悬停暂停），删掉第二套并行状态与口令「撤销」分支，大幅简化状态机。 |
| **A4** | **删除面板内「新手任务清单 / 全关演练」卡片（保留首次连接向导）** | `OnboardingChecklist.swift` (86) + `OnboardingChecklistCard.swift` (216) + `HomeStore+Onboarding.swift:585-650` + Windows 对应部分，合计 **~500 行** | 首次打开时保留「扫码登录米家 / 连 HA / 试用演示」连接向导（`OnboardingGuideView`），去掉连接成功后赖在主面板顶部的 3 步教学清单与演练横幅，面板更清爽。 |
| **A5** | **顺手删 `HotkeyHUDController`、`scripts/menubarhome`、`liquidGlassSlider.ts`、`motionSpring.ts`、`probe_lan_gateway.py` 等孤儿/低价值代码** | `MacOSPrivacyAndHUD.swift` HUD 段 (~85 行)、`scripts/menubarhome` (28 行)、`windows/src/ui/liquidGlassSlider.ts` (165 行，若 Classic 换用标准滑条)、`scripts/probe_lan_gateway.py` (34 KB，调研遗留脚本)、`Shared/go2rtcConfig.json` | 都是对应功能删除后的直接孤儿或一次性调研遗产（`probe_lan_gateway.py` 在 `check.sh:346` 还有自检，可确认是否纯历史脚本后在 P10 移除）。 |
| **A6** | **简化「自定义设备分组」（文件夹合并）与「编辑模式抖动拖拽」评估** | `ClassicGroupNamePrompt.swift` (64) + `GroupPrefs`（`DeviceLayout.swift:503+`、`ClassicControlCenterPanelLayout.swift`、`ControlCenterPanelLayout.swift` 等 ~500+ 行） | 草案 P4 删了房间自动分组胶囊和圆弧手柄，但双端还留着「长按抖动 + 拖卡重叠建自定义分组文件夹」。若追求极致回归初心（房间标签 + 收藏置顶 + 右键换半行/整行），自定义分组文件夹也是极少用却重度入侵布局代码的模块，建议让 Opus 拍板是否一并砍掉。 |
| **A7** | **把插座电量直接简化为「当前功率 + 累计电量」或仅「当前功率」** | 彻底删除 `EnergyHistory.swift` (528) + `EnergySettingsSection.swift` (343) + `energyHistory.ts` (761) + `energySettingsView.ts` (675)，净省 **~2,300 行 + 测试** | 避免为了「今日电量」再维护一套跨重启/跨日持久化账本（计算机休眠期间本来也抓不到午夜读数，累计电量或实时功率更诚实）。 |

---

## 5. 修订后的拆分与顺序（防热点冲突 & 快照冲突）

### 热点文件冲突矩阵

- **超级热点（几乎每包都改）**：`HomeStore.swift`、`SettingsWindowView.swift`、`SettingsSearch.swift`、`windows/src/ui/app.ts`、`settingsViews.ts`、`settingsEvents.ts`、`windows/src-tauri/src/main.rs`、`scripts/check.sh`、`docs/feature-map.md`、`docs/capabilities.json`、`docs/platform-matrix*.md`、以及 **macOS 20 张快照 PNG**（尤其 `settings-*.png` 与 `classic-panel-*.png`）。
- **硬依赖链**：
  1. `P3` → `P6`（`ddc_ci.rs:122` 引用 `system_events::is_internal_output_technology`）
  2. `P3` → `P7`（`tv_bridge.rs:1` 引用 `job_object.rs`；`TVBridgeClient.swift:25` 引用 `SupervisedProcess.swift`）
  3. `P1 + P2 + P4 + P6 + P7` → `P9`（必须先清空全部 feature / 定时 / 自动化消费者，再拆能力管理与引用判决引擎）
  4. `PR #595` → `P8`（经典面板扁平化合入后再删 Liquid Glass / Fluent 双悬浮岛）
  5. `P1–P9` → `P10`（最后统一同步 README / GLOSSARY / ADR / 官网 / CHANGELOG）

### 推荐执行波次（最多 2 路并行，避免二进制 PNG 与大文件冲突）

```mermaid
flowchart LR
    W0["Wave 0 (可选): 删 SettingsSearch (A2)"]
    W1A["Wave 1A: P3 外设插件 (TV桥+LG+DDC)"]
    W1B["Wave 1B: P2 伴生端与系统集成"]
    W2A["Wave 2A: P1 AI与语音"]
    W2B["Wave 2B: P7 摄像机收敛"]
    W3A["Wave 3A: P6 自动化与定时指令"]
    W3B["Wave 3B: P5 诊断与统计合并"]
    W4A["Wave 4A: P4 面板花活"]
    W4B["Wave 4B: P8 主题收敛 (等 #595)"]
    W5["Wave 5: P9 能力管理彻底收敛"]
    W6["Wave 6: P10 文档/ADR/官网/CHANGELOG 收口"]

    W0 --> W1A
    W0 --> W1B
    W1A --> W2B
    W1B --> W2A
    W2A --> W3A
    W2B --> W3B
    W3A --> W4A
    W3B --> W4A
    W4A --> W5
    W4B --> W5
    W5 --> W6
```

- **为何这样排**：
  - **Wave 0（如采纳 A2）**：单 PR 先删双端 `SettingsSearch`，仅 ~200 行修改、~2,300 行删除，立刻消除后续 8 个包在 `SettingsSearch.swift` / `settingsSearch.ts` 的必撞热点。
  - **Wave 1（P3 + P2 可并行，逐个合入）**：
    - `P3` 先把最深的外设钩子（`LGWebOS`、`TVBridge`、`DDC/CI`）和跨包依赖解开，为 `P6`/`P7` 扫清道路；
    - `P2` 删 `raycast/`、`scripts/mijia*`、`AppIntents`、`Spotlight`、`FocusFilter`，立即把 `macos-appintents` 与 `raycast` CI 从后续每轮 PR 账单里永久移除（省 CI 时间！）。
    - 两者代码面几乎正交，仅在 `SettingsWindowView.swift` / `main.rs` / `docs` 有小幅交叠，后合入者 `git merge origin/main` 即可。
  - **Wave 2（P1 + P7 可并行，逐个合入）**：
    - `P1` 删 AI 与语音，且 `P2` 已先删 `AppIntents`（减少 `CommandIntent` 联动），`P1` 删掉 `settings-assistant-light.png`；
    - `P7` 在 `P3` 合入后即可彻底删 `go2rtc` / `camera-bin.yml` / `job_object.rs` / `process_supervisor.rs`，立刻把最耗时的 `windows-camera-bin` 和 `go2rtc-test` CI 永久移除！
    - 注意体量：`P7` 删除体量最大（~19.5k 生产 + ~8.6k 测试）且含 Windows 纯 Rust HA 代理替换（~150 行新增），如单 PR 过重，**建议把 P7 拆成 P7a（删通用摄像机 + PTZ + 事件库 + 自动 PiP）和 P7b（删米家 P2P + go2rtc + `camera-bin.yml` + Windows 纯 Rust HA MJPEG 代理）两个连续 PR**，每步都能独立验证 HA 摄像机实时流不回归！
  - **Wave 3（P6 + P5 可并行，逐个合入）**：
    - `P6` 删事件自动化与定时指令（在 `P1` 瘦身 `HomeStore+Assistant.swift` 和 `P3` 删 `ddc_ci.rs` 之后做，冲突最小）；
    - `P5` 删周报 / 诊断生成器 / 电量账本（主要集中在 `SettingsWindowView` 关于页、`Energy*`、`connectionsAndDiagView.ts`），与 `P6` 几乎无重叠。
  - **Wave 4（P4 与 P8 串行，或确认 #595 已合入后再开 P8）**：
    - **`P4` 与 `P8` 不建议并行**：二者都重度改动主面板布局与 `ClassicControlCenterPanel*.swift` / `panelView.ts` / `styles.css` 及全部主面板 PNG 快照。推荐等 `#595` 合入后 **先 `P8`（删 Liquid Glass + Fluent 双悬浮岛，直接把 macOS 面板代码量和快照数砍半！）→ 再 `P4`**，这样 `P4` 只需改 Classic 一套面板，工作量减半且少重录一半快照！
  - **Wave 5（P9）**：在所有功能包与主题包落地后，一举拆掉 `CapabilityManifest` + `CapabilityReferenceVerdict` + 设备类型裁剪。
  - **Wave 6（P10）**：全仓收口文档、`ADR` 状态（0009 / 0013 / 0019 / 0023 / 0024 / 0026 标为「已取代」，0022 修订为现行 `snapshot-failures` 流程）、官网文案与 `CHANGELOG.md` 1.5.0 段。

---

## 6. 升级清理契约完整清单（1.4.x → 1.5.0 首次启动一次性、幂等、失败不阻塞）

草案目前遗漏了 **macOS TV Bridge 真实槽名（`tvBridge.cred.*` 而非 `tv-bridge:`）、LG TLS 证书指纹槽（`lg_certificate_sha256_*`）、摄像机事件库目录（`CameraEvents/`）、Windows PiP 窗口位置文件（`camera-pip-bounds.json`）、TV Bridge 本地目录、macOS Spotlight 索引清理、孤儿 `go2rtc` 进程安全终止、以及 1.0.x 遗留 UserDefaults 明文 AI/LG 键**。完整清单如下：

### A. 钥匙串 / Windows 凭据管理器

| 归属包 | macOS Keychain（`service = com.jryang1997.MenuBarMijia`，在 `credential_vault_v1` 单条目 JSON 字典内 + pre-1.1.0 独立项） | Windows 凭据管理器（Target = `<name>.com.jryang.menubarmijia`，通过 `CredEnumerateW` 前缀枚举删除） | 证据 |
|---|---|---|---|
| **P1 AI** | `assistant_api_key` 及全部 12 个预设槽：`assistant_api_key_{openrouter_jev,native_jev,deepseek,siliconflow,dashscope,zhipu_glm,moonshot_kimi,openai,gemini,groq,ollama,custom}`（按前缀 `assistant_api_key` 一并清除）；外加清理旧版 `UserDefaults` 明文回退键 `keychain_fallback_assistant_api_key*` | `assistant_api_key` 及前缀 `assistant_api_key_*`（`CredEnumerateW("assistant_api_key*")`） | `AssistantConfig.swift:5-18,540-556`, `KeychainAndPrefs.swift:172-174`, `credentials.rs:4,11-20` |
| **P3 LG & 电视桥** | `lg_webos_client_key`、`lg_certificate_sha256_*`（按主机 SHA-256 命名的证书指纹槽！）、`tvBridge.cred.*`（**注意 macOS 槽名是点号前缀，不是 `tv-bridge:`！**）；外加清理旧版 `UserDefaults` 明文回退键 `lg_webos_client_key` | 前缀 `tv-bridge:*`（`CredEnumerateW("tv-bridge:*")`） | `LGWebOSClient.swift:46-47`, `LGCertificateTrust.swift:162`, `TVBridgeStore.swift:217`, `credentials.rs:33` |
| **P7 通用摄像机** | 前缀 `generic-camera:*` | 前缀 `generic-camera:*`（`CredEnumerateW("generic-camera:*")`） | `GenericCameraSource.swift:43,88-97`, `camera.rs:147`, `credentials.rs:32` |
| **严禁误删（保留）** | `ha_access_token`、`mi_session`（及多账号槽）、`ha_fallback_token` 迁移链路 | `ha_token`、`mi_session`、`mi_session_*` | `KeychainAndPrefs.swift:27,168-204`, `credentials.rs:4,21` |

> 实现建议：在 macOS `CredentialVault` 增加 `removeAccounts(matching: (String) -> Bool)`，一次原子写回同时清掉所有命中前缀（如果 vault 当前不可读/用户拒绝钥匙串授权，则跳过本次清理、不置完成标记，下次启动再试，绝不覆盖或破坏其他凭据）；Windows 在 `credentials.rs` 复用 `CredEnumerateW` 逻辑，按 `assistant_api_key*` / `tv-bridge:*` / `generic-camera:*` 枚举并精确校验后缀 `.com.jryang.menubarmijia` 后逐条删除。**注意**：若在 `credentials.rs` 中把被删前缀从 `allowed_credential_name` 移除了，升级清理必须走独立的内部清理函数（不经前端 `secure_store_*` IPC）。

### B. 磁盘文件与目录

| 归属包 | macOS 路径 | Windows 路径 | 证据 |
|---|---|---|---|
| **P2 伴生快照** | `~/Library/Application Support/MenuBarMijia/raycast-snapshot.json`（及 `.raycast-snapshot.tmp-*`） | `%LOCALAPPDATA%\MenuBarMijia\raycast-snapshot.json`（及 `.raycast-snapshot.tmp-*`） | `RaycastSnapshot.swift:433-437`, `companion.rs:9-10,95` |
| **P3 电视桥运行目录** | `~/Library/Application Support/MenuBarMijia/TVBridge/`（含下载/拷贝的 `mbh-tv-bridge` 二进制） | `%LOCALAPPDATA%\MenuBarHome\TVBridge\`（**注意目录名是 `MenuBarHome` 不是 `MenuBarMijia`！**） | `TVBridgeStore.swift:153`, `tv_bridge.rs:109` |
| **P7 go2rtc / ffmpeg** | `~/Library/Application Support/MenuBarMijia/bin/`（`go2rtc`、`go2rtc.yaml`、`go2rtc.owner`、`go2rtc.pid`、`go2rtc.log`） | `%LOCALAPPDATA%\MenuBarMijia\bin\`（`go2rtc.exe`、`ffmpeg-silent.exe`、`go2rtc.yaml`、`go2rtc.owner`、`go2rtc.pid`、`go2rtc.log`） | `XiaomiCameraBridge.swift:1088-1117`, `process_supervisor.rs:68,1158-1162` |
| **P7 摄像机事件库** | `~/Library/Application Support/MenuBarHome/CameraEvents/`（`events.json` + `snapshot-*.jpeg`，**注意目录名是 `MenuBarHome`**） | `%LOCALAPPDATA%\MenuBarMijia\CameraEvents\`（`events.json` + `snapshot-*.jpeg`） | `CameraEvent.swift:48-52`, `camera_events.rs:16-17,73-76` |
| **P7 Windows PiP 坐标** | — | `%LOCALAPPDATA%\MenuBarMijia\camera-pip-bounds.json` | `camera_pip.rs:168` |
| **严禁误删（保留）** | 规范设备注册表（`CanonicalDeviceRegistryFile`）、传感器历史数据 | `%LOCALAPPDATA%\MenuBarMijia\ipc-endpoint.json`（单实例用）、`canonical-device-registry*`、授权源存储 | `companion.rs:11`, `canonical_registry.rs` |

### C. 后台进程、系统集成、登录项、URL 协议与计划任务

| 类别 | 现行状态 | 1.5.0 升级清理动作 |
|---|---|---|
| **后台孤儿进程** | 旧版崩溃或热更新重启可能遗留 `go2rtc` / `go2rtc.exe` / `ffmpeg-silent.exe` / `mbh-tv-bridge` | 首次启动删除 `bin/` 前，先读 `go2rtc.owner` / `go2rtc.pid`，**严格校验 PID + 进程名/启动时间归属本应用后**发送 `SIGTERM`/终止（绝不盲目 `killall go2rtc`，避免误杀用户自装的 go2rtc），再删文件。 |
| **macOS Spotlight 索引** | 1.4.0 用户若开启过 Spotlight 索引，系统 CoreSpotlight 库里会永久残留设备/房间/场景条目 | **必须做一次性清理**：macOS 首次启动（带 `.app` bundle 守卫，由 `UserDefaults` 版本标记控制幂等）调用 `CSSearchableIndex.default().deleteAllSearchableItems()`（`SpotlightIndexer.swift:161`）。 |
| **macOS App Intents / Focus Filter** | 随 `.app/Contents/Resources/Metadata.appintents` 静态注册 | 打包去掉 `Metadata.appintents` 后系统 LaunchServices 自动撤销，无需运行时清理。 |
| **登录项 / 开机自启** | macOS：`SMAppService.mainApp`（`LaunchAtLoginLive.swift:18`）；Windows：`HKCU\Software\Microsoft\Windows\CurrentVersion\Run\MenuBarHome`（`desktop_shell.rs:4,229`） | **保留不动**（Must-Have #8），且无其他独立 helper 登录项或 LaunchAgent。 |
| **系统计划任务 / LaunchAgents** | 全仓核查：**不存在**任何 `launchd` plist 或 Windows Task Scheduler（`schtasks`）注册；定时指令和周报均为进程内计时器 | 无需系统级计划任务清理；`UserDefaults`/`localStorage` 中残留的 `assistant_scheduled_commands_v1`、`menumijia.windows.scheduledCommands.v1`、自动化规则键无害（按横切契约第 2 条不驱动任何行为，也可在清理时顺手 `removeObject`）。 |
| **URL 协议注册** | macOS：`Info.plist` `CFBundleURLTypes`（`menumijia`、`menubarhome`）；Windows：`HKCU\Software\Classes\{menumijia,menubarhome}`（`companion.rs:982-986`）+ Toast AUMID `AppUserModelId\com.jryang.menubarmijia`（NSIS/WiX） | **全部保留不动**（Must-Have #9 与交互式安全/门铃通知均依赖它们）。 |

---

## 7. macOS 像素快照基准现行流程

经过查阅 `.github/workflows/ci.yml`、`scripts/record_snapshots.sh`、`CODING_STANDARDS.md`、`Tests/MenuBarMijiaAppTests/SnapshotTests.swift`、`SnapshotAssertion.swift` 与 git 提交记录（`1eb7aa2c`、`40e7c549`、`585ac92b`、`c5122b80`）：

1. **现行事实（纠正草案与 ADR-0022 的过时信息）**：
   - `.github/workflows/record-snapshots.yml` 和 `.github/workflows/snapshot-guard.yml`（以及 `no-snapshot-change` PR 标签、`scripts/adopt_snapshot_artifact.sh` 等）**已在 `#354`（commit `1eb7aa2c`，2026-11-21）被全部删除**。`ADR-0022` 第 3 条所写的「手动工作流 Record snapshots」当前并不存在。
   - 当前快照已精简至 **20 张核心主屏 PNG**（`Tests/MenuBarMijiaAppTests/__Snapshots__/SnapshotTests/`）：12 张双主题主面板/卡片（6 classic + 6 liquid）、6 张设置标签页、1 张新手引导、1 张摄像机双摄切换窗口。
   - 唯一权威基准渲染环境固定在 GitHub 托管 **`macos-26-intel` + Xcode `26.6` + `zh_CN` 公制摄氏区域**（`ci.yml:363-418`）。本机 `bash scripts/check.sh` 默认跳过快照像素比对；`bash scripts/check.sh --snapshots` 和 `bash scripts/record_snapshots.sh` 仅作本机参考预览，不可直接提交本机渲染 PNG 作为基准。
2. **删 UI 后更新/重录基准的标准操作流程（与 `#596`/`#597` 实操一致）**：
   - **情况 A — 删除整个 UI 视图/主题/标签页**（如 P1 删 `SettingsTab.assistant`、P8 删 `liquid-*`）：直接删除 `SnapshotTests.swift` 中对应断言并 `git rm` 对应 PNG 文件即可，`macos-test` 一次全绿，无需重录。
   - **情况 B — 已有快照因删 UI 区块而像素变化**（如 `settings-general-light.png`、`settings-about-light.png`、`classic-panel-*.png`）：
     1. 推送 PR 分支触发 `ci.yml` 的 `macos-test`；
     2. `Compare UI snapshots` 步骤失败后，`SnapshotAssertion.swift:215-220` 自动把 `macos-26-intel` 渲染的新 PNG 写入 `${{ runner.temp }}/snapshot-failures/SnapshotTests/<name>.png`，并由 `ci.yml:412-418` 上传为 `snapshot-failures` artifact；
     3. 本地执行 `gh run download <run-id> -n snapshot-failures -D /tmp/snaps`，人工目视核对变化确实仅来自被删 UI 区块（非布局错位），将 PNG 拷入 `Tests/MenuBarMijiaAppTests/__Snapshots__/SnapshotTests/`；
     4. 以独立 commit（如 `test(snapshots): re-record baselines on macos-26-intel for P1`）推送，等待 `macos-test` 转绿。
   - **情况 C — 特别注意一个坑（新增/重命名快照）**：看 `SnapshotAssertion.swift:224-227`，当磁盘上**不存在**目标 PNG 文件时，它直接写入 `snapshotURL` 而**不会写入 `SNAPSHOT_ARTIFACTS`**，导致 CI 上传的 `snapshot-failures` 里没有新文件！因此若 P7 需要把 `camera-switcher-dual-lens-dark.png` 改名为单摄 HA 实况窗快照，**先在本地跑一次 `bash scripts/record_snapshots.sh` 提交占位 PNG，再推上 CI 让 `macos-26-intel` 触发 mismatch 并从 `snapshot-failures` 拉回权威渲染图**。
   - **减负建议**：若多个 UI 包连续改动同一批 `settings-*.png`，合并完前一包后下一包须先 `git merge origin/main` 再拉一次 CI artifact，切忌并发产生 PNG 二进制冲突；而先做 P8（删 6 张 `liquid-*`）可以让后续 P4 等包少维护 6 张快照。

---

## 8. 仍不确定、需要 Opus 拍板的问题

1. **P5 与 Must-Have #3 冲突（「未支持设备列表」去留）**：
   - Must-Have #3 写明保留「未支持设备列表」，P5 写明删「未支持设备扫描与反馈链接」。代码中两者是同一套 `UnsupportedDeviceScanner` + `UnsupportedDeviceCollector`（双端 ~1,500 行 + 测试）。
   - **请拍板**：(A) 连列表一起删，从 Must-Have #3 移除（推荐，最轻）；还是 (B) 保留只读扫描列表，仅删反馈 URL 生成器？
2. **P9 收敛深度（彻底拆除 vs 保留外壳）**：
   - 删完 P1–P8 后，`CapabilityManifest` + `CapabilityReferenceVerdict` + 设备类型裁剪（生产 ~8.6k 行 + 测试 ~11.3k 行）已无定时/自动化可暂停，也不剩可选功能开关。
   - **请拍板**：是否批准 **A1 彻底拆除**（标 `ADR-0023` 为已取代，仅保留连接启停/移除与既有单设备「隐藏设备」），还是用户明确想保留「按设备类型（如隐藏全部插座/传感器）批量勾选」？
3. **P6 删定时指令与横切契约第 3 条的冲突**：
   - 删定时指令会一并删除本地口令 `DelayPhrase`（"10 分钟后关灯"）并删改 `Tests/Fixtures/intent_golden.json`（移除 `delayCases`/`cancelCases`）和 `scheduled_command_golden.json`。
   - **请拍板**：确认删定时指令（推荐，净省 >5,500 行生产+测试且解锁 P9 彻底拆除），并明确豁免 `intent_golden.json` 中的延时用例。
4. **P7 米家摄像机退化后的卡片形态 & Windows 独立画中画小窗去留**：
   - **米家摄像机**：退化为「只带物理开关（需二次确认，不参与全关）的 `.camera` 卡（点击无画面按钮）」还是退化为 `.generic` 通用卡？前者对 `MiotSynthesizer` / `confirmation_golden.json` 改动最小且不改变现有设备 ID / 去重键，**建议前者**。
   - **Windows 实时画面窗口**：保留 HA 摄像机实时流时，Windows 是只保留面板内模态框（`cameraLiveModalView.ts`，删 1,219 行的 `camera_pip.rs` + `cameraPipWindow.ts`），还是手动点击时仍保留独立置顶小窗（仅删门铃自动弹出）？
5. **P5 插座电量统计的最终口径**：
   - `PlugSpec.energyKwh` 是累计总电量而非今日电量。
   - **请拍板**：(A) 简化为「当前功率 + 累计电量」（零账本、净删 ~2,300 行，推荐）；还是 (B) 保留 ~60 行极简今日基线增量以维持「当前功率 + 今日电量」？
6. **额外大胆删减项确认（A2 / A3 / A4 / A6 / 反对项）**：
   - 是否采纳：**A2 删双端设置页搜索（强烈推荐前置 Wave 0）**、**A3 删 10 分钟常驻撤销胶囊与 `lastAssistantUndo`**、**A4 删面板顶部新手任务清单（保留首次连接向导）**、**A6 删自定义设备分组文件夹**？
   - 是否采纳反对项：**保留 `EmptyPanelDiagnosis`（~367 行）**、**保留「允许 URL 直控」开关（默认关，且 fail-closed 拒旧 `token=`）**、**保留统一 10/15s 撤销横幅覆盖全关 + 3 个快捷动作 + 本地口令**？
   - 另外确认 `menumijia://ask?text=...`：P1 草案计划删除 `ask` URL 命令（需同步改 `app_url_command_golden.json`），是否确定删除，还是改为仅走本地口令解析？
