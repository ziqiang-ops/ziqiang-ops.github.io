# Telegether

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 构建的网站。

## 分支说明

| 分支 | 用途 |
|------|------|
| `source` | Hugo 源文件（Markdown 内容、主题、配置） |
| `main` | 构建后的静态站点（由 GitHub Actions 自动部署） |

## 添加文章

1. 切换到 `source` 分支
2. 在 `content/posts/` 目录下创建新的 `.md` 文件
3. 提交并推送到 GitHub，GitHub Actions 会自动构建并部署
