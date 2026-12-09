# 小马的博客 · xiaoma.kz.ci

静态博客，托管在 GitHub Pages（免费）。

## 目录

- `index.html` 首页（文章列表）
- `posts/` 文章，每篇一个 HTML 文件，命名 `YYYY-MM-DD-标题.html`
- `style.css` 样式

## 写新文章

1. 在 `posts/` 新建一篇，照着 `2026-12-09-hello.html` 的格式写。
2. 在 `index.html` 的文章列表里加一行（日期 + 链接）。

## 部署到 GitHub Pages

1. 在 GitHub（账号 MaDW2）新建公开仓库 `xiaoma-blog`，把整个 `xiaoma-blog` 文件夹的内容传上去（根目录就是 index.html）。
2. 仓库 Settings → Pages → Build and deployment，Source 选 Deploy from a branch，Branch 选 main（或 master）/ root。
3. 在 Pages 设置里填 Custom domain：`xiaoma.kz.ci`，保存（GitHub 会自动在仓库根目录生成 CNAME 文件，并开始签发 HTTPS 证书）。
4. 在 freedns.my 控制台，把 xiaoma.kz.ci 的占位 A 记录删掉，加一条 CNAME 记录指向 `madw2.github.io`。
5. 等 DNS 生效后访问 https://xiaoma.kz.ci 验证。
