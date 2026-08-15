# CLAUDE.md — OCR 段落合并工具

## 项目简介

这是一个运行在浏览器中的 OCR 段落自动合并工具。用于修复 PDF OCR 扫描导致的段落跨页拆分问题。

## 项目文档路径

| 文档 | 路径 | 说明 |
|------|------|------|
| 需求规格 | [docs/requirements.md](docs/requirements.md) | 功能与非功能需求定义 |
| 技术规格 | [docs/tech-spec.md](docs/tech-spec.md) | 架构、模块、数据流 |
| 设计规范 | [docs/design-spec.md](docs/design-spec.md) | 配色、排版、组件、布局 |
| 执行步骤 | [docs/execution-steps.md](docs/execution-steps.md) | 分阶段任务清单与进度 |
| 开发日志 | [devlog/](devlog/) | 每日开发记录（按日期命名） |

## 工作指引

### 开发原则

1. **一次只做一个阶段** — 完成当前阶段的所有任务并验证通过后，再进入下一阶段
2. **先界面后逻辑** — 先把 UI 做好看，再写业务代码
3. **先简单后复杂** — MD 格式先做，DOCX 后做
4. **每次会话结束时更新 devlog** — 记录完成事项和下一步计划

### 代码风格

- 所有代码写在一个 `paragraph-merger.html` 文件中（HTML + CSS + JS）
- 使用语义化变量命名（`camelCase`）
- 关键函数添加 JSDoc 注释
- CSS 使用 CSS 变量管理配色

### 外部依赖

- JSZip CDN：`https://unpkg.com/jszip@3.10.1/dist/jszip.min.js`

### 关键约束

- 不支持旧版 `.doc` 格式（二进制格式，浏览器无法解析）
- 文件大小上限 50MB
- 仅支持单文件处理

## 启动方式

双击 `paragraph-merger.html` 在浏览器中打开即可使用。
