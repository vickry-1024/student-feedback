# CLAUDE.md - 学生课堂反馈生成工具

## 项目概述
本项目是一个纯前端网页工具，帮助教培机构老师使用 AI 快速生成给家长的课堂反馈文案。

## 工作目录
```
/Users/ivy/Code/student-feedback/
```

## 标准文件路径指引

### 📋 需求文档
- [docs/requirements.md](docs/requirements.md) — 完整功能需求列表（12 项功能）
- 每次修改前先确认需求边界

### 🔧 技术规范
- [docs/technical.md](docs/technical.md) — 技术栈、API 调用方式、数据结构、localStorage Key 设计
- API 调用、数据结构变更必须同步更新此文档

### 🎨 设计规范
- [docs/design.md](docs/design.md) — 配色方案、布局、组件样式、字体、动画、响应式断点
- 所有 UI 改动必须遵循此规范

### 📝 执行计划
- [docs/execution-steps.md](docs/execution-steps.md) — 6 步开发计划，每步子任务清单
- 每一步完成后打勾标记

### 📊 开发日志
- [dev-log/](dev-log/) — 每日开发日志，文件名格式 `YYYY-MM-DD.md`
- 每次对话结束时更新当日日志

---

## 开发工作流

### 每次开发的流程
1. **开始前**：阅读当天的 `dev-log/YYYY-MM-DD.md`，确认当前进度和待办事项
2. **开发中**：按 `execution-steps.md` 的步骤逐步推进
3. **完成后**：更新 `dev-log/` 记录完成事项，更新 `execution-steps.md` 标记已完成任务

### 关键文件
- 唯一代码文件：`index.html`（HTML + CSS + JS 在一个文件中）
- 零外部依赖，不使用任何框架或库

### 开发原则
- **逐步推进**：一次只完成一个子任务
- **先确认再改**：修改前确认当前文件状态
- **保持同步**：功能变更时同步更新 docs 文档
- **增量开发**：每一步完成后暂停，确认功能正常再进行下一步
- **优先稳定性**：新增功能不破坏已有功能

### 代码风格
- 中文注释
- 函数命名用 camelCase
- CSS 类名用 kebab-case
- 保持代码整洁，逻辑清晰

---

## 当前状态
- **已完成：全部 6 步** — 项目已完整交付
- **当前状态：维护阶段**
