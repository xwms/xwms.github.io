+++
title = '博客开张：为什么搭这个站，以及它是怎么搭的'
date = '2026-12-16T12:00:00+08:00'
draft = false
tags = ['随笔', 'Hugo', 'GitHub Pages']
description = '用 Hugo + PaperMod + GitHub Actions 搭一个只属于自己的技术记录站。'
+++

欢迎来到我的博客。

## 为什么搭这个站

平时做项目、写代码、折腾工具，总会踩不少坑，也攒了一些经验。以前这些东西散落在聊天记录和本地笔记里，过段时间就找不到了。

所以搭了这个站：把值得留下的技术记录放在这里，整理一遍能加深理解，写出来了也许还能帮到碰到同样问题的朋友。

## 它是怎么搭的

- **Hugo**：静态站点生成器，一个二进制文件，构建只要几百毫秒
- **PaperMod**：极简主题，自带搜索、暗色模式、归档和标签
- **GitHub Pages + GitHub Actions**：往 `main` 分支推一次，自动构建并发布

写文章只需要写 Markdown 文件，剩下的交给流水线：

```bash
hugo new content posts/my-new-post/index.md
# 编辑 content/posts/my-new-post/index.md，图片也放这个文件夹
hugo server -D   # 本地预览 http://localhost:1313
git add . && git commit -m "post: my new post" && git push
```

要放图片的话，直接把图片放进文章所在的文件夹，正文里用 `![说明](图片名.png)` 引用即可。

## 接下来会写什么

- 项目开发里遇到的问题和解决方案
- 阅读和学习的笔记
- 一些开源工具的折腾记录

就这些。开张。
