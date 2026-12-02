# agy-capsule

**中文** | [English](./README.en.md)

agy-capsule 是 Antigravity 桌面 App 插件。在输入框底栏查看会话上下文、模型额度和请求状态，悬停展开明细，点击固定面板。在插件侧栏调整显示选项并查看用量。

本 Fork 保留上游 [Lumidarin/agy-capsule](https://github.com/Lumidarin/agy-capsule) 的插件结构，并支持在多个可见的 Split 分屏输入框中同时显示胶囊。各窗格按所属会话取数，隐藏的窗格会解除挂载。

使用 Antigravity IDE 编辑器时，从 Open VSX 安装 `agy-capsule-ide`。IDE 和桌面 App 使用独立的安装入口。 [IDE 安装与功能](./ide/README.md) · [版本差异](./docs/ide-preview.md)

![Antigravity 底栏胶囊与详情面板](assets/readme/hero.gif)

## 安装

下载或克隆本仓库，在仓库根目录运行当前平台的安装脚本。脚本把 `agy-capsule/` 安装到用户的插件目录。首次安装后，在 Antigravity 的 Plugins 面板启用 agy-capsule。

| 平台 | 安装命令 | 启动与排查 |
| --- | --- | --- |
| Windows | `install.bat` | [Windows 安装指南](./docs/windows-install.md#中文) |
| macOS | `sh install.sh` | [macOS 安装指南](./docs/macos-install.md#中文) |
| Linux | `sh install.sh` | [Linux 安装指南](./docs/linux-install.md#中文) |

侧栏统计可在普通启动中使用。底栏胶囊需要从带 `--remote-debugging-port=0` 的入口启动 Antigravity。该参数打开本机调试端口，供插件连接桌面窗口。同一台机器上的其他程序也能访问该端口，只在可信环境使用。

## 使用与设置

在对话顶部选择 **… → Extensions → agy-capsule**，可打开统计、设置和模型页面。

- **上下文与生成**显示上下文占用、缓存状态、最近请求耗时和速度。可以另外开启缓存命中率和整轮统计。
- **额度**显示可用额度池的 5 小时和每周剩余额度及重置时间。宿主确认采用 Vertex AI 按量计费且未返回套餐额度时，隐藏额度胶囊。
- **请求提醒**在错误或首字等待达到阈值时显示详情。两者同时触发时优先显示错误。 [首字等待说明](./docs/first-token-wait.md)
- **模型选项**支持恢复原生按钮，或用插件的选择器显示自定义模型列表、思考强度菜单和可选滑条。
- **用量统计**可按日、周、月查看本机 token 活动及模型分布。需要在设置中开启。用量包含缓存读取，和额度及账单采用不同口径。

子 Agent 的指标只取该执行记录，模型选择为只读。可单独开启侧边对话胶囊。云端项目可显示可读取的底栏指标，并沿用本地侧栏设置。

## 数据与更新

桌面版通过 Antigravity Sidecar SDK 提供侧栏，通过 Chrome DevTools Protocol 向底栏渲染胶囊。Node.js 模块以只读方式查询本机对话 SQLite 数据，按需计算使用量并在内存中缓存结果。已删除的对话会从后续统计中移除。生成速度以本次请求的总输出除以首 token 等待与流式输出耗时之和。缓存超时提示使用本地计时估算。

设置保存在 `~/.gemini/config/agy-capsule/settings.json`，Windows 位于 `%USERPROFILE%\.gemini\config\agy-capsule\settings.json`。升级和卸载保留设置，缺失的配置字段使用默认值。

侧栏的一键更新检查上游 Lumidarin 的发布，可能将插件切换为上游构建。要继续使用本 Fork，从本仓库获取目标版本，运行 `sh update.sh` 或 `update.bat`。卸载时使用同平台的 `uninstall.sh` 或 `uninstall.bat`。

## 开发测试

在仓库根目录使用支持 `node:sqlite` 的 Node.js 运行：

```sh
node --test "test/*.test.mjs"
python3 scripts/package-ide.py --list
```

准备 Playwright 和 Chromium 后，运行 `node test/browser-regressions.mjs` 检查底栏和侧栏交互。IDE 的 VSIX 打包使用 `python3 scripts/package-ide.py`，需要 pnpm。 [贡献指南](./CONTRIBUTING.md#中文)

## 声明

1. **参考 @z21100644 ([PR #1](https://github.com/Lumidarin/agy-capsule/pull/1))**：感谢提供的多语言、部分面板视觉、点击固定面板、当前模型高亮、生成指标与速度动效、统一的 `K` / `M` token 数值格式、Cache 与配额悬浮说明、上下文过载提醒、请求错误分类，以及隐藏不存在的配额窗口等思路。工程上也参考了其样式隔离、SQLite 读取缓存、CDP 增量推送、安装维护和 Sidecar 自动重载，并按本项目结构重新实现。未引入七类上下文估算与附件扫描。本版另行设计了设置语言与显示语言分离、独立外观控制、请求失败胶囊、新底栏的折叠优先级、本轮统计及 Sidebar 交互。
2. **参考 @Krwaby123 ([PR #2](https://github.com/Lumidarin/agy-capsule/pull/2))**：感谢报告网页翻译插件导致的配额面板溢出，并提出统一列对齐、让列宽适应长译文的修复思路。本版采用了不同的跨分组网格实现，并将百分比和倒计时标记为不翻译（可通过设置改为中文）。
3. **参考 [antigravity-Codex-Claude-effort-slider](https://github.com/LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider)**：感谢提供从 Antigravity 模型按钮的 React 组件树读取宿主模型选项并一次提交模型与档位的思路。本版通过 CDP 渲染器重新实现，适配 Antigravity 2.33 与新对话页面，并补充了悬停二级强度菜单、强度继承与自定义模型列表等交互。
   可选的思考强度滑条经原作者许可移植了原版的星尘、点阵和滑块动效；模型切换仍用本项目的接口。见[第三方许可](agy-capsule/THIRD-PARTY-NOTICES.md)。
4. **参考 [wycocoyu/agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard)（MIT）**：用量统计的每日 / 每周活动图和按模型统计用量的思路来自该项目的用量窗口，并按本项目结构重新实现：直接读取本机对话数据库，不调用本地接口，也不另存账本。

## License

[MIT](./LICENSE)
