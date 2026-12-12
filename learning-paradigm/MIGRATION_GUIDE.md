# 新学科迁移与长期维护指南（Migration & Maintenance Guide）

本指南用于将当前学习范式快速迁移到任意新学科（如《操作系统》《计算机网络》《数据结构》或非计算机课程），并确保每个学科仓库具备长期可维护性。

---

## 1. 新学科 5 步启动清单

### 第 1 步：创建目录并复制范式底座
在新学科文件夹下初始化仓库，并将本目录（`learning-paradigm/`）整体复制过去：
```bash
mkdir <新学科名称> && cd <新学科名称>
git init -b main
git config --local core.quotepath false
```

### 第 2 步：配置 `.gitignore` 与原始资料策略
在提交第一个 commit 前，明确大型二进制文件（PDF/PPT/扫描件/视频）的策略：
- **默认推荐（轻量文本库）**：在 `.gitignore` 中忽略大体积原始课件，仅用 Git 追踪 Markdown 笔记、代码、错题与清单（体积小、易迁移、无版权外泄风险）。
- **私有完整备份模式**：若仅推送到私有远端且希望完整备份原始资料，建议安装并启用 `git-lfs` 跟踪 `*.pdf` / `*.pptx`。

### 第 3 步：盘点原始资料，确立 Single Source of Truth
- 原始课件、习题、往年资料放入只读输入目录，不直接修改原文件。
- 如果存在多版课件（如“旧版/更新版/带题目版”），在 `README.md` 中**明确标出唯一主参考版本**，避免后续学习与 AI 检索出现口径冲突。
- 空目录使用 `.gitkeep` 占位。

### 第 4 步：启用 `AGENTS.md` 与大纲
1. 将 `learning-paradigm/AGENTS.template.md` 复制到新仓库根目录并重命名为 **`AGENTS.md`**。
2. 按新学科特点填写教材、主课件、考核权重与你偏好的互动模式。
3. 准备一份轻量课程大纲（如 `课程大纲.md`），标明核心权重与作业索引。

### 第 5 步：提交干净的 Baseline Commit
建议拆成两次初始提交，保持历史清晰：
1. `chore: add baseline course outline and gitignore`（原始基线）
2. `chore: initialize learning paradigm and workspace docs`（范式与维护设施）

---

## 2. 按需演进的目录骨架（Just-in-Time Structure）

**核心原则：不要第一天建一堆空文件夹，用到哪一层再建哪一层。** 当学习真正展开后，推荐向如下分层演进：

```text
<学科根目录>/
├── AGENTS.md                 # 本学科专属 Agent 协作协议（自动发现）
├── README.md                 # 课程总览、资料盘点、维护规范与当前进度
├── .gitignore                # 版本忽略规则
├── 课程大纲.md                # 章节目录、考核重点与作业索引
├── sources/                  # （或保留中文目录）只读原始资料：课件、教材、往年题
├── notes/                    # 活笔记：按章或按核心主题建构（Markdown）
├── practice/                 # 作业推导、专题练习与真题演练
├── labs/                     # （按需）实验报告、可视化脚本、代码仿真
├── review/                   # 错题资产库、高频易错点速查、阶段复盘
└── learning-paradigm/        # 通用范式底座（与具体学科解耦，随时可迁出）
```

---

## 3. 长期维护节奏

为了避免“开局热情拉满、三周后彻底弃坑”，维护动作必须极轻：

- **每次学习结束（1 分钟）**：做一次语义化 Commit（如 `study(ch02): ...` / `practice(ch02): ...`），顺手把踩坑点记一行到错题区。
- **每章结束（10 分钟）**：更新 `README.md` 进度或打一个章节标签（`git tag ch02-done`），核对是否有未闭环的错题。
- **每阶段 / 每门课结束（20 分钟）**：执行一次**范式反哺（Backporting）**。

---

## 4. 范式反哺与独立演进机制（Backporting）

在具体学科中跑通的好方法，应通过以下流程沉淀回通用范式：

1. **剥离学科细节**：把具体课程名、章节名替换为通用占位符或抽象规则。
2. **更新 `learning-paradigm/`**：更新理念文档、协作模板或迁移清单，并在 `learning-paradigm/README.md` 的 Changelog 中递增版本号（如 `v0.1` → `v0.2`）。
3. **未来升级路径（当迁移到第 2～3 门课时）**：
   - **路线 A（独立模板库）**：把 `learning-paradigm/` 抽成一个独立的 GitHub Template Repository，新开课程一键 “Use this template”。
   - **路线 B（Antigravity 技能/插件化）**：把高频工作流（如“PDF 课件盘点”“苏格拉底出题”“错题入库与变式生成”）封装为可复用的 Antigravity Skills / Plugin，实现跨工作区零复制复用。
