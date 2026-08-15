<div align="center">

# 大飞 · AIGC 视觉设计师作品集

**DAFEI — Portfolio · AIGC / Visual / Brand Designer**

暗色 · 克制 · 科技感 · 个人作品集网站

`React 19` · `Vite 6` · 纯 CSS 设计系统 · PC 端优先（版心 1700px）

</div>

---

## ✦ 项目简介

以「视觉 × AI / 影像制造者」为品牌主视觉的个人作品集网站，展示 AIGC 全流程制作能力、代表项目与团队管理经验。整体设计采用近黑底色 + 电子紫 / 电光蓝克制点缀，全屏噪点颗粒、鼠标光斑、章节编号系统等细节共同营造高级克制的科技感，避免模板化的作品集套路。

## ✦ 页面结构

| # | 模块 | 说明 |
| --- | --- | --- |
| 01 | Hero 全屏首页 | 动态粒子场背景（预留视频背景位）、超大标题、导航栏、联系按钮 |
| 02 | 个人经历 | 头像、个人介绍、联系方式、工作经历时间线、项目数据 |
| 03 | 精选项目 | 6 个代表项目大卡片，直链飞书 / 腾讯文档项目资产 |
| 04 | 个人优势 | 4 大能力卡片：全流程制作 / 智能体工程化 / 团队搭建 / 品牌一致性 |
| 05 | 联系收尾 | 整屏收尾页：电话、作品集链接、坐标 |

## ✦ 技术栈

- **React 19 + Vite 6** — 现代化构建与开发体验
- **原生 CSS 设计系统** — CSS 变量统一主题（色彩 / 版心 / 动效），无 UI 框架依赖
- **Canvas 粒子动画** — Hero 背景动态粒子场，鼠标交互
- **IntersectionObserver** — 滚动渐入动画

## ✦ 快速开始

```bash
# 克隆仓库
git clone https://github.com/<your-name>/daifei-portfolio.git
cd daifei-portfolio

# 安装依赖
npm install

# 开发预览（默认 http://localhost:5173）
npm run dev

# 生产构建（输出 dist/）
npm run build

# 本地预览构建产物
npm run preview
```

## ✦ 目录结构

```
daifei-portfolio/
├── public/                 # 静态资源（视频 / 图片放这里）
├── src/
│   ├── components/         # Navbar / Hero / About / Projects / Skills / Contact
│   ├── data/resume.js      # ★ 所有个人信息、项目、优势、联系方式
│   ├── hooks/useReveal.js  # 滚动渐入动画
│   └── styles/global.css   # ★ 全局设计系统（主题变量在此）
├── index.html
└── vite.config.js
```

## ✦ 内容定制指南

网站内容与素材全部数据驱动，改动无需深入组件逻辑：

| 想改什么 | 改哪里 |
| --- | --- |
| 姓名 / 电话 / 项目 / 优势文案 | `src/data/resume.js` |
| 主题色 / 字号 / 版心宽度 / 动效 | `src/styles/global.css`（`:root` 变量） |
| 头像 | `src/components/About.jsx` 中 `.avatar__core` 替换为 `<img>` |
| 项目海报图 | `src/components/Projects.jsx` 中 `<ProjArtwork />` 替换为 `<img>` |
| Hero 视频背景 | `src/components/Hero.jsx` 顶部 `VIDEO_SRC` 填入视频路径 |
| 邮箱（预留位） | `src/data/resume.js` 中 `email` 字段 |

> 当前头像与项目图均为程序生成的占位视觉，替换为真实素材即可。

## ✦ 部署到 GitHub Pages

项目使用 Vite 构建，部署前需在 `vite.config.js` 中设置正确的 `base`：

```js
export default defineConfig({
  plugins: [react()],
  base: '/<repository-name>/', // 例如 '/daifei-portfolio/'
})
```

然后在仓库 **Settings → Pages** 中选择 `GitHub Actions` 或 `dist` 目录部署；也可使用 Vercel / Netlify / Cloudflare Pages 直接连接仓库自动部署。

## ✦ License

[MIT](./LICENSE) © 2026 周家鹏（大飞）

---

<div align="center">

**以生成式智能体重构影像生产流程** · 中国 · 重庆

</div>
