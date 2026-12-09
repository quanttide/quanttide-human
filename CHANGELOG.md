# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

### Removed

- 摘除 `apps/qtadmin` 挂载：管理后台归平台仓，本领域不再挂载
- 摘除 `apps/qtrecurit` 挂载：招聘与人事领域解耦，qtrecurit 归量潮联盟（`defaults/quanttide-alliance/apps/qtrecurit`），本领域不再挂载；招聘文档（评估操作手册、AI 初筛三件套）同步归档至联盟归档仓


## [0.1.1] - 2026-07-11

### Added
- 新增 `context` 子模块
- 新增 `journal` 子模块

### Changed
- 更新 `journal` 子模块（新增日志条目）
- 将 `profile`、`roadmap` 子模块迁移至 `data/` 目录

### Removed
- 从 `profile` 子模块中移除 `config`、`toc`、`workflows` 目录
## [Unreleased]

### 变更

- `docs/bylaw` 子模块更新：《量潮招聘考核课题立项评审章程》（`recuritment/proposal.md`）迁出至联盟章程仓 `quanttide-bylaw-of-innovation-alliance` 的 `qtrecurit/proposal.md`；招聘事务归联盟主体，源目录 `recuritment/` 保留
- 实验室子模块改名：`examples/default` → `examples/quanttide-human-lab`（仓 quanttide-laboratory-of-human-resources → quanttide-human-lab）


### Added
- 新增 `docs/bylaw` 子模块：人力资源章程（quanttide-bylaw-of-human-resources）
- 更新 `docs/bylaw` 子模块：新增《量潮招聘考核课题立项评审章程》
- 更新 `data/intention` 子模块：重写培训模块意图（C-level 画像体系）
- 新增 `apps/qtadmin` 子模块：量潮管理后台（qtadmin）
- 新增 `docs/essay` 子模块：人力资源札记（quanttide-essay-of-human-resources）
- 新增 `data/brochure` 子模块：人力资源宣传册（quanttide-brochure-of-human-resources）
- 新增 `data/report` 子模块：人力资源报告（quanttide-report-of-human-resources）
- 新增 `data/library` 子模块：人力资源参考（quanttide-library-of-human-resources）
- 新增 `data/history` 子模块：人力资源历史（quanttide-history-of-human-resources）
- 新增 `data/archive` 子模块：人力资源归档（quanttide-archive-of-human-resources）

## [0.1.0] - 2026-06-04

### 新增

- 初始化项目结构（README、LICENSE、CHANGELOG）
- 新增 `apps/qtadmin` 子模块：管理后台
- 新增 `examples/default` 子模块：实验室（quanttide-laboratory-of-human-resources）
- 新增 `packages/toolkit` 子模块：领域共享标准库（quanttide-human-toolkit）
- 新增 `docs/roadmap` 子模块：工作蓝图（quanttide-roadmap-of-human-resources）
- 新增 `docs/handbook` 子模块：人力资源手册（quanttide-handbook-of-human-resources）
- 新增 `docs/specification` 子模块：管理标准（quanttide-specification-of-human-resources）
- 新增 `docs/profile` 子模块：人力资源档案（quanttide-profile-of-human-resources）
