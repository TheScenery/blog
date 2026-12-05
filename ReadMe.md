# TheScenery — 个人门户

> 在代码与模型之间，造一点风景。

这是 TheScenery 的个人门户源码：首页是身份与入口，博客是长期笔记，另一个世界是
[AGENTIC WORLD](https://agentic-world.thescenery.top)——一个用模型生成影像、动态和小游戏，
再自己策展、归档、搭出来的小世界。

## 技术栈

- [Hugo](https://gohugo.io/) 0.156+，无前端框架、无构建依赖
- 手写主题 `themes/thescenery-portal`：深黑底、酸性绿、大字排版、mono 标签
- 文章是普通 Markdown，放在 `content/posts/`
- 首页的「世界还在长」区块从 `data/agentic_world.json` 读取，由脚本从 my-agentic-world 同步

## 目录

```text
content/posts/                    文章
themes/thescenery-portal/         新门户主题
  layouts/                        模板
  static/css/portal.css           设计系统与页面样式
  static/js/portal.js             交互（导航、滚动揭示、阅读进度、复制代码）
data/agentic_world.json           从 AGENTIC WORLD 同步的作品索引
static/images/agentic-world/      同步过来的封面
scripts/sync-agentic-world.mjs    同步脚本
```

## 本地开发

```bash
brew install hugo
hugo server -D        # http://localhost:1313
# 或者
npm run dev
```

> CI 使用 Hugo 0.171.0；本地跟随 brew 安装的最新版即可。

## 写文章

```bash
hugo new posts/my-new-post.md
```

文章 front matter 里的 `draft: true` 不会出现在线上。图片放在 `static/images/`，Markdown 里写
`/images/xxx.png` 即可，主题会自动处理子路径部署。

## 同步 AGENTIC WORLD

先在 `../my-agentic-world` 里构建：

```bash
cd ../my-agentic-world && npm run build
cd ../blog && npm run sync:world
```

脚本会更新 `data/agentic_world.json`，并把首页用到的封面复制到
`static/images/agentic-world/`。

## 发布

推送到 `release` 分支，GitHub Actions 会构建并发布到 GitHub Pages：

```bash
git push origin master:release
```

### 关于 /blog/ 路径

`static/blog/index.html` 是一个跳转页：域名切到 `blog` 仓库根路径后，旧的
`/blog/` 链接会自动回到首页。

### 关于根域名

当前 `home.thescenery.top` 仍由旧仓库 `TheScenery.github.io` 提供，blog 仓库的 Pages
地址是 `home.thescenery.top/blog/`。如果想让这个门户接管根域名：

1. 在 `TheScenery.github.io` 仓库的 Settings → Pages 里移除 custom domain；
2. 在 `TheScenery/blog` 仓库的 Settings → Pages 里设置 custom domain `home.thescenery.top`；
3. 确认 DNS 的 CNAME 仍指向 `thescenery.github.io`，再推送 `release`。
