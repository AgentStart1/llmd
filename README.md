# llmd

`llmd` 通过 OpenAI 兼容 API 提供本地 LiteRT-LM 模型服务。

## 平台策略

- 桌面端：Tauri v2 应用，通过 `litertlm-rs` 绑定调用原生 LiteRT-LM C API。
- 终端：Rust CLI/TUI，使用相同的原生绑定。
- Android：Tauri 移动端 UI，使用原生 LiteRT-LM Android 推理。Android 使用官方 Kotlin SDK，不使用桌面端的 C API 绑定。

没有默认模型，也不会回退到其他模型。模型列表只包含已导入本地、非空的 `.litertlm` 文件。请求必须给出精确模型 ID（不含扩展名的文件名）；缺失或未知 ID 会失败，不会改选其他模型。

## CLI

构建 CLI 所需的 Rust、libclang 和支持的平台见[开发环境](DEVELOPMENT.md#开发环境)。启动本地 API 服务器：

```bash
cargo run -p llmd -- serve --port 11435
```

服务器默认在 `127.0.0.1:11435` 监听，使用 CPU 推理。`serve --pool-size` 设置并发请求上限。

列出本地模型：

```bash
cargo run -p llmd -- models
```

执行一次提示词请求。将示例中的模型 ID 换成模型列表中的实际 ID。

```bash
cargo run -p llmd -- chat --model "gemma-4-E2B-it" "Hello"
```

打开终端 UI：

```bash
cargo run -p llmd -- tui
```

## HTTP API

启动本地服务器后可检查健康状态。调用聊天接口时，请使用本地模型列表中的 ID。

```bash
curl http://127.0.0.1:11435/health
```

```bash
curl http://127.0.0.1:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma-4-E2B-it",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

`response_format` 接受 OpenAI Chat Completions 的 `json_object` 和 `json_schema` 对象。桌面端和 Android 提供方将 schema 传给 LiteRT-LM 原生约束解码器。`json_object` 使用对象 schema；`json_schema` 传入用户提供的 schema。token 限制仍可能截断输出。不支持的 schema 会产生后端错误。

```json
{
  "response_format": {"type": "json_object"}
}
```

## 桌面端

从源码运行桌面应用前，先安装[开发环境](DEVELOPMENT.md#开发环境)中的桌面依赖。

```bash
cd app
npm ci
npm run tauri dev
```

桌面应用包含 Status、Models 和 Logs 页面。管理界面默认跟随系统或 WebView 宿主的明暗主题，运行时切换和重新进入页面均会更新，无需重启。在 Models 输入本地 `.litertlm` 文件路径即可导入，也可明确输入 `gemma-4-E2B-it` 下载该模型（支持 `HF_TOKEN`）。文件保存在操作系统本地数据目录的 `llmd/models` 下。设置 `LLMD_MODEL_DIR` 可改用其他目录，包括已有模型目录。旧 rlitert-lm 下载文件不会自动移动或删除，可按文件路径导入。导入绝不覆盖已有模型。

## Android

Android 应用使用共享 Tauri UI 和原生 LiteRT-LM Kotlin SDK。其他 Android 应用通过[获授权的 Binder IPC](docs/android-tauri-ipc-api.md)访问模型服务，设备端没有 HTTP 入口。

在 Models 页面选择本地模型文件导入。选择已导入模型会打开详情页，可从应用私有存储删除文件。导入、打开应用、检查健康状态及绑定 IPC 都不会加载模型。在 Status 选择已导入模型并开启 **Keep model service on**，等到 **Ready** 再调用。前台服务在客户端断开后仍保持该精确模型已加载；关闭开关会取消请求并释放模型。更换模型或模型文件前先停止服务。进程终止后状态回到 Off，不会静默重启模型。

Android 13 及以上版本开启服务时，请允许通知权限，使持续状态和停止操作可见。Status 会显示通知是否获准。若设备限制后台应用，打开 **System background settings**，允许 LLMD 后台运行。部分厂商还要求在最近任务中打开 LLMD 卡片菜单，选择 **Lock app** 或等效保护选项。这些系统设置与模型服务开关相互独立。

下载明确选定的模型，例如具备完整视觉能力的 Gemma 4 E4B 文件：

```bash
GEMMA_REPO_ID=litert-community/gemma-4-E4B-it-litert-lm \
GEMMA_MODEL_FILE=gemma-4-E4B-it.litertlm scripts/download-gemma-model.sh
```

脚本默认下载到 `models/gemma`，该目录中的 `.litertlm` 文件由 Git 忽略。

Android 构建、ADB 预置模型和 Appium 测试见 [Android 开发与验证](DEVELOPMENT.md#android-开发与验证)。

## 开发与测试

开发环境、工作区结构和验证命令见[开发指南](DEVELOPMENT.md)。已启动本地服务器并导入模型后，可运行[真实模型 API 验证](DEVELOPMENT.md#cli-与-openai-api-集成测试)。
