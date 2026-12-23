# jeiao.com

个人主页。用 Hugo + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题搭建，托管在 GitHub Pages。

推送到 `main` 分支后，GitHub Actions 会自动构建并发布，一两分钟生效。

## 怎么改内容

都在 GitHub 网页上编辑文件后提交（打开文件 → 点右上角的铅笔图标 → Commit changes）。

- 首页的头像、名字、介绍、联系图标：头像文件是 `static/avatar.jpg`（替换同名文件即可）；名字、介绍改 `hugo.yaml` 里的 `params.homeInfoParams`；联系图标改 `params.socialIcons`。
- “关于”页：改 `content/about.md`。
- 加文章：在 `content/posts/` 新建一个英文文件名的 `.md`，开头照抄 `content/posts/hello-world.md` 顶部 `---` 之间的几行；`date` 要写成带时区的格式（例如 `2026-12-23T10:00:00+08:00`）；`draft: true` 的文章不会发布；文件名就是网址。
- 文章标题下方有“编辑”链接，点了直接进 GitHub 编辑页。
- 怎么确认发布成功：仓库的 Actions 页面出现绿勾。

## 目录结构

| 路径 | 说明 |
|---|---|
| `hugo.yaml` | 站点配置：首页文案、菜单、主题参数 |
| `content/` | 页面和文章（`about.md`、`posts/`、`search.md`、`archives.md`） |
| `static/` | 原样发布的静态文件（`CNAME`、`.nojekyll`、图标与头像文件） |
| `i18n/` | 界面文案中文翻译 |
| `themes/PaperMod/` | PaperMod 主题整包（不要手改） |
| `.github/workflows/gh-pages.yml` | 自动构建发布的工作流 |

## 主题

[PaperMod](https://github.com/adityatelange/hugo-PaperMod)（MIT 协议），整包放在 `themes/PaperMod/`，固定在提交 `2ede2cd`（2026-12-20）。不要直接改这个目录里的文件，升级时整包替换。

## 回退

想退回原来的 Hello World 页面：撤销相关提交后，在仓库 **Settings → Pages** 里把 Source 切回 “Deploy from a branch”。

## 域名与解析（阿里云云解析）

| 主机记录 | 类型 | 记录值 |
|---|---|---|
| @ | A | 185.199.108.153 |
| @ | A | 185.199.109.153 |
| @ | A | 185.199.110.153 |
| @ | A | 185.199.111.153 |
| www | CNAME | mingj.github.io |

来源：GitHub 官方文档 “Managing a custom domain for your GitHub Pages site”。

域名的 DNS 服务器（NS）必须是云解析分配的 `dns31.hichina.com` 和 `dns32.hichina.com`，否则上面的记录不生效。2026-12-21 已从 DNSPod 改到这里。

## 本机

本机不需要装 Hugo，构建全部在 GitHub 上完成。
