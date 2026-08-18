# DSH 会话日志总结：检查已安装插件列表

**会话 ID**：`session-1b2adfbd-6b09-4a7f-96af-c477f0f561a4`
**工作目录**：`D:\My World\Study\Program Practise`
**标题来源**：首条消息"你好，你能检查目前自己安装的插件吗"→ 自动定题"检查已安装插件列表"
**时间跨度**：2026-08-18 上午 ~ 下午（含上午 11:12 Studio 启动、重启、界面调试）
**消息数量**：411 条（用户 20+ 条真实发言，其余为助手多轮工具调用与系统注入）
**状态**：会话日志位于 `~/.dsh/sessions/--D-My~0020World-Study-Program~0020Practise--/session-1b2adfbd-.../session.jsonl.zstd`

---

## 一、会话主线（分阶段）

### 阶段 1：检查已安装插件（对话开头）
- 用户要求检查当前安装的插件
- 结论：**无任何自定义插件**。运行时为官方 `dsh-base` + `dsh-web-app` 标准组合；node_modules 含约 190 个官方 @deepseek-ai 包；30+ 工具、60 个服务全部在线；无自定义 agent preset

### 阶段 2：插件生态调研（子代理 + 网页搜索）
- 用户要求推荐插件并明确两大方向：**① 桌面端启动（替代浏览器）② 图片识别增强**
- 调研覆盖：官方仓库 README/docs/examples、npm registry、4 个 awesome 列表（Dominic789654 中英、fendouai、libukai、walkinglabs）、14 个社区插件逐一核验
- 桌面端候选：DeepSeek Harness Studio（赋范空间，功能最全）、xiincs（Tauri 轻量）、Links2008、csyyywy（版本可锁）
- 视觉候选：dsh-vision-complete（Yts1919，功能最全）、oil-oil/dsh-vision（替换 adapter）、dsh-tool-vision（本地优先）

### 阶段 3：安装执行（用户选定方案）
| 安装项 | 来源 | 结果 |
|---|---|---|
| **DeepSeek Harness Studio**（rc.8 桌面端） | fufankeji GitHub Releases | ✅ 207MB 安装包下载，静默安装成功，桌面快捷方式 |
| **dsh-vision-complete**（视觉插件） | Yts1919 GitHub | ✅ vision-multimodal 技能 + 3 个 MCP server（qwen-mm-plugins core/api/video-memory）+ 截图直读工具 |
| **@linxin666/dsh-web-ui-all** 0.1.20 | npm | ✅ 皮肤/看板/Git图/宠物/底部统计栏/远程UI |
| **dsh-better-sidebar** | github:omdsh-dev | ✅ 工作台式侧边栏（文件/终端/Git） |
| **dsh-notification** | github:omdsh-dev | ✅ 回合完成桌面通知 |
| **superpowers-dsh** | npm | ✅ 14 个工程技能包（TDD/调试/规划） |
| **@fufan/dsh-plugin-llm-wiki** | Studio 应用中心自动安装 | ✅ 附带装入 |

### 阶段 4：环境配置
- **git 加入用户级 PATH**（`D:\Program Files\Software Download\Git\cmd`；gh 本已在 PATH，未登录）
- **视觉功能配置**：用户提供阿里云 key（百炼/千问）→ `setx DASHSCOPE_API_KEY` 持久化 → **端到端实测通过**（测试图文字识别成功，179 个千问模型可用，含 qwen-vl-max/OCR/ASR）→ 另写入 `~/.qwen-mm-plugins/config`（双保险）

### 阶段 5：重启后检查与排障
- Studio 进程 47084 运行（端口 5991→4072→9337 变化），宿主组合 587 行完整，boot 表服务 54 个 client bundle
- **关键故障**：MCP server 拉不起来 → 根因是**宿主进程环境缺少 git**（Explorer 缓存旧环境，PATH 未传播到 Studio 进程树，uvx 需要 git 从 GitHub 构建）→ 重启资源管理器刷新环境变量解决
- 客户端 bundle 需 F5/Ctrl+R 刷新加载

### 阶段 6：界面精简（用户多次要求）
1. **移除"赋范空间出品"水印** → 修改 `desktop-customization/lib/client.js`（BrandBadge 禁用，备份 `.bak`）
2. **卸载 web-ui-all 全家桶**（任务管理按钮、鲸鱼娘、底部统计栏全消失）→ **后来用户要求全部挪回**（皮肤/看板/Git图/远程UI/宠物/统计栏全恢复，bundles 回到 7 个）
3. **右上角"两个图形与窗口按钮重叠"问题**——长调试：
   - 排除插件按钮 → 壁纸透过半透明按钮区假象（切换 official 主题）→ 用户确认仍存在
   - **根因**：Studio 窗口 `titleBarStyle: "hidden"` + 全透明 `titleBarOverlay`，系统按钮与页面残留图形叠在同一区域
   - **根治**：解包 app.asar 改窗口配置为标准原生标题栏（`frame: true`、无 overlay），重新打包替换，备份 `app.asar.bak` → ✅ 用户确认解决
