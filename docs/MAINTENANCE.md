# PPEE523 学术主页维护指南

## 版本与结构

基于 [al-folio v1.2 官方稳定版](https://github.com/alshedivat/al-folio/releases/tag/v1.2)，上游提交为 `b95d6d61a1b0663529094b1b5f4fbe8aa41f8a04`。`Gemfile` 和 `Gemfile.lock` 保留该版本的插件锁定，其中 `al_folio_core` 为 `1.0.15`。模板 MIT 许可证和原始版权声明见 [LICENSE](../LICENSE)。

| 路径 | 用途 |
| --- | --- |
| `_config.yml` | 站点身份、根 URL、内容分类及插件设置 |
| `_pages/`、`_projects/`、`_posts/` | 导航页面、项目详情和博客 |
| `_bibliography/papers.bib` | Jekyll Scholar 公共书目 |
| `_data/cv.yml`、`_data/socials.yml`、`_data/repositories.yml` | RenderCV 数据、社交链接、仓库白名单 |
| `_layouts/` | 项目信息、博客阅读时长和旧链接跳转 |
| `assets/css/main.scss`、`_sass/_site.scss` | 主题 Sass 加载入口与站点样式 |
| `Dockerfile`、`docker-compose.yml`、`bin/entry_point.sh` | Windows Docker Desktop 本地运行 |
| `.github/workflows/deploy.yml` | al-folio 生产构建与 `gh-pages` 发布 |

通用布局、导航、主题切换、项目卡片、论文条目与搜索由上游 gem 提供。站点资料和 Markdown 内容由本仓库维护。

## Windows 本地预览与生产构建

在项目根目录的 PowerShell 中运行。Docker Desktop 使用 Linux containers 模式。Compose 默认使用已验证的官方预构建镜像摘要，预览只绑定本机回环地址。

```powershell
docker desktop start
docker version
docker compose pull
docker compose up -d
docker compose logs -f jekyll
```

预览默认地址为 <http://127.0.0.1:8080/>。如果端口被占用，在同一个 PowerShell 会话中设置 `$env:AL_FOLIO_PORT = '4180'` 后运行 `docker compose up -d`，访问 <http://127.0.0.1:4180/>。默认实时刷新端口为 `35729`。保存 Markdown 和样式后 Jekyll 会重建，修改 `_config.yml` 或数据加载配置后运行 `docker compose restart jekyll`。

生产构建检查如下。产物写入一次性容器内的 `/tmp/_site`，与预览隔离。

```powershell
docker compose run --rm -e JEKYLL_ENV=production jekyll bash -ec '
  bundle check || bundle install --jobs 4 --retry 3
  bundle exec jekyll build --trace --destination /tmp/_site
'
```

停止预览可用 `docker compose stop jekyll`。站点构建依赖镜像中的 Ruby、Bundler、ImageMagick 和供 Terser 使用的 Node.js。Windows 宿主机只需 Git 和 Docker Desktop。镜像依赖与锁文件不一致时，可用保留的 Dockerfile 从源码构建镜像。

```powershell
docker build -t ppee523/al-folio:local .
$env:AL_FOLIO_DOCKER_IMAGE = 'ppee523/al-folio:local'
docker compose up -d
Remove-Item Env:AL_FOLIO_DOCKER_IMAGE
```

## 更新内容

### 个人资料与头像

在 `_config.yml` 中修改 `first_name`、`middle_name`、`last_name` 和 `description` 等身份信息，在 `_pages/about.md` 修改简介、研究兴趣和头像文件名，在 `_data/socials.yml` 配置已获准公开的账号。把头像放在 `assets/img/` 后更新首页的 `profile.image`。如果同时更换网站图标，请更新 `icon` 和 `apple_touch_icon`。

变更公开姓名或邮箱时，同步检查首页与 `_data/cv.yml` 的联系方式。待确认资料包括其他公开账号、头像、VLA 实习机构和时间、奖项与荣誉、英文 PDF 简历，以及可公开的论文书目、仓库和项目素材。仅收录已经确认可公开的信息。

有真实新闻时，将 Markdown 放进 `_news/`，设定 `date` 和可选的 `inline: true`。在 `_pages/news.md` 去掉 `published: false`，再将首页的 `announcements.enabled` 设为 `true`。首页只展示已确认可公开的动态。

### Markdown 博客和 Obsidian

从 [POST_TEMPLATE.md](POST_TEMPLATE.md) 复制模板到 `_posts/YYYY-MM-DD-slug.md`，将日期、描述、分类和标签换成真实值。文件用 UTF-8。发布前检查日期，站点时区为 `Asia/Shanghai`。对于中文文章，可以设置 `lang: zh-CN`。正文保留 Markdown 标题层级，技术组件沿用主题原生能力。

- 分类是 Front Matter 的数组。建议沿用 `_config.yml` 的 `display_categories`，分类页和标签页在有文章时自动生成。
- 文章内目录用 `toc: { beginning: true }`，侧栏目录可改用 `toc: { sidebar: left }`。正文从二级标题开始。
- LaTeX 公式使用 `$$ ... $$`。独立段落中的公式作为块级公式，段落中的公式可作为行内公式。数学渲染由 MathJax 提供。
- 代码围栏使用 `python`、`cpp`、`bash` 或 `powershell` 语言标记。Rouge 生成高亮，主题提供代码复制按钮。
- 技术图可在 Front Matter 加入 `mermaid: { enabled: true }`，正文使用 `mermaid` 围栏。常规图放 `assets/img/posts/<slug>/`，使用 `relative_url` 和有意义的替代文本。表格可以直接使用 Markdown。
- 从 Obsidian 单篇手动复制已审核的 Markdown 与附件。将 `[[wikilink]]` 与 `![[image.png]]` 转成公开 URL 或标准 Markdown，检查嵌入、个人路径、图片元数据和引用权限，再预览并查看 Git diff。私人草稿留在 Obsidian。源仓库中的已跟踪文件均可能被公开读取。

### 论文与项目

在 `_bibliography/papers.bib` 添加已获准公开的条目，沿用文件开头的 Jekyll Front Matter。用标准 BibTeX 的 `title`、`author`、`year`、`journal` 或 `booktitle` 记录已确认元数据。已投稿条目可用 `@unpublished` 和 `note = {Submitted}`，外审状态获确认后可用 `Under Review`。已确认可用时填写 `pdf`、`code`、`website`、`arxiv`、`doi` 和 `preview`。相对 PDF 文件放在 `assets/pdf/`，相对缩略图文件放在 `assets/img/publication_preview/`。条目设置 `selected = {true}` 且将首页 `selected_papers` 设为 `true` 后出现在首页。

项目使用 `_projects/` 下的 Markdown 文件。填写 `title`、`description`、`permalink`、`importance`、`role`、`status`、`category` 和 `tags`，用 `selected: true` 选入首页。可选字段 `img` 接受公开图像路径，`repository` 接受确认过的公开代码仓库 URL。只有获准公开的实验结果才写入详情正文。Repositories 页保留 `_data/repositories.yml` 中逐项审核的 `github_repos` 白名单，账号由 `github_users` 管理。

### 简历

在 `_data/cv.yml` 的 `cv.sections` 维护教育、研究兴趣、科研和实习经历、精选项目和技术技能。奖项有可公开记录后再加 `Awards and Honors` 小节，可用 `bullet` 或 `label` / `details` 格式。英文 PDF 放在 `assets/pdf/cv.pdf` 后，取消 `_pages/cv.md` 中 `cv_pdf` 的注释。

## GitHub Pages 部署

此站点是用户级 Pages，`_config.yml` 使用 `url: https://ppee523.github.io` 和 `baseurl: ""`。采用 v1.2 的分支发布方式，构建 job 只读。发布 job 单独使用 `contents: write` 写入 `gh-pages`，保留产物分支历史。PR 仅运行构建。

1. 在本地审核重构分支、站点预览和待公开内容。将功能分支推送到 `origin` 后创建指向 `main` 的 PR，等构建通过再合并。
2. 在仓库的 **Actions** 标签页确认 Actions 已启用。检查 **Settings → Actions → General → Workflow permissions**。工作流已声明发布 job 的 `contents: write`，仓库或组织的策略需允许该 job 使用写权限。
3. 合并触发 **Deploy site**。确认 build 和 deploy 都通过并生成 `gh-pages`。也可在 **Actions → Deploy site → Run workflow** 中选择 `main`。
4. 在 **Settings → Pages → Build and deployment** 设置 **Source = Deploy from a branch**，**Branch = gh-pages**，**Folder = / (root)**，保存后查看 Pages 发布记录并打开 <https://ppee523.github.io/> 验证。
5. 如果 `gh-pages` 含 `.nojekyll`、Pages 来源正确且后续推送仍未触发 Pages 发布，检查 **Actions → pages build and deployment**。GitHub 限制 `GITHUB_TOKEN` 触发分支构建。遇到此情况可在 **Settings → Secrets and variables → Actions** 设置仓库 secret `PAGES_DEPLOY_TOKEN`，使用仅能访问本仓库、具备 `Contents: Read and write` 的细粒度令牌，再从 `main` 重跑发布工作流。

参考 [al-folio v1.2 安装指南](https://github.com/alshedivat/al-folio/blob/v1.2/docs/INSTALL.md) 和 [GitHub Pages 发布来源文档](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 排查与升级

- Docker 连接失败时，打开 Docker Desktop，等 `docker version` 同时列出 Client 和 Server。
- 端口冲突时，用 `Get-NetTCPConnection -LocalPort 8080,35729` 找到占用端口。HTTP 端口可通过 `AL_FOLIO_PORT` 修改。
- Jekyll 构建失败时，查看 `docker compose logs jekyll` 并执行生产构建命令以获取堆栈。检查 YAML 缩进、图像路径、Ruby 容器中的 `bundle check` 和站点的 `baseurl`。更新锁文件只在有意升级依赖时进行。
- 搜索、公式、Mermaid 和仓库卡片的部分资源由外部服务提供。浏览器开发者工具可以区分站内资源错误和第三方请求失败。Repositories 页始终保留直接 GitHub 链接。
- 从官方 Releases 选定稳定版本，在独立分支比较旧、新上游 tag 的改动。优先合并 `Gemfile`、`Gemfile.lock`、配置及发布流程的必要变更。对照 release notes 核对 gem 版本约束，更新模板版本记录。
- 在容器中执行 `bundle exec al-folio upgrade audit` 和 `bundle exec al-folio upgrade overrides audit`，审查报告并比较站点的 `assets/css/main.scss` 与新版主题入口。保留站点内容及 `@use "site";`。确认更新后的覆盖后执行 `bundle exec al-folio upgrade overrides accept assets/css/main.scss`，并提交 `.al-folio-overrides.yml`。完成生产构建后复查导航、主题切换、搜索、文章和项目页面，再合并。
