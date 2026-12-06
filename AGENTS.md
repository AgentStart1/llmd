# AGENTS.md

## 验证

交付代码改动前，按[常用验证](DEVELOPMENT.md#常用验证)选择静态检查和测试。Android 模型导入走 [Appium 端到端测试](DEVELOPMENT.md#android-appium-端到端测试)，IPC 授权变化还须在设备或模拟器上完成[手动验收](DEVELOPMENT.md#android-ipc-与后台验收)。IPC 授权路径不引入 `SharedPreferences` 或 `runBlocking`。交付前运行 `git diff --check`。

## 生成的 Android 文件

维护位置和生成步骤见 [Android 构建与源码归属](DEVELOPMENT.md#构建与源码归属)。

即使改动有意包含 `app/src-tauri/gen/android` 下生成的 Android 源码和资源，它们仍可能被 `.gitignore` 忽略。添加这类文件时，使用以下命令核实：

```bash
git status --short --untracked-files=all
```

只有确实需要纳入改动的具体生成文件，才使用 `git add -f <path>`。
