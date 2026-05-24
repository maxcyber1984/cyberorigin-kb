
# WebKB — 网页知识库发布项目

将 Obsidian 笔记编译为 Mintlify 可发布的双语网页知识库。

> 2026-05-24 重写：旧 `drafts/ → docs/` 单语链路已演进为 `drafts/ → zh/+en/` 双语镜像 + `docs.json` (Mintlify v3) 配置。

---

# 目录结构

```
webkb/
├── drafts/               # 草稿区：自由写作，Obsidian 风格（发布后保留为源）
├── zh/                   # 中文发布区：Mintlify 兼容（部署源之一）
├── en/                   # 英文发布区：Mintlify 兼容（与 zh/ 等架构镜像）
├── assets/               # 图片等静态资源
├── minutes/              # 飞书妙记归档（独立通道，不进 docs.json）
├── docs.json             # Mintlify v3 站点配置（不是旧版 mint.json）
├── TEMPLATE.md           # 发布文章模板
└── CLAUDE.md             # 本文件
```

数据流向：`drafts/ → zh/ + en/ (双语镜像) → docs.json navigation → GitHub → Mintlify 自动部署 → cyberorigin.ai`

**嵌套 git repo**：本目录是独立 git repo（remote = `maxcyber1984/cyberorigin-kb`），父 vault 仓库已 `.gitignore` 它的内部。

---

# 编译规则

## drafts/ → zh/ + en/ 的转换流程

收到「发布」指令时：

1. 读取 drafts/ 中的指定文章
2. 转换为 Mintlify 兼容格式：
   - 添加标准 frontmatter（title, description, icon）
   - 将 `[[双向链接]]` 转为 Mintlify 相对路径链接 `[文字](路径)`
   - 将 Obsidian callout `> [!note]` 转为 Mintlify 组件格式
   - 图片引用走 `/assets/...` 相对路径
3. **双语镜像发布**：
   - 中文版写入 `zh/<category>/<slug>.md`
   - 英文版写入 `en/<category>/<slug>.md`（架构对称，每个 zh 页应有 en 对应）
4. 更新 `docs.json` 的 zh / en 双 navigation 配置（v3 schema）
5. **处理配套素材**：源素材中的 `.svg` / `.png` 文件：
   - 复制到 `webkb/assets/`（保留原文件名或规范化）
   - 文章中用 `<img src="/assets/文件名" alt="..." />` 嵌入

## 写作规范

**drafts/ 中可以自由使用：**
- Obsidian 双向链接 `[[]]`
- Obsidian callout 语法
- 任意格式，无需 frontmatter

**zh/ 和 en/ 中必须满足：**
- 标准 frontmatter（参考 TEMPLATE.md）
- 纯 Markdown + Mintlify 组件语法
- 不使用 Obsidian 特有语法
- 图片引用使用 `/assets/...` 路径
- **双语对称**：每个 zh/ 页面应有对应 en/ 镜像（缺一个会被 docs.json IA 不对称）

---

# 站点配置（docs.json）

修改 `docs.json` 调整：
- **navigation**：双语分组结构（v3 schema 用 `versions: [{ language: 'zh', groups: [...] }, { language: 'en', groups: [...] }]`）
- 站点名称、logo、配色
- 页脚链接
- AI 搜索开关

每次新增 zh/ 或 en/ 文章必须**同步更新 docs.json 双 navigation**，否则线上 404。

---

# 行为边界

**可以自由做：** 在 drafts/ 新增和编辑文件、在 zh/+en/ 创建发布版本（双语对称）、更新 docs.json 导航、管理 assets/

**需要确认：** 删除 zh/ 或 en/ 中已发布的文章（会改 docs.json）、修改 docs.json 的站点级配置（名称、主题）

**绝对不做：**
- 删除 drafts/ 中的草稿（发布后草稿保留作为源）
- 修改本 CLAUDE.md（Max 明确授权时除外）
- 单语发布（zh 有 en 没有 / 反之）——会破坏双语对称

---

# 已知历史脱节（2026-05-24 修复前的描述）

旧版本 CLAUDE.md 描述 `docs/` 单语目录 + `mint.json`，实际仓库结构已演进为 `zh/+en/` + `docs.json`。本文档已重写对齐现状。
