# X_watermelons' Blog

个人技术博客源码，基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod)，通过 GitHub Actions 自动部署到 GitHub Pages。

- 博客地址：<https://xwms.github.io>
- 框架：Hugo extended v0.172.3（本机位于 `~/bin/hugo.exe`）
- 主题：PaperMod（git submodule，位于 `themes/PaperMod`）

## 写一篇新文章

每篇文章是一个文件夹（Page Bundle），Markdown 和图片放一起：

```
content/posts/my-new-post/
├── index.md
└── arch.png
```

```bash
# 1. 新建文章（自动创建 content/posts/my-new-post/ 文件夹，默认 draft = true）
hugo new content posts/my-new-post/index.md

# 2. 写完后本地预览
hugo server -D
# 打开 http://localhost:1313 查看，改文件会自动刷新

# 3. 发布前把 front matter 里的 draft 改为 false，然后提交推送
git add .
git commit -m "post: my new post"
git push
```

推送后 GitHub Actions 会自动构建并部署，等待 1~2 分钟后访问 <https://xwms.github.io> 即可看到。

### 文章里放图片

图片直接放进文章文件夹，正文用**文件名**引用（不用写路径）：

```markdown
![系统架构](arch.png)
```

- 封面图：在 front matter 里加 `[cover]` 段，`image = 'cover.png'`（图片同样放文章文件夹）
- 文件名用英文/数字，避免空格和中文
- 多篇文章共用的图可以放 `static/images/`，正文用 `/images/xxx.png` 引用

## 目录说明

| 路径 | 用途 |
| --- | --- |
| `hugo.toml` | 站点配置（标题、菜单、主题参数等） |
| `content/posts/` | 博客文章（每篇一个文件夹：`index.md` + 图片） |
| `content/about.md` | 关于页 |
| `content/archives.md`、`content/search.md` | 归档页、搜索页（走 PaperMod 的 layout） |
| `archetypes/default.md` | 新文章的 front matter 模板 |
| `static/` | 静态资源（站点图标等） |
| `themes/PaperMod/` | 主题（submodule，不要直接改） |
| `.github/workflows/hugo.yaml` | 自动部署流水线 |

## 常用命令

```bash
hugo server -D                              # 本地预览（含草稿）
hugo                                        # 构建到 public/
hugo new content posts/xxx/index.md         # 新建文章（自动建文件夹）
git submodule update --remote themes/PaperMod && git commit -am "chore: update theme"   # 更新主题
```

## 注意

- 如果 `git push` 或 `git submodule update` 直连超时，说明网络到 github.com 不畅，开代理/VPN 后重试。
- 修改 `hugo.toml` 里的 `[menu]`、`[params]` 即可调整导航与外观，不需要改主题源码。
