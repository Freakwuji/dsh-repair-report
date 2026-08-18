# DeepSeek Harness 桌面端故障分析报告

**日期**：2026-08-18
**应用**：DeepSeek Harness 桌面端（v0.1.0-rc.5 系列）
**安装位置**：`C:\Users\wujij\AppData\Local\Programs\DeepSeek Harness\`
**数据目录**：`C:\Users\wujij\AppData\Roaming\@deepseek-ai\dsh-desktop\` 与 `C:\Users\wujij\.dsh\`

---

## 一、故障现象

1. **界面卡死**：应用窗口打开后无法操作（渲染进程内存高达 400~550MB，疑似挂起）
2. **启动即静默退出**：杀掉卡死进程后，应用再也无法启动——进程在 8~15 秒内消失，**退出码 0、无崩溃转储、无事件日志、无 stderr 输出**（典型"主动退出"而非崩溃）

---

## 二、诊断时间线（关键证据链）

| 时间 | 事件 | 证据 |
|------|------|------|
| 08-17 19:42 | 首次安装正式版（exe + app.asar + host） | 文件时间戳 |
| 08-18 02:09 | 自动更新器从 OSS（rc 渠道）下载新安装包 | `%LOCALAPPDATA%\@deepseek-aidsh-desktop-updater\installer.exe`（217MB） |
| 08-18 02:12-02:18 | 自动更新安装完成（host、desktop-resources 更新） | 目录时间戳 |
| 08-18 10:08~11:47 | 用户正常使用；11:47 安装 qwen-mm-plugins 多模态插件（DeepSeek Vision） | `.dsh` 目录时间戳、`cordis.patch.yml` 生成 |
| **08-18 12:09** | **app.asar 被替换为 08-16 构建的开发版**（含 `.dev-desktop-build.json`、无 package.json、fingerprint `0ad693be…`） | asar 内部构建元数据、`app.asar.bak`（17日正式版）仍在 |
| 08-18 15:58 | 用户启动 → 界面卡死 | 渲染进程 10748（346MB）挂起 |
| 08-18 16:0x | 强制结束进程 → 之后所有启动均静默退出 | — |
| 08-18 16:15 | **恢复 app.asar.bak → app.asar**（回退到 12:09 前版本）→ 进程可启动但 UI 仍卡死 | 5 进程存活、后端 HTTP 200 |
| 08-18 16:22+ | 清空渲染缓存、跑 CLI 调试 → GUI 完全无法启动 | — |

---

## 三、根因分析（三层问题叠加）

### ① 版本层：app.asar 被替换为不兼容的开发版
12:09 的 asar 是 **08-16 14:32 构建的开发版**（含 `.dev-desktop-build.json`），与正式版 exe 不匹配（正式版 asar 含 package.json、node_modules 完整结构）。替换来源最可能是**应用内"主程序热更新"流程从 OSS 拉错了构建**。

### ② 网络层：qwen-mm-plugins 依赖 GitHub 克隆
`cordis.patch.yml`（DeepSeek Vision 安装生成）配置了 3 个 MCP 服务（qwen-mm-plugins core/api/video-memory），启动时经 `uvx` 从 `github.com/QwenLM/Qwen-MM-Plugins` 克隆安装。**当前网络无法连接 GitHub**：
```
fatal: fetch-pack: invalid index-pack output
× Failed to connect to 'https://github.com/QwenLM/Qwen-MM-Plugins.git/'
```
→ 应用启动时 MCP 初始化阻塞（卡死）/失败（退出）。

### ③ 状态层：强制终止与 CLI 调试造成的状态破坏
- 强杀进程 → 渲染缓存（Local Storage/Session Storage）写入不一致
- 调试期间多次运行 CLI（`bin.js web`）→ **profiles/web/node_modules/.pnpm store 被 pnpm 清空**（仅剩 lock.yaml），`@deepseek-ai/*` 作用域包从 profile 目录消失

---

## 四、已完成的回退操作（数据全部保留）

| 项目 | 操作 | 状态 |
|------|------|------|
| app.asar | 用 `app.asar.bak`（17日正式版 = 12:09 前版本）恢复 | ✅ 已完成 |
| cordis.patch.yml | 从 `.bak` 恢复（qwen-mm-plugins 配置还原） | ✅ 已完成 |
| 对话日志 | `~/.dsh/sessions/`（3 个会话：My World Fictions 等）**全程未动** | ✅ 完好 |
| 用户配置 | `~/.dsh/settings.yaml`、`.credentials.yaml`、`profiles/web/package.json` 等**全程未动** | ✅ 完好 |
| 渲染缓存 | 已删除且无法恢复（仅 UI 临时状态，不含对话数据） | ⚠️ 已丢失 |
| profile node_modules | `.pnpm` store 被 CLI 清空，`@deepseek-ai/*` 缺失（bundle 可能从 host 解析，host 200 个包完整） | ⚠️ 部分破坏 |
| uv git 缓存 | 已删除（网络恢复后会自动重建） | ⚠️ 已删除 |

**安装目录 resources 当前状态**：`app.asar`（正式版）+ `app.asar.bak`（原始备份）均在，坏版 dev asar 已删除。

---

## 五、遗留问题与建议

**当前状态**：GUI 启动仍失败（启动即静默退出）。CLI 模式（`bin.js web`）服务可正常响应 HTTP，说明 exe/host/后端代码本身完好。

**最可能的剩余阻塞点**（按概率排序）：
1. **GitHub 网络不通** → qwen-mm-plugins MCP 初始化失败阻塞 GUI 启动流程
2. **profile journal/恢复状态**：GUI 主进程启动时执行 `initializePluginOperations`，若插件操作日志处于 `recovery-failed` 状态则阻塞启动（`blocksNormalPluginStartup` 机制）
3. profile node_modules 不完整

**建议方案**：
1. **配置代理后再启动**（若你有可用代理）：GitHub 可达后 qwen-mm-plugins 可正常安装，这是最贴合原使用场景的修复
2. **若不需要多模态插件**：临时清空 `C:\Users\wujij\.dsh\profiles\web\cordis.patch.yml`（已备份为 `.bak`），再启动应用
3. **终极方案**：用更新器缓存的安装包重装（`%LOCALAPPDATA%\@deepseek-aidsh-desktop-updater\installer.exe`，217MB，02:18 安装的同版本），重装后应用与数据保持一致；若仍失败，卸载后全新安装
4. 官方 rc 渠道预览版迭代快，可关注 [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions) 反馈该 asar 热更新问题

---

## 六、附录：关键文件位置

| 文件/目录 | 路径 |
|-----------|------|
| 安装目录 | `C:\Users\wujij\AppData\Local\Programs\DeepSeek Harness\` |
| 应用数据 | `C:\Users\wujij\AppData\Roaming\@deepseek-ai\dsh-desktop\` |
| DSH 主目录（对话/配置） | `C:\Users\wujij\.dsh\` |
| 对话会话 | `C:\Users\wujij\.dsh\sessions\` |
| 插件配置（MCP） | `C:\Users\wujij\.dsh\profiles\web\cordis.patch.yml`（备份 `.bak`） |
| profile 依赖 | `C:\Users\wujij\.dsh\profiles\web\node_modules\` |
| host 后端代码 | 安装目录 `resources\host\node_modules\@deepseek-ai\` |
| 更新器缓存 | `%LOCALAPPDATA%\@deepseek-aidsh-desktop-updater\installer.exe` |
| 插件操作日志（journal，若存在） | `%APPDATA%\@deepseek-ai\dsh-desktop\plugin-center\journal` |
