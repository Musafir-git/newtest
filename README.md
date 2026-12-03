# 班味浓度检测 · 静态站点

一个纯静态的单页趣味测试：10 道题、5 档结果、每档一段解读 + 一条「去班味处方」。
无框架、无构建、无接口、无数据库、无外部图片，只有一个 HTML 文件。

## 目录结构

```
班味浓度测试-静态站点/
├── index.html    # 全部内容：页面、样式、交互逻辑（约 19 KB）
└── README.md     # 本说明
```

## 本地预览

双击 `index.html`，或拖进浏览器即可。无需安装任何环境，也不需要起服务。

## 部署方式

`index.html` 就是入口文件，把这个目录整体传上去就到手了，不需要构建步骤。

**Nginx / Apache / 宝塔**

把目录内容上传到站点根目录（例如 `/var/www/html/`），保证入口是 `index.html`：

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html;
    index index.html;
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

**Netlify / Vercel / Cloudflare Pages**

- Netlify：直接把这个文件夹拖到 app.netlify.com 的部署区，或连接 Git 仓库，Build command 留空，Publish directory 填 `.`
- Vercel：`vercel --prod`，Framework Preset 选 Other，Output Directory 留空
- Cloudflare Pages：上传目录，无构建命令

**GitHub Pages**

新建仓库，把 `index.html` 推到 `main` 分支根目录，Settings → Pages → Source 选 `Deploy from a branch`，分支 `main` / 目录 `/ (root)`，稍等即可访问。

**对象存储（OSS / COS / S3）**

上传后把 `index.html` 设为默认首页文档，并开启静态网站托管。

## 可改的地方

文案与计分全部在 `index.html` 底部的 `<script>` 里，结构很直白：

- `QUIZ`：10 道题。每题有 `scene`（场景标签）、`q`（题干）、`a`（4 个选项），每个选项的 `s` 是 0 / 1 / 2 / 3 分，分越高班味越重。
- `LEVELS`：5 档结果。`min` / `max` 是分数区间，`desc` 是解读，`rx` 是处方。
- 改完直接刷新浏览器即可生效，不用重新构建。

改题目数量时记得同步改这些地方：`state.answers` 的初始长度、题号显示里的 `/ 10`、结果页的 `/ 30 分`（满分 = 题数 × 3）、以及 `LEVELS` 的区间划分。

## 说明

- 字体通过 `https://miaoda.feishu.cn/fonts/css2` 加载 Noto Sans SC，加载失败会自动回落到系统字体（PingFang SC / 微软雅黑），不影响使用。若部署在完全离线的内网，删掉 `<head>` 里那行 `<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/...">` 即可，页面依然正常显示。
- 页面底部已标注「仅供娱乐 · NOT A DIAGNOSIS」，不建议去掉。
- 无任何埋点、无第三方统计、不收集用户数据，答题结果只在浏览器内存里计算，刷新即清空。
