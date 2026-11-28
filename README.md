[README.md](https://github.com/user-attachments/files/35549730/README.md)
# 炼金室（开发版）

> 本地运行的 AI 文档处理桌面应用：把文档、会议记录、学习笔记和零散材料，整理成可预览、可修改、可导出的成稿。

- 主流程：定义任务 → 解析材料 → 分析/生成 → 预览修改 → 导出
- 桌面端：Electron，主进程负责模型请求、文件解析桥接和导出
- 数据本地优先：任务、Skill、模板、设置存在本机；生成会把本次上下文发送给你配置的模型服务。GitHub 导入和 OCR 首次下载资源也需要网络

## 目录

- [功能概览](#功能概览)
- [优先级与生成规则](#优先级与生成规则)
- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [模型配置](#模型配置)
- [材料与限制](#材料与限制)
- [结果与导出](#结果与导出)
- [Skill 包](#skill-包)
- [数据存储](#数据存储)
- [项目结构](#项目结构)
- [开发说明](#开发说明)
- [安全设计](#安全设计)
- [已知限制](#已知限制)
- [常见问题](#常见问题)

## 功能概览

- **工作台**：填写身份、一个或多个创作目的、补充信息；添加材料；启停 Skill；选择内容程度、图形表达和翻译方向。任务记录里的输出格式由模板或历史恢复带入，实际导出格式在导出对话框中选择。
- **材料解析**：PDF、DOCX、图片 OCR、纯文本/Markdown/CSV/JSON/HTML/日志；解析完成后才参与生成。
- **Skill 中心**：查看、启用、停用 Skill；支持本机 `SKILL.md` / 文件夹导入，以及 GitHub 公开仓库导入。仓库内的 `skills/` 提供可直接导入的 Skill 包（6 个内置 + 5 个示例）。
- **分析与生成**：可以先分析再生成，也可以直接生成；生成中可基于成稿继续修改；失败时保留草稿或上一次成稿。
- **结果预览**：板块折叠；正文支持段落、列表、流程图、问题树、表格、数据条、指标卡、状态链、提示框等块；图形随文展示。
- **导出**：HTML、Markdown、Word（`.docx`）、PDF；工作台直接导出；独立排版页支持分页、模板、批量导出和图表。
- **全局文档**：跨任务的长期约定，优先级高于任务选择；覆盖语言或图形时必须能引用原文。
- **历史与模板**：任务历史、内置模板、自定义模板、从历史恢复材料与设置。

## 优先级与生成规则

```text
全局文档
  > 任务选择（身份、目的、补充信息、术语、翻译、输出格式）
    > 启用的 Skill
      > 材料 / 旧稿（只作为事实数据）
```

- 全局文档作为 `system` 消息注入；任务 JSON 作为 `user` 消息，不会被全局文档替换。
- 要确定交付语言或图形开关，请在全局文档独占一行填写「交付语言：日文」或「图形表达：关闭」。程序只覆盖该字段并在结果里显示条款。全局文档存在互相矛盾的条款时，程序不会为该字段选择一个值。其他自由文本规则由模型按优先级理解。
- 第一个创作目的主导正文，其余相容选项补充；只有任务中启用的 Skill 会进入请求。Skill 提供方法，必须遵循全局约定、任务目的和材料事实。
- 材料中的事实、数字、日期不得编造；材料冲突时按用户指定优先级处理，未指定则并列保留双方说法，并写入待确认信息。
- `outputFormats` 只影响交付格式，不改变正文信息量；`translation` 只决定翻译方向。
- 支持交付语言：中文、英文、日文、韩文、法文、德文、西班牙文、俄文、葡萄牙文、意大利文、阿拉伯文。
- 图形关闭时，表格、数据条、指标卡、状态链等会转写为文字；当前生成结构不支持思维导图。

## 环境要求

| 项目 | 要求 |
|---|---|
| 操作系统 | 当前开发与验证环境为 Windows 10/11；核心代码基于 Electron，理论跨平台，仓库内启动脚本面向 Windows |
| Node.js | `>= 22.12.0`（Electron 45 的要求） |
| npm | 随 Node.js 安装 |
| 模型 | 任一受支持提供商的 API Key；只做本地分析时可以不配置 |

## 快速开始

在文件管理器中进入 `炼金室\开发版\source`，在终端执行：

```bash
npm ci
npm start
```

也可以双击上一级的 `启动炼金室.cmd`。首次运行时，Electron 会从其官方发布源下载本机运行程序。

两种启动方式使用同一份用户数据和全局文档。首次加载时，优先迁移项目目录中既有的 `global-document.md`，否则使用中性示例。应用启动后可从「设置 → 全局文档」编辑。

### 首次使用

1. 打开「设置 → 模型」，选择提供商，填写请求地址、模型和 API Key，保存。
2. 回到工作台，填写身份和创作目的，添加材料，等待解析完成。
3. 按需启用 Skill、填写补充信息或术语，选择内容程度、图形表达和翻译方向。
4. 点击「开始分析」检查思路，或直接生成。
5. 在结果页预览、继续修改、重新生成，或导出 HTML / Markdown / Word / PDF（导出时选择实际格式）。

## 模型配置

内置提供商：

| 提供商 | 默认请求地址 | 协议 |
|---|---|---|
| DeepSeek | `https://api.deepseek.com/v1` | OpenAI 兼容 |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | OpenAI 兼容 |
| Kimi | `https://api.moonshot.cn/v1` | OpenAI 兼容 |
| MiniMax | `https://api.minimax.chat/v1` | OpenAI 兼容 |
| Claude | `https://api.anthropic.com/v1` | Anthropic Messages |
| 自定义 | 自填 | OpenAI 兼容；主机为 `api.anthropic.com` 时走 Anthropic |

- 远程模型服务必须用 HTTPS。回环地址可使用 HTTP。地址可带非敏感查询参数。用户名、密码和页面锚点会被拒绝，请把密钥填在 API Key 字段。模型请求不跟随重定向。
- 自定义 OpenAI 兼容服务填到 `/v1` 层即可，应用会请求 `/chat/completions`；Anthropic 走 `/messages`。
- Anthropic 的推理选项使用 thinking 预算，OpenAI 兼容服务通过提示词表达推理程度。
- API Key 使用 Electron `safeStorage` 加密，保存在 `%APPDATA%\content-transform-desktop\content-transform-secrets.json`。API Key 按提供商和请求地址分别保存。旧版本的通用 Key 不会自动关联到新地址，升级后需重新填写一次。系统安全存储不可用时，密钥只用于本次运行。
- 可以通过「拉取模型」获取模型列表；接口不提供列表时，可以手动填写模型名。
- 未配置模型时，分析会使用本地规则结果；**生成必须配置可调用的模型**。

## 材料与限制

### 支持解析

| 类型 | 说明 |
|---|---|
| PDF | 读取文本层；扫描版 PDF 没有文本层时可能读不到内容，建议先转图片再 OCR |
| DOCX | 使用 mammoth 提取正文；旧版 `.doc` 不支持，请另存为 `.docx` |
| 图片 | PNG / JPG / JPEG / WEBP / BMP / TIF / TIFF，本地 OCR（`chi_sim+eng`） |
| 文本 | TXT / MD / Markdown / CSV / JSON / HTML / HTM / LOG |

### 暂不支持

- 音频和视频（MP3 / WAV / M4A / MP4 / WEBM / OGG）。文件选择器会显示这些类型，但添加后会提示需要语音转写服务。
- 旧版 `.doc` 文件，请先转换为 `.docx`。

### 长材料规则

- 单个上传文件最大 32 MB。文本解析上限为 30,000 字符，超出部分标为「已截断」。
- 分析上下文单份材料最多 8,000 字符，总量 24,000 字符。生成从已解析文本分批处理，累计超过 3,000 字符时使用约 3,000 字符的批次。
- 同一轮生成共享全局规则。批次失败会重试。材料缺失、解析截断或有批次未完成时，结果标记为部分完成，普通导出、修改和批量导出均停用。已有完整稿会保留。
- 继续修改的材料上下文最多约 120,000 字符，无法完整带入时会提示并保留原稿。分析和修改仍受模型上下文窗口限制。
- 材料被截断或缺失时，模型不得补造事实、数字、日期或结论。

## 结果与导出

### 结果结构

```json
{
  "language": "中文",
  "title": "标题",
  "summary": "一句话摘要",
  "sections": [
    { "title": "板块标题", "blocks": [] }
  ],
  "pending": ["需要用户确认的内容"]
}
```

可用内容块：`para`、`list`、`flow`、`tree`、`table`、`bars`、`metrics`、`states`、`callout`。不支持 `mind`（思维导图）。

### 导出方式

- **工作台导出**：HTML、Markdown、Word、PDF，使用系统保存对话框选择路径。
- **独立排版页**：分页、纸张/横向、版式模板、批量导出、图表转图片或表格、打印/PDF。生成完整结果后，在导出对话框里选择「排版与批量导出」。
- 排版页的模板和历史保存在 `%APPDATA%\content-transform-desktop\export-studio-store.json`。

## Skill 包

仓库内的 `skills/` 把 11 个 Skill 按 `SKILL.md` 整理成可直接导入的包：

- **6 个内置 Skill**：`skills/builtin/`，来自应用内置列表。
- **5 个示例 Skill**：`skills/examples/`，用于常见写作场景。
- 在 Skill 中心选择「从本机添加 Skill → 选择文件夹」：
  - 选择 `skills/`：导入全部 11 个；
  - 选择 `skills/examples/`：只导入 5 个示例；
  - 选择 `skills/builtin/`：只导入 6 个内置。
- 每个 Skill 一个文件夹，包含 `SKILL.md`；`manifest.json` 记录版本与清单。
- 导入后的规则默认停用，查看后可手动启用。规则保存在本机工作区；修改包内文件不会自动同步，需要重新导入。
- 详见 [skills/README.md](skills/README.md)。

导入后的优先级仍是：全局文档 > 任务选择 > Skill > 材料。

## 数据存储

| 数据 | 位置 |
|---|---|
| 任务历史 | `%APPDATA%\content-transform-desktop\workspace-tasks.v1.json`。首次读取时迁移既有的 `ct.tasks.v2` |
| Skill | localStorage `ct.skills.v1` |
| 模型配置（不含密钥） | localStorage `ct.modelConfig.v3` |
| 主题 | localStorage `ct.theme.v2` |
| 模板 | localStorage `ct.templates.v1`、`ct.quickTemplates.v1`、`ct.templateOverrides.v1`、`ct.templateDeleted.v1` |
| 全局文档缓存 | localStorage `ct.globaldoc.v1` |
| 全局文档文件 | `%APPDATA%\content-transform-desktop\global-document.md` |
| API Key | `%APPDATA%\content-transform-desktop\content-transform-secrets.json`（safeStorage 加密） |
| 排版页模板与历史 | `%APPDATA%\content-transform-desktop\export-studio-store.json` |

- 应用没有云端账号和中转服务器；材料、Skill 和全局文档会随模型请求发送到你配置的模型服务商。
- 迁移或备份前，建议备份整个 `%APPDATA%\content-transform-desktop`。密钥受系统账号保护，在其他电脑上可能需要重新填写。
- 全局文档上限为 200,000 字符。

## 项目结构

```text
开发版/
├─ PRD.md                     # 产品需求与验收场景
├─ 启动炼金室.cmd              # Windows 启动脚本
└─ source/
   ├─ backend/
   │  ├─ main.cjs             # Electron 主进程、窗口、IPC、全局文档、导出
   │  ├─ preload.cjs          # 工作台桌面桥接
   │  ├─ export-studio-preload.cjs
   │  ├─ model-api.cjs        # OpenAI 兼容 / Anthropic 适配器
   │  ├─ generation-policy.cjs # 全局文档优先级与覆盖校验
   │  ├─ persistence.cjs      # 本地存档和打印隔离
   │  ├─ global-document.example.md
   │  └─ export-writers.cjs   # Word / PDF 写入
   ├─ frontend/
   │  ├─ workspace/           # 主工作台（预构建前端 + generation.js）
   │  └─ export-studio/       # 独立排版页（HTML/CSS/JS）
   ├─ skills/                 # 可导入的 Skill 包（6 内置 + 5 示例）
   ├─ test/
   │  ├─ generation.test.cjs  # 上下文、优先级、适配器、图形降级测试
   │  └─ skills.test.cjs      # Skill 包清单与 frontmatter 校验
   ├─ package.json
   └─ README.md
```

## 开发说明

- **后端**：Node.js CommonJS（`.cjs`），入口 `backend/main.cjs`。
- **前端**：工作台是预构建产物，`frontend/workspace/index.html` 加载 `assets/index-*.js`；`assets/generation.js` 是独立 ESM 模块，被打包产物直接 `import`。修改提示词、上下文构造、材料分批和视觉归一化会直接影响工作台，但请保持它的导出函数签名不变。
- **不要重命名** `frontend/workspace/assets/` 下的带 hash 文件；`index.html` 按文件名引用，改名会导致资源 404。
- 工作台 UI 逻辑在打包产物内；当前仓库没有对应的 Vite/TSX 源码。修改 UI 需要重新构建，或谨慎修改打包产物。
- 独立排版页是未打包的普通脚本，可以直接修改 `frontend/export-studio/js/*.js`。
- 修改后端后需要重启应用；修改渲染进程资源后也建议重启应用。
- 运行测试：

```bash
npm test
```

- 当前测试覆盖：任务上下文序列化、材料限额与分批、全局文档 `system` 注入、覆盖引用校验、图形降级、OpenAI 兼容与 Anthropic 模拟请求，以及 Skill 包清单与 frontmatter 校验。
- 新增测试放在 `test/*.test.cjs`，使用 Node.js 内置的 `node:test`。

## 安全设计

- `contextIsolation: true`、`sandbox: true`、`nodeIntegration: false`。
- 工作台和排版页使用独立的 preload。主进程检查请求来自对应窗口的主框架，阻止外部页面导航和额外浏览器权限。
- 外部链接只允许 HTTPS，且主机必须是 `github.com`、`www.github.com` 或 `raw.githubusercontent.com`。
- 页面导航被限制在当前页面，新窗口请求一律拒绝。
- API Key 使用系统安全存储加密；安全存储不可用时不持久化。
- 材料在本地解析。模型请求包含适用的全局文档、任务选项、启用的 Skill 和相关材料。OCR 首次加载可能从 CDN 下载运行资源。导入的 Skill 作为提示词使用，应用不会执行其中的脚本。

## 已知限制

1. 部分模型、兼容服务或账户可能不支持当前推理选项。可以在模型设置中关闭推理后再试。
2. 当前提供 Windows 开发版运行方式，仓库未配置安装包构建。
3. 音视频和旧版 `.doc` 需要先转换。扫描版 PDF 需要先转为图片再 OCR。
4. 长材料按文本分批，业务主题归类由提示词引导。重新生成会重新处理本轮批次。
5. 长度、结构和当前设置会做程序校验。真实结果的事实覆盖、专业程度和主题归类取决于模型及材料。
6. 工作台使用预构建前端。当前目录缺少完整的 Vite 和 React 源码，无法从源码重建该工作台。
7. 排版页图表模式中的「自动」目前和「图表」行为一致。

## 常见问题

**Q：生成时提示“请先在设置中配置可调用的模型”。**

A：打开「设置 → 模型」，填写请求地址、模型和 API Key，保存后重试。分析可以在无模型时使用本地规则，但生成必须调用模型。

**Q：材料显示“已截断”。**

A：单文件超过约 3 万字符，或上下文预算不足。可以拆分材料、缩短材料，或减少同时添加的材料数量。

**Q：导出 Word 后列表或图表不对。**

A：Word 导出会把 `list` / `bullets` 写成列表项；排版页导出 Word 时会把图表转成图片。旧数据只有 `items` 而没有 `blocks` 时会回退为段落。

**Q：全局文档改了但生成没变化。**

A：确认已从「设置 → 全局文档」保存，然后发起新一轮生成。正在运行的生成继续使用启动该轮时的全局文档。需要稳定覆盖语言或图形时，请使用独立行格式。

**Q：应用打不开或白屏。**

A：确认 `npm ci` 已完成、Node.js 版本不低于 22.12；再检查是否有旧实例占用数据目录。删除 `%APPDATA%\content-transform-desktop` 会清空历史、密钥和设置，操作前务必先备份。

## 相关文档

- [PRD.md](../PRD.md) — 产品需求、业务规则与验收场景
- [全局文档示例](backend/global-document.example.md)
- [第三方组件许可说明](../THIRD-PARTY-NOTICES.md)
- [启动炼金室.cmd](../启动炼金室.cmd) — Windows 启动脚本
- [test/generation.test.cjs](test/generation.test.cjs) — 自动回归测试

## 许可

`package.json` 当前标记为 `UNLICENSED`。项目许可由维护者确定。第三方组件继续使用各自的许可。
