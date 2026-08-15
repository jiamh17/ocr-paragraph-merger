# 技术规格

## 架构概述

**类型：** 单文件浏览器应用（Single Page Application）

**运行环境：** 现代浏览器（Chrome 90+ / Edge 90+ / Firefox 90+）

**文件结构：** 单个 HTML 文件（`paragraph-merger.html`），内嵌 CSS 和 JavaScript

## 外部依赖

| 库名 | 版本 | 用途 | 加载方式 |
|------|------|------|----------|
| JSZip | 3.10+ | 读取/写入 .docx 文件（ZIP 压缩包操作） | CDN（unpkg） |

## 核心模块设计

### 1. 文件管理模块 (`FileManager`)

```
职责：文件选择、读取、格式校验
输入：用户选择的文件
输出：文件内容（ArrayBuffer） + 元信息（名称、大小、格式）
```

### 2. 段落合并引擎 (`ParagraphMerger`)

```
职责：段落分割、合并规则判断、段落合并、语种检测
输入：段落文本数组
输出：合并后的段落文本数组

关键函数：
- detectLanguage(text) → 'zh' | 'en'
- getMergeSeparator(lang) → '' | ' '
- looksLikeTitle(text, lang) → boolean
- shouldMerge(current, next, lang) → boolean
- mergeParagraphs(paragraphs, lang) → mergedParagraphs[]
```

#### 合并规则优先级

```
1. Markdown 标题/分隔线        → ✗ 不合并
2. 当前段末尾是终端标点         → ✗ 不合并
3. 当前段末尾是延续标点         → ✓ 必定合并（无视标题检查）
4. 末尾无标点 + 非标题模式      → ✓ 合并
```

#### 语种检测算法

```
1. 统计全文 CJK 统一表意文字（U+4E00–U+9FFF, U+3400–U+4DBF, U+F900–U+FAFF）
2. 统计拉丁字母（A-Z, a-z）
3. CJK 字符数 > 拉丁字母数 → 'zh'（中文）
4. 否则 → 'en'（英文）
5. 都没有 → 默认 'zh'
```

#### 英文标题模式

| 模式 | 正则/规则 | 示例 |
|------|----------|------|
| 章节序号 | `/^(Chapter\|Section\|Part\|Appendix)\s+[IVX\d]+/i` | `Chapter 1` |
| 学术标题 | 固定关键词列表 | `Introduction`, `Abstract`, `References` |
| 罗马序号 | `/^[IVX]+\.\s/` | `I.`, `IV.` |
| 全大写短行 | 字母 ≥3 且全部大写 | `ABSTRACT`, `RESULTS` |
| 通用序号 | 沿用现有数字/字母序号规则 | `1.`, `A.` |

### 3. DOCX 处理模块 (`DocxProcessor`)

```
职责：DOCX 解压、XML 解析、段落提取、XML 重建、打包
依赖：JSZip

关键函数：
- extractParagraphs(docxBuffer) → paragraphs[]
- rebuildDocx(paragraphs, originalBuffer) → newDocxBuffer
```

### 4. MD 处理模块 (`MdProcessor`)

```
职责：MD 文本段落分割、输出生成

关键函数：
- extractParagraphs(text) → paragraphs[]
- rebuildMd(paragraphs) → text
```

### 5. UI 模块 (`UIManager`)

```
职责：界面状态管理、进度条更新、按钮状态切换、错误提示

关键函数：
- updateProgress(percent, message)
- setState(state: 'idle' | 'selected' | 'processing' | 'done' | 'error')
- showError(message)
```

## 数据流

```
用户选择文件
    │
    ▼
FileReader 读取文件内容
    │
    ├─ .md → 文本字符串 → MD处理器
    │                          │
    └─ .docx → JSZip解压 → XML解析 → DOCX处理器
                                          │
                                          ▼
                                   段落数组
                                          │
                                          ▼
                                   语种检测 ← 新增
                                          │
                                          ▼
                             合并规则引擎（含语种参数）
                                          │
                                          ▼
                                   合并后段落数组
                                          │
                               ├─ .md → 按语种拼接 → Blob
                               └─ .docx → 重建XML → JSZip打包 → Blob
                                                              │
                                                              ▼
                                                         触发下载
```

## 代码改动清单（v1.1 英文支持）

| 改动类型 | 函数/位置 | 说明 |
|----------|----------|------|
| **新增** | `detectLanguage(text)` | 统计 CJK vs 拉丁字符比例，返回 `'zh'` 或 `'en'` |
| **新增** | `getMergeSeparator(lang)` | 中文返回 `''`，英文返回 `' '` |
| **修改** | `looksLikeTitle(text, lang)` | 增加 `lang` 参数；英文模式下启用专属标题模式 |
| **修改** | `shouldMerge(current, next, lang)` | 增加 `lang` 参数，透传给 `looksLikeTitle` |
| **修改** | `mergeParagraphs(paragraphs, lang)` | 增加 `lang` 参数；合并拼接时使用 `getMergeSeparator(lang)` |
| **修改** | `processMd(text)` | 处理前调用 `detectLanguage()`，沿链路传递 `lang` |
| **修改** | `processDocx(arrayBuffer)` | 提取段落后调用 `detectLanguage()`，沿链路传递 `lang` |

## DOCX XML 处理细节

### 命名空间

```
w:  http://schemas.openxmlformats.org/wordprocessingml/2006/main
r:  http://schemas.openxmlformats.org/officeDocument/2006/relationships
```

### 关键元素路径

```
word/document.xml → /w:document/w:body/w:p
```

### 段落合并操作

1. 遍历所有 `<w:p>` 元素
2. 判断当前 `<w:p>` 和下一个 `<w:p>` 是否需要合并
3. 如需合并：将下一个 `<w:p>` 的所有子 `<w:r>` 元素追加到当前 `<w:p>`
4. 删除下一个 `<w:p>`
5. 在 `<w:p>` 之间插入一个空格 `<w:r><w:t> </w:t></w:r>`（可选）

### 需要保留的其他 DOCX 文件

重新打包时必须包含原 docx 中的所有文件：
- `[Content_Types].xml`
- `_rels/.rels`
- `word/_rels/document.xml.rels`
- `word/document.xml`（修改后的）
- `word/styles.xml`
- 其他资源文件

## 性能考量

- 大文件（>10MB）使用 `requestIdleCallback` 或分块处理，避免阻塞 UI
- 使用 Web Worker 进行 DOCX 处理（可选优化，v1.1 可跳过）
