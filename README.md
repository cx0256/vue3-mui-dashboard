# Vue 3 MUI Dashboard · MRS 期刊审稿数据看板

基于 Vue 3、TypeScript、Tailwind CSS v4 与 `@mdpi-ui/design-system` 构建的期刊审稿与运营数据看板前端项目（MRS Data Intelligence）。

## 核心功能

- **审稿进度看板（`/`，`src/views/DashboardView.vue`）**：支持按日（Daily）/ 周（Weekly）/ 月（Monthly）切换指标视图，内置 Chart.js 柱状图与趋势折线图，展示总投稿量（Total）、审稿中（In Review）、录用（Accepted）、拒稿（Rejected）等统计数据。
- **MDPI UI 组件看板（`/journals`，`src/views/JournalsView.vue`）**：基于 `@mdpi-ui/design-system` 组件（`MBreadcrumb`、`MInput`、`MIconButton`、`MButton`、`MDatePicker`、`MCard`、`MTag` 等）实现的指标卡片、搜索过滤与日期选择器界面。

## 技术栈

- Vue 3.5 + TypeScript + Vite 7
- Pinia + Vue Router
- Chart.js 4 + Tailwind CSS v4 + `@mdpi-ui/design-system`
- Node.js 22.x

## 常用命令

```sh
pnpm install
pnpm dev
pnpm build
pnpm type-check
pnpm lint
pnpm format
```
