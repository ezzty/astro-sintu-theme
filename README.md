# Astro Sintu Theme

A simple blog theme, optimized single-column layout for mobile/tablet，originally designed by the author.

一个简洁的单栏 Astro 博客自适应主题，作者jin原创设计。

## Features 特性

- 🚀 **Powered by Astro 7.x** – Pure MPA static output with zero frontend framework runtime.
- ⚡ **Zero-JS Smooth Navigation** – Native CSS Cross-Document `@view-transition` (desktop) + `speculationrules` hover prerender + `scrollbar-gutter: stable` for jitter-free page transitions.
- 🌙 **CSS-Variable Dark Mode** – Unified light/dark/no-JS system fallback variables with synced `<meta name="theme-color">` and zero FOUC.
- 📱 **Mobile & Accessibility Polish** – 44×44px hamburger tap target, full-width dropdown with backdrop scrim, scroll lock, and ARIA-complete navigation & pagination.
- 💬 **Lazy-Loaded Comments** – Twikoo comment widget initialized on demand via `IntersectionObserver`.
- 📝 **Markdown Blogging** – Built-in support for Markdown content, archives, categories, tags, RSS, and sitemap.

---

- 🚀 基于 Astro 7.x，纯静态 MPA 输出，零前端框架运行时
- ⚡ 零 JS 平滑切页：桌面端原生跨文档 `@view-transition` + `speculationrules` 悬停预渲染 + `scrollbar-gutter: stable` 消除跳动
- 🌙 纯 CSS 变量暗黑模式：亮/暗/无 JS 兜底统一变量驱动，同步更新 `theme-color` 无闪烁
- 📱 移动端与无障碍优化：44×44px 汉堡热区、全宽下拉菜单与防穿透遮罩、背景锁滚动及完整 ARIA 属性
- 💬 评论区懒加载：内置 Twikoo 评论组件，通过 `IntersectionObserver` 按需加载不阻塞首屏
- 📝 完整博客功能：Markdown 写作、归档、分类、标签、RSS 与 Sitemap

## Quick Start 快速开始 

```bash
# Install dependencies 安装依赖
npm install

# Start development server 开发模式
npm run dev

# Build for production 构建生产版本
npm run build

# Preview production build 预览构建结果
npm run preview
```

## Configuration 配置

### Image Processing 图片处理

- Image Optimization: Automatically scale homepage thumbnails using Alibaba Cloud OSS image processing parameters.
- 图片用阿里云oss自动添加参数能实现首页缩略图自动缩放；


### Theme Colors 主题颜色

- Edit the CSS variables (`:root` and `html[data-theme="dark"]`) at the top of `src/styles/style.css` to customize light/dark theme colors.
- 编辑 `src/styles/style.css` 顶部的 CSS 变量（`:root` 与 `html[data-theme="dark"]`）即可统一修改亮/暗色主题配色。

### Comments 评论配置

- Pass `envId` to `src/components/Twikoo.astro` (or update its default `envId`) to connect your own Twikoo backend.
- 在 `src/components/Twikoo.astro` 中修改默认 `envId`（或通过 props 传入）即可接入自己的 Twikoo 评论服务。

## Deployment 部署

### Static Hosting 静态托管

The built `dist/` directory can be deployed to any static hosting service:
构建后的 `dist/` 目录可以部署到任何静态托管服务：

- Vercel
- Netlify
- Cloudflare Pages
- GitHub Pages
- AWS Amplify

> **Tip / 缓存建议**: For the smoothest page transitions, set `Cache-Control: public, max-age=31536000, immutable` for `/_astro/*` hashed assets on your CDN/hosting platform, while keeping `max-age=0` for HTML files.
> 建议在部署平台/CDN 为带哈希的 `/_astro/*` 静态资源配置 `Cache-Control: public, max-age=31536000, immutable`（HTML 保持 `max-age=0`），可避免切页时的 `304` 校验阻塞。

### Docker

```bash
docker build -t astro-sintu-theme .
docker run -p 8080:80 astro-sintu-theme
```

## Tech Stack 技术栈

- [Astro](https://astro.build/) - 静态站点生成器
- TypeScript - 类型安全
- CSS Variables - 主题定制

## License 许可证

MIT

## 作者

Jin (@ezzty)
