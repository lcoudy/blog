# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 最高优先级约定（必须遵守）
- 所有交流与输出（含解释、步骤、命令说明）一律使用**简体中文**。
- 本仓库是 **Astro** 站点，使用 **Firefly** 主题（本地项目名：`firefly`）。
- 用户是新手：需要给出更明确的操作步骤；涉及 Git/GitHub 操作时要尽量保守，并在执行“不可逆/影响线上”的操作前先确认。
- 站点已托管在 GitHub，并通过 **Cloudflare Pages** 部署。

## 项目概览（大结构）
- **Astro 入口配置**：`astro.config.mjs`
  - 集成：`@astrojs/svelte`（项目里有 Svelte 组件）、`@astrojs/sitemap`、`@astrojs/mdx`、`astro-icon`、`astro-expressive-code`、`@swup/astro` 等。
  - Markdown/MDX 管线：remark/rehype 插件（KaTeX、callouts、slug、外链处理、邮件保护、Mermaid、directive 组件渲染等）。
- **内容系统（文章来源）**：`src/content.config.ts`
  - 文章集合：`src/content/posts/**/*.{md,mdx}`
  - 另有 `spec` 集合：`src/content/spec/**/*.{md,mdx}`
  - 文章 Frontmatter 的关键字段：`title/published/updated/draft/description/image/tags/category/lang/pinned/comment/password/...`
- **主题/站点配置集中地**：`src/config/`
  - 总入口：`src/config/index.ts`（统一导出配置，组件通常从这里导入）。
  - 重点：`src/config/siteConfig.ts`（站点标题、站点 URL、语言、主题色、分页、页面开关、统计等）。
  - 侧边栏布局：`src/config/sidebarConfig.ts`（左右侧边栏/移动底部小组件启用与顺序）。
- **页面路由**：`src/pages/`
  - 首页分页：`src/pages/[...page].astro`（使用 `paginate`，页大小来自 `siteConfig.pagination.postsPerPage`）。
  - 文章详情：`src/pages/posts/[...slug].astro`（`getStaticPaths` 来自 `getSortedPosts()`）。
  - 其它页面：`about/archive/friends/gallery/bangumi/guestbook/sponsor/search/rss/robots` 等。
- **布局骨架**：
  - 全局 HTML/Head/主题初始化等：`src/layouts/Layout.astro`
  - 网格布局（导航栏/壁纸/侧边栏/Swup 容器等）：`src/layouts/MainGridLayout.astro`
- **内容工具**：`src/utils/content-utils.ts`
  - `getSortedPosts()`：按置顶与发布时间排序，并写入上一篇/下一篇信息到 `data.prev* / data.next*`。
  - `getRelatedPosts()`：按标签/标题相似度/时间新鲜度/同分类加成做推荐。

## 常用命令（npm）
> 说明：你要求“只用 npm”。本仓库已切换为 npm（包含锁文件与 GitHub Actions）。

### 1) 安装依赖
```bash
npm install
```

### 2) 本地开发（热更新）
```bash
npm run dev
```
默认在 `http://localhost:4321`。

### 3) 构建（生成 dist）
```bash
npm run build
```
说明：构建脚本会先运行 `node scripts/generate-icons.js`，再 `astro build`，最后对 `dist` 运行 `pagefind` 生成搜索索引。

### 4) 本地预览构建产物
```bash
npm run preview
```

### 5) 代码检查 / 类型检查
```bash
npm run check        # astro check
npm run type-check   # tsc --noEmit --isolatedDeclarations
```

### 6) 格式化与 Lint（Biome）
```bash
npm run format
npm run lint
```

### 7) 创建新文章
```bash
npm run new-post -- "我的新文章"
```
- 脚本位置：`scripts/new-post.js`
- 输出目录：`src/content/posts/`
- 会自动补 `.md` 扩展名，并生成基础 Frontmatter。

### 8) 仅生成图标缓存（可选）
```bash
npm run icons
```
- 脚本位置：`scripts/generate-icons.js`
- 输出文件：`src/constants/icons.ts`（自动生成，别手改）。

## GitHub Actions / 部署关系（重要）
仓库里存在 GitHub Actions：
- `/.github/workflows/deploy.yml`：推送到 `master` 时构建并把 `dist` 推到 `pages` 分支（用于 GitHub Pages 风格的发布分支）。
- `/.github/workflows/build.yml`：在 Node 22/23 上跑 `astro check` 与 `astro build`。
- `/.github/workflows/biome.yml`：对 `src/` 跑 `biome ci`。

注意：你当前说明“通过 Cloudflare Pages 部署”。Cloudflare Pages 一般直接从 GitHub 仓库构建部署。
- 后续如果要统一部署方式（只用 Cloudflare Pages，或保留 `pages` 分支发布），需要先和用户确认策略，再动 `deploy.yml`。

## 在本仓库里改什么（新手友好指引）
- 改站点标题/域名/语言/SEO：`src/config/siteConfig.ts`
- 改导航栏：`src/config/navBarConfig.ts`
- 改侧边栏小组件启用/顺序：`src/config/sidebarConfig.ts`
- 新增/修改文章：`src/content/posts/` 下的 `.md/.mdx`
- 文章页渲染逻辑：`src/pages/posts/[...slug].astro`
- 全站布局与壁纸/Swup 过渡：`src/layouts/Layout.astro` 与 `src/layouts/MainGridLayout.astro`

## 给 Claude Code 的工作方式要求
- 不要想当然新增文件；优先在现有结构内修改。
- 修改配置项前，先定位配置来源（通常从 `src/config/index.ts` 导出）。
- 运行命令前先说明“要做什么、为什么做、会产生什么结果”。
- 任何可能影响线上部署的操作（例如修改构建命令、修改 Actions、改站点 URL、改输出目录等）必须先征求用户确认。
