# Renblog

个人博客，纯 Node.js 手写静态站点生成器，无框架。文章用 Markdown 写作，构建为静态 HTML 后发布到 GitHub Pages。

- 站点：https://rennylf.github.io/Renblog
- 作者：任顾远

## 项目结构

```
.
├── build.js            # 构建脚本：Markdown → HTML
├── content/            # 文章源文件
│   ├── posts.json      # 文章元数据（日期、标题覆盖等）
│   ├── about.md        # 关于页
│   ├── 设计驱动/
│   ├── 我辈孤雏/
│   └── MaloTalk/
├── templates/          # HTML 模板（{{占位符}} 替换）
├── static/             # 原样拷贝到产物目录
│   ├── images/         # 文章图片
│   └── style.css
├── scripts/            # 历史工具，不参与构建
├── output/             # 构建产物（已 gitignore，可随时重建）
└── .github/workflows/  # GitHub Pages 自动部署
```

## 本地使用

```bash
npm install       # 安装依赖（首次）
npm run build     # 构建到 output/
```

构建后可在浏览器打开 `output/index.html` 预览。若用本地服务器：

```bash
python3 -m http.server 8000 -d output
# 访问 http://localhost:8000
```

## 写文章

文章文件只放正文，不再写 frontmatter。新建 `content/<分类>/我的文章.md`，然后在 `content/posts.json` 里登记一行：

```jsonc
{
  "设计驱动/我的文章.md": "2026-11-26"
}
```

默认值自动推导：

- `title`：文件名（不含 `.md`）
- `category`：所在目录名
- `slug`：文件名 slugify（英文、数字、中文保留，空格和标点变成 `-`）

需要覆盖时写成对象：

```jsonc
{
  "设计驱动/我的文章.md": {
    "date": "2026-11-26",
    "title": "页面上显示的标题",
    "slug": "custom-slug"
  }
}
```

约定与校验：

- `date` 必填，格式 `YYYY-MM-DD`；首页和列表按日期倒序排列
- `category` 必须是 `build.js` 中 `CATEGORIES` 定义的中文名
- 图片放在 `static/images/`，正文用相对路径引用：`![](../images/文件名.png)`
- 构建时会双向校验：配置里的文件必须存在，`content/` 下的每篇 `.md` 必须登记，slug 不能重复。任何一条不满足都会列出所有问题并中止构建，不会产生残缺站点

## 增删分类

编辑 `build.js` 顶部的 `CATEGORIES` 数组：

```js
const CATEGORIES = [
  { slug: "design", name: "设计驱动" },
  // ...
];
```

`slug` 是分类页 URL，`name` 是 `content/` 下的目录名和 frontmatter 里填写的值。

## 部署

推送到 `main` 即自动部署：

```bash
git add .
git commit -m "更新文章"
git push origin main
```

GitHub Actions 会执行 `npm ci && npm run build`，并把 `output/` 发布到 GitHub Pages。

## scripts/ 说明

以下脚本是一次性历史工具，不参与日常构建，供参考或重新导入时使用：

- `import.js`：把微信公众号导出的 Markdown 清洗、分类后写入 `content/<分类>/`，并自动登记到 `posts.json`。用法：`node scripts/import.js /path/to/导出目录`
- `download-images.js`：扫描 `content/` 中的 `mmbiz.qpic.cn` 外链图片，下载到 `static/images/` 并改写为本地引用。用法：`node scripts/download-images.js`