4. **背景切回 whale-maid 壁纸**（appearance.json，备份 `.bak2`）
5. **右侧"文件/变更"面板透出壁纸**——多轮调试：
   - 错误用编译随机类名（`.YElu8a_panel`）→ 修正为稳定 data 属性（`[data-aionui-explorer-col]`/`[data-aionui-preview-col]`）
   - 红色诊断法验证选择器命中范围
   - 最终方案：面板透明 + **左侧栏同款遮罩配方**（`--dsw-specific-sidebar-fill` 72% 半透明深色），壁纸隐约透出且白色文字清晰，亮度与左侧一致 ✅
6. **面板收缩按钮**：注入 `»`（展开时=收起）/`«`（收缩时=展开）动态方向符号按钮，行为与原生折叠按钮一致 ✅

### 阶段 7：远程访问咨询（暂未实施）
- 手机远程访问（需求①）：`dsh-remote-web-ui` 的 Cloudflare 隧道方案，已写入 `settings.yaml`（autoTunnel: true），手机扫码配对 + 移动端界面 `/m`
- dsh-ssh（需求②，agent 操作服务器）：介绍六大能力（ssh_exec/upload/download/tunnel/cluster/list），用户表示**暂时不用**，未配置

### 阶段 8：收尾
- 用户阅读工作区故障分析报告（本会话下午发生卡死与回退的关联背景）

---

## 二、最终成果状态（会话结束时）

**Bundles（7 个）**：
```
@deepseek-ai/dsh-base        （官方）
@deepseek-ai/dsh-web-app     （官方）
dsh-notification             （桌面通知）
dsh-better-sidebar           （工作台式侧边栏）
superpowers-dsh              （工程技能包）
@fufan/dsh-plugin-llm-wiki   （Studio 应用中心附带）
@linxin666/dsh-web-ui-all    （界面全家桶：皮肤/看板/Git图/宠物/统计栏/远程UI）
```

**视觉能力**：qwen-vl-max 看图/OCR（qwen3.5-ocr）/语音转写（qwen-audio）全可用；API Key 双保险（用户级环境变量 + `~/.qwen-mm-plugins/config`）；截图直读工具就绪

**桌面端**：DeepSeek Harness Studio rc.8 日常使用；标准原生标题栏；whale-maid 壁纸；水印已移除；右侧面板壁纸透出

**环境**：git/gh 已入 PATH（gh 未登录）；DASHSCOPE_API_KEY 已持久化

---

## 三、修改的文件与备份（全部在位）

| 文件 | 修改内容 | 备份 |
|---|---|---|
| `AppData\Local\Programs\DeepSeek Harness\resources\app.asar` | 窗口改标准原生标题栏 | `app.asar.bak` |
| `...\resources\desktop-resources\...\desktop-customization\lib\client.js` | 水印移除 + 面板透明 + 收缩按钮 | `client.js.bak`、`client.js.bak3` |
| `%APPDATA%\@deepseek-ai\dsh-desktop\appearance.json` | whale-maid 主题 | `appearance.json.bak2` |
| `~/.dsh/settings.yaml` | remote-web-ui autoTunnel | （改动持续） |
| `~/.dsh/profiles/web/package.json` | bundles 7 个 | `package.json.bak` |
| 用户环境变量 | DASHSCOPE_API_KEY、Git\cmd PATH | — |

> ⚠️ 注意：`app.asar` / `client.js` 的修改在 **Studio 升级后可能被覆盖**，届时需重做。

---

## 四、技术要点与教训

1. **pnpm 11 安全策略**：安装含原生模块（node-pty/ssh2/cloudflared）的插件需在 `pnpm-workspace.yaml` 配置 allowBuilds 授权
2. **GitHub 网络不稳**：下载大文件用 curl 重试循环 + 校验大小；clone 失败改用 zip（codeload）方式
3. **Windows 环境变量传播**：Explorer 缓存旧环境 → 新启动的 Studio 进程继承不到新 PATH → **重启资源管理器**后新进程才拿到
4. **MCP server 懒启动**：首次调用才拉起，日志难找；uvx 从 GitHub 构建需要 git 在 PATH
5. **Electron 调试**：PrintWindow 抓不到 DWM 绘制的系统按钮，需真实屏幕捕获；F5 无绑定刷新，用 Ctrl+R
6. **CSS 注入调试**：编译随机类名不可靠 → 用稳定 data 属性；红色诊断法（刷红+抓屏）可精确定位选择器命中
7. **视觉模型局限**：对小白图标识别不稳定，配合像素/ASCII 分析交叉验证
8. **v-model 门控**：会话历史含图片时纯文本模型会被拒（DeepSeek adapter 不支持 image content）
