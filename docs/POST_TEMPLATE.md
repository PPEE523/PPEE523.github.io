# 博客文章模板

将以下内容复制到 `_posts/YYYY-MM-DD-slug.md` 并替换占位符。保持主题和标签与正文相符。

```markdown
---
title: "文章标题"
description: "简要说明文章讨论的问题"
date: YYYY-MM-DD HH:MM:SS +0800
lang: zh-CN
categories: [Research Notes]
tags: []
toc:
  beginning: true
---

## 背景

## 正文

## 参考资料
```

英语文章将 `lang` 改成 `en`。简短文章可以去掉 `toc`。插图放在 `assets/img/posts/<slug>/` 后，可使用 `![图像说明]({{ '/assets/img/posts/<slug>/figure.png' | relative_url }})`。使用 Mermaid 时，在文章的 Front Matter 中加入 `mermaid: { enabled: true }`。
