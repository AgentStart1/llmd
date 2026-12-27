# 开发

## 开发环境

- 根 Cargo 工作区要求 Rust 1.88 或更新版本，Tauri 应用要求 Rust 1.92 或更新版本。
- CLI 和桌面端构建需要 libclang。若不在默认搜索路径，设置 `LIBCLANG_PATH`。`Cargo.toml` 中固定的 `litertlm-rs` 版本决定使用的 `litertlm-sys`。默认构建从上游下载并校验 LiteRT-LM 原生库，再复制到 Cargo 可执行文件旁。
- Windows 使用 MSVC target。LiteRT-LM 提供 Windows、Linux 和 Apple Silicon macOS 的桌面预构建库。Intel macOS 无预构建包。分发桌面应用时须包含原生库，`app/src-tauri` 下的平台 Tauri 配置负责打包。
- 前端使用支持 Vite 的 Node.js 版本（20.19+ 的 20.x 或 22.12+），用 `npm --prefix app ci` 安装锁定的依赖。更新 npm 依赖时，同步 `app/package-lock.json` 和 `app/pnpm-lock.yaml`。

| 路径 | 职责 |
| --- | --- |
| `app` | Tauri 桌面端与移动端应用 |
| `cli` | CLI 与 TUI |
| `crates/llmd-core` | 共享 API 类型和提供方接口 |
| `crates/llmd-rlitert` | 通过 `litertlm-rs` 提供桌面端与终端推理 |
| `crates/llmd-server` | OpenAI 兼容 HTTP API |

Dependabot 每周检查 GitHub Actions、`app` 的 npm、两个 Cargo 项目，以及 Android 库和 IPC 示例的 Gradle 依赖。版本更新按生态系统分组，包括主、次和补丁版本。Android E2E 运行器的 Fantoccini action 类型必须与 `appium-client` 暴露的版本一致。`appium-client` 0.2.2 要求 Fantoccini 0.19。兼容性限制与 [Dependabot 例外](.github/dependabot.yml)必须一起更新。

## 常用验证

从仓库根目录按改动范围运行。前端相关静态检查需要先安装 npm 依赖。

