# 筑学台博客

基于 Jekyll + GitHub Pages 的个人博客。

## 本地预览

需要安装 Ruby 和 Bundler：

```bash
bundle install
bundle exec jekyll serve
```

然后访问 http://localhost:4000

## 写新文章

在 `_posts/` 目录创建文件，命名格式：`YYYY-MM-DD-title.md`

文章头部需要包含 front matter：

```yaml
---
layout: post
title: "文章标题"
date: YYYY-MM-DD
categories: 分类
---
```

## 部署

推送到 GitHub 后自动部署。

访问地址：https://tian9033.github.io