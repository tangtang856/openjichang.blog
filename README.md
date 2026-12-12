# OpenJichang 知识库博客 (`openjichang.blog`)

纯 **HTML5 + 原生 CSS** 构建的零依赖、零构建器静态「知识库博客」，围绕「首选机场推荐」主题整理机场服务基础知识、场景选型、排行对比、结构化测评、使用教程与防坑文章。

## 核心特点

- **零构建器、零外部重型框架**：无需 Node.js、npm 或打包工具，页面秒开加载。
- **严格相对路径规范**：所有 CSS、JS、图片和站内页面跳转链接均严格使用相对路径（如 `css/style.css`、`../css/style.css`、`wiki/index.html`、`../index.html`），严禁以 `/` 开头的根绝对路径。**本地直接双击 `index.html`（`file://` 协议）与部署上线后均可 100% 正常加载样式、图片与跳转。**
- **纯 CSS 移动端导航**：常规页面零 JavaScript（移动端菜单采用原生 HTML `<details>`/`<summary>` 实现），仅 `search.html` 加载轻量静态数据文件 `js/search-data.js`，在 `file://` 下也能离线即时搜索。
- **完整 SEO 与 GEO 配置**：每页独立 `<title>`、`meta description`、`canonical`、Open Graph、JSON-LD 结构化数据、面包屑导航、摘要要点框、核验日期，并提供 `sitemap.xml`、`robots.txt` 与 `llms.txt`。

## 目录结构

```text
openjichang.blog/
├── index.html                      # 首页（双击即可本地浏览）
├── about.html                      # 关于我们
├── contact.html                    # 联系反馈
├── privacy.html                    # 隐私说明
├── search.html                     # 站内搜索（支持 file:// 离线搜索）
├── tags.html                       # 全站标签索引
├── 404.html                        # 404 页面
├── sitemap.xml                     # 搜索引擎站点地图
├── robots.txt                      # 爬虫抓取配置
├── llms.txt                        # 生成式搜索（GEO）站点索引
├── css/style.css                   # 全站原生响应式样式
├── js/search-data.js               # 站内搜索静态索引数据
├── images/                         # 本地 SVG 图标与语义化命名插图
├── templates/article-template.html # 新增文章标准 HTML 模板
├── wiki/                           # 知识库栏目及文章
├── recommendations/                # 机场推荐栏目及文章
├── rankings/                       # 机场排行栏目及文章
├── reviews/                        # 机场测评栏目及文章
├── tutorials/                      # 使用教程栏目及文章
└── blog/                           # 博客文章栏目及文章
```

## 本地预览与上线部署

1. **本地直接预览**：无需任何命令，直接用浏览器双击打开根目录的 `index.html` 即可浏览全部栏目、文章与站内搜索。
2. **部署到 `openjichang.blog`**：
   - **Cloudflare Pages / Vercel / GitHub Pages**：直接上传本目录或绑定 Git 仓库，构建命令留空（无需构建），发布目录设为根目录 `.`，绑定域名 `openjichang.blog` 并开启 HTTPS。
   - **自有服务器（Nginx）**：将全部文件上传至站点根目录（如 `/var/www/openjichang.blog`），配置 `error_page 404 /404.html;` 与 HTTPS 即可。
3. **上线后提交**：在 Google Search Console 与 Bing Webmaster Tools 提交 `https://openjichang.blog/sitemap.xml`。