| 范围 | 命令或步骤 |
| --- | --- |
| 宿主平台代码 | `./scripts/check-static.sh --host` |
| Android、JNI、Tauri 移动端生成或 Android 工作流 | `./scripts/check-static.sh --android` |
| 仅 Android 生成的 Gradle、Kotlin 或 AIDL | `./scripts/check-static.sh --android-kotlin` |
| 服务器或 API 行为 | `cargo test -p llmd-server` |
| 共享 crate、CLI 或跨 crate 约定 | `cargo test --workspace --locked` |
| `app/src-tauri` 行为 | `cargo test --manifest-path app/src-tauri/Cargo.toml` |
| OpenAI 兼容 HTTP API | [CLI 与 OpenAI API 集成测试](#cli-与-openai-api-集成测试) |
| Android 模型导入或 IPC 授权 | [Android 开发与验证](#android-开发与验证) |

Android Kotlin 检查需要已生成并同步覆盖配置的 Gradle 项目。验证完成后运行 `git diff --check`。

[Test 工作流](.github/workflows/test.yml)在 pull request、main 推送和手动触发时运行。main 上的运行建立 Rust 依赖缓存，后续 pull request 可恢复。Linux host 检查同时缓存根工作区的 `target` 和 `app/src-tauri/target`，Windows 打包仅缓存后者。Android debug 验证和主分支 Alpha 打包以不同键缓存 `app/src-tauri/target`，两者的目标产物使用不同 profile。缓存还包含 Cargo registry/git 下载。Rust 缓存 action 保留依赖，排除工作区输出和增量编译状态。main 检查通过后调用[共享构建](.github/workflows/build.yml)上传 Alpha APK。[发布工作流](.github/workflows/android-release.yml)只在发布 Release 时从标签重新打包，不运行测试或使用 Actions 依赖缓存。衡量时间收益时，比较冷、热运行，并计入缓存恢复与保存耗时及大小。

## Android 开发与验证

### 构建与源码归属

Android 源码在 `app/src-tauri/android`，Gradle 和 Kotlin 的生成覆盖配置在其中的 `patches` 目录。`app/src-tauri/gen/android` 是 Tauri 生成的 Gradle 工作区，已由 Git 忽略。Tauri 2.13 生成 Gradle 9.9.2 / AGP 9.5.2 项目，目标为 Android API 37。Android 检查前安装该 SDK 平台，并使用 CI 配置中的 JDK 21。维护中的 Android 库和 IPC 示例将 Java 与 Kotlin 编译到 JVM 17。

首次生成或更新 Tauri CLI 和 Rust crate 后，从仓库根目录执行：

```bash
npm --prefix app ci
npm --prefix app run tauri -- android init --ci
./scripts/sync-tauri-android-overrides.sh
```

构建本地 ARM64 Debug APK 时，还需安装 Android NDK 和 Rust 的 `aarch64-linux-android` target，并通过 Android SDK 环境变量定位工具链。然后运行：

```bash
npm --prefix app run tauri -- android build --apk --debug --target aarch64 --ci
```

在 `bundle.android.debugApplicationIdSuffix` 保留 debug 包名后缀。Tauri 构建后、单独用 Gradle 打包变体前，重新应用覆盖配置，因为生成步骤可能重置 application ID。修改前端后必须执行 Tauri 构建，将最新资源嵌入 Rust 库。

### 服务生命周期

`LlmdServiceHost` 在注入的串行调度器上管理 Off → Starting → Ready → Stopping → Off 生命周期，引擎操作在注入的 worker 上运行。应用单例跨 Activity 和 Binder 连接持有它。私有前台服务观察其状态，并提供持续可用的停止操作。Binder 客户端不能启动或替换模型。停止时取消提供方任务，等待会话清理后再关闭引擎。导入和删除要求服务已停止。导入保留原文件名，临时复制完成后才发布。

Android 13 及以上版本中，MainActivity 在分配所选引擎前请求通知权限，Activity 重建时保留待处理的显式模型 ID。调用方绑定方式和进程重要性见 [Binder IPC 接口](docs/android-tauri-ipc-api.md)。

### Android 单元测试

在生成的 `app/src-tauri/gen/android` 中运行 `./gradlew :llmd-android:testDebugUnitTest`，验证显式选择、就绪、加载取消、资源释放、初始化失败和精确模型清单。

### Android Appium 端到端测试

准备已连接的设备、指定的非空 `.litertlm` 模型、ADB 和带 UiAutomator2 驱动的 Appium。同一设备上的安装、模型推送和测试需要串行执行。

默认构建并原地安装 debug APK（`com.storytellerf.llmd.debug`）。脚本把模型推到设备 Downloads，通过系统文档选择器导入，显式选择模型并等待服务就绪。随后通过独立 IPC 示例完成授权，验证健康、模型清单、文本生成和图片生成。安装保留应用数据，不允许版本降级。会话强制启动所选变体，避免操作其他已安装的变体。

从仓库根目录运行，将模型路径和设备序列号换成实际值：

```bash
GEMMA_MODEL_PATH="/path/to/chosen-model.litertlm" \
ANDROID_UDID="device-serial" ./scripts/test-android-appium.sh
```

排查混淆时，为同一命令加 `--e2e`，使用保留 release 压缩、以 debug 密钥签名的变体。`--debug`、`--release` 和 `--alpha` 可显式选择相应变体。`LLMD_ANDROID_E2E_SKIP_BUILD=1` 使用已安装的应用和示例 APK。`LLMD_ANDROID_E2E_IMPORT_ONLY=1` 检查导入、显式选择和服务就绪，跳过 IPC 生成。

如需直接给已安装的可调试 APK 预置模型，可用相同的模型路径和设备序列号运行 `./scripts/prepare-android-model.sh`。脚本默认把原文件名保留在 `com.storytellerf.llmd.debug` 的应用私有 `files/models` 目录。准备其他可调试变体时设置 `ANDROID_PACKAGE`。

### Android IPC 与后台验收

Android IPC 授权变化时，在设备或模拟器上手动验证：

- 未授权调用方收到 `authorization_required`，并可通过 `com.storytellerf.llmd.action.AUTHORIZE_CALLER` 打开授权 Activity。
- 批准后授权通过 DataStore 持久化，同一调用方可调用健康检查、模型列表和聊天 IPC 方法。

变更模型服务或后台行为时，在目标设备上检查相应场景。

- 验证模型服务时，检查缺失、空白和未知 ID、Off 状态下的有效 ID、Ready 状态下不匹配的 ID，以及断开后重新绑定时活动模型保持不变。确认引擎错误会返回给调用方，且模型和后端保持原选择。使用支持的模型分别检查文本、图片及带响应格式的请求。
- 验证后台行为时，检查等待通知权限时引擎尚未启动、权限状态与设置入口可用，以及后台空闲后的首个图片请求仍使用同一服务进程。记录系统内存压力和厂商后台回收的影响。夹具验证覆盖其指定设备与输入，图片准确性与其他设备上的后台稳定性需分别验证。

原始日志、设备标识、硬件规格及设备专属内存测量保留在仓库之外。完整 Android Lint 若报告 `MissingTvBanner` 或 `ImpliedTouchscreenHardware`，同时检查生成的 TV manifest，区分生成项和改动引入的问题。

## CLI 与 OpenAI API 集成测试

`cargo test --workspace --locked` 执行 `cli/tests/cli.rs` 中针对真实 CLI 二进制的集成测试。每个用例使用一个 supervisor，由其创建并独占管理 CLI 进程、空模型目录和日志。运行器持有回环控制连接，接收有类型的启动、CLI 退出和清理完成事件。测试作用域成功必须收到清理成功确认，并核实 supervisor 的退出状态。命令与就绪等待均限时 30 秒；HTTP 调用也设置连接和请求超时。服务器用例绑定回环端口零，再从启动日志读取分配的端口。

正常结束作用域时半关闭连接，让运行器仍能接收清理结果。panic 或运行器终止会关闭连接，触发相同的清理责任：停止并回收 CLI，再删除其文件。`Drop` 提供后备清理，但不能将清理失败变为作用域通过。supervisor 使用独立终端进程组，避免 Ctrl-C 中断清理。强制终止 supervisor 可能阻止清理，但仍存活的运行器会检测到缺失的完成事件并失败。回归覆盖运行器取消、supervisor 终止和 Windows 文件删除失败。两个忽略的内部入口运行监督与取消夹具，不是真实模型检查。仅运行这些用例可使用 `cargo test -p llmd --locked --test cli`，或轻量兼容入口 `scripts/test-cli.sh`。不需要 curl、jq 或 Python。

`cli/tests/openai_api.rs` 中的真实模型检查默认忽略，普通 CI 会报告 ignored，不下载或调用模型。先启动 host 端点并导入模型。将示例模型 ID 换成实际导入的 ID 后运行：

```bash
LLMD_TEST_MODEL="gemma-4-E2B-it" LLMD_OPENAI_BASE_URL=http://127.0.0.1:11435 \
  cargo test -p llmd --locked --test openai_api -- --ignored
```

PowerShell 用户可先设置 `$env:LLMD_TEST_MODEL` 和 `$env:LLMD_OPENAI_BASE_URL`，再执行同一 Cargo 命令。`scripts/test-openai-api.sh` 是轻量兼容启动器；显式启用这些测试却未提供非空模型 ID 时会失败，不会报告通过。独立用例检查健康状态、模型清单、非空的非流式文本，以及严格生成恰好为 `{"value":"ok"}` 的 JSON（包括字符串枚举且无额外属性）。`LLMD_TEST_PROMPT` 可选地设置普通文本提示词。外部端点测试遵循环境代理设置，包括 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`；只有隔离的回环 CLI 夹具请求禁用代理。无需模型的回归通过全新子进程中的本地模拟代理验证此行为。每个请求超时为 180 秒。Rust 夹具在测试可执行文件内部串行执行生成请求，在发起每个 HTTP 请求前取得许可，避免本地排队时间消耗该超时。这同时适用于直接 Cargo 运行和 Shell 启动器，并保留独立的生成用例。无需模型的并发回归检查 HTTP 夹具的在途请求数量。该许可不协调其他测试进程或外部调用方。这些检查不覆盖流式响应、工具、多模态请求或 Android Binder IPC，也不启动或停止外部管理的端点。Android Appium 和桌面安装器测试保留现有的平台集成入口。

## 管理界面主题验证

在仓库根目录运行：

```bash
npm --prefix app ci
npm --prefix app run test:theme
```

主题测试需要 Node.js 22.12 或更新版本和本地 Chrome/Chromium，默认执行 `google-chrome`，可通过 `CHROME_BIN` 指定浏览器可执行文件。测试先构建生产资源，再通过私有 CDP 管道运行无头浏览器；回环 HTTP 服务、浏览器及临时配置目录由测试负责清理，不需要额外测试依赖。可选 `THEME_SCREENSHOT_DIR` 保存代表性页面截图。

测试以合成桌面 API 和 Android 桥接数据渲染 Status（包含系统设置入口）、Models、模型详情和 Logs，在 1100px 与 390px 宽度检查浅色/深色首开、运行中双向媒体切换、页面重新进入、交互控件 hover/focus、导入错误和模型清单错误/空状态。对可见普通文字与有效背景合成后计算对比度，要求至少 4.5:1；禁用控件不纳入该阈值。主题颜色不做过渡插值，避免切换过程中的文字和背景失配。状态点等语义图形保留原来的含义，不做整体反色。

独立的 Android Status 夹具分别覆盖未选模型时禁用、已选模型且 Off 时可用未勾选、Ready 时可用已勾选。可用开关通过键盘 Tab 获得真实焦点，在保留焦点时双向切换主题，检查选中状态、原生外观、有效背景、焦点轮廓及文字对比度；禁用态明确断言不可获得焦点，不以跳过代替覆盖。

浏览器媒体模拟不代表原生宿主覆盖。发布前应在可用的桌面 Tauri 和 Android WebView 环境中分别验证真实系统浅色→深色→浅色切换，首次打开、前后台恢复及重新进入页面，并确认原生设置入口与系统控件表现。仓库没有独立 Settings 页面，相关入口位于 Android Status 页。
