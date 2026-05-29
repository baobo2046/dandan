# AGENTS.md

本文档记录当前 `/Users/baobo/Documents/Project` 工作区的项目结构、开发命令和协作约定，供后续 Codex/Agent 在本目录内工作时参考。

## 工作区概览

- 根目录 README 将项目描述为“个人作品集网站”。
- 主要可运行项目位于 `lianxi/`，这是一个 Vue 3 + Vite 的单页作品集网站。
- `Skill/` 目录目前只有 `skills-lock.json`，记录一组来自 `obra/superpowers` 的技能锁定信息；它不是当前作品集站点的运行代码。
- 根目录是一个 Git 仓库；工作前先检查 `git status`，不要改动与当前任务无关的已有变更。

## 主要项目：`lianxi/`

### 技术栈

- Vue 3。
- Vite 2。
- Vue 单文件组件 `.vue`。
- 入口文件是 `src/main.js`，将 `App.vue` 挂载到 `#app`。

### 常用命令

所有命令都应在 `lianxi/` 目录下运行：

```bash
npm run dev
npm run build
npm run serve
```

- `npm run dev`：启动 Vite 开发服务器。
- `npm run build`：构建生产产物，输出到 `dist/`。
- `npm run serve`：预览生产构建。
- 当前 `package.json` 未配置测试脚本；做行为改动时至少运行 `npm run build` 做快速验证。

### 部署配置

- `netlify.toml` 配置了 Netlify 构建：
  - 构建命令：`npm run build`
  - 发布目录：`dist`
  - SPA 回退：`/*` 重定向到 `/index.html`，状态码 `200`

## 页面与组件结构

`lianxi/src/App.vue` 负责整体页面骨架：

- 固定顶部导航。
- 引入并渲染各页面区块组件。
- 定义全局 CSS reset、CSS 变量、基础排版、导航、页脚与响应式规则。

区块组件位于 `lianxi/src/components/`：

- `HeroSection.vue`：首屏介绍，使用 `/assets/portfolio-workspace.png` 作为背景图，包含主要行动按钮与数据展示。
- `AboutSection.vue`：个人介绍与能力亮点列表。
- `ProjectsSection.vue`：精选项目卡片，项目数据在组件内的 `projects` 数组中维护。
- `SkillsSection.vue`：服务能力和时间线，数据在组件内的 `services`、`timeline` 数组中维护。
- `ContactSection.vue`：联系区和前端表单反馈，使用 `ref` 管理表单状态；提交后只显示本地“已收到”状态，没有真实网络提交。

## 样式与实现约定

- 组件采用 Vue 3 `<script setup>` 写法。
- 各组件样式主要使用 `<style scoped>`；跨页面的基础样式和 CSS 变量放在 `App.vue`。
- 全局 CSS 变量包括：
  - `--ink`
  - `--muted`
  - `--paper`
  - `--white`
  - `--teal`
  - `--coral`
  - `--yellow`
  - `--graphite`
  - `--line`
  - `--shadow`
- 页面是单页锚点导航结构，主要锚点为 `#about`、`#projects`、`#skills`、`#contact`。
- 全局启用了 `scroll-behavior: smooth`。
- 卡片和表单等 UI 多使用 `8px` 圆角。
- 响应式断点主要集中在 768px、780px、820px、840px、920px、980px 附近；新增样式时优先延续现有断点和布局方式。

## 内容与资源

- 页面内容目前以中文为主，品牌名为 `Lin Studio`。
- 站点资产位于 `lianxi/public/`：
  - `favicon.ico`
  - `assets/portfolio-workspace.png`
- `HeroSection.vue` 直接引用 `/assets/portfolio-workspace.png`；移动或改名资源时要同步更新引用。

## 修改原则

- 优先做小而明确的改动，不做与任务无关的重构。
- 修改组件内容时，优先在对应区块组件内完成；只有全局样式、导航、页脚或跨组件变量需要改 `App.vue`。
- 新增项目、技能、时间线等静态内容时，优先编辑对应组件顶部的数组数据。
- 表单目前没有后端或第三方提交逻辑；不要擅自添加网络请求、分析统计或外部服务。
- 不要提交 `node_modules/`、`.netlify/`、`dist/` 等生成或依赖目录，除非用户明确要求。

## 已有辅助文档

- `lianxi/AGENTS.md` 与 `lianxi/CLAUDE.md` 都记录了 `lianxi` 子项目的英文版项目概览、命令和架构说明。
- 根目录本文档提供中文、工作区级别的说明；当两者都适用时，优先遵守离目标文件最近的文档，并保持最小改动。
