# alexsunlee.github.io

[English](./README.md) | 简体中文

Alex的学习空间：AI 开源项目架构拆解与演讲笔记，项目拆解配有 PPT。

在线阅读：<https://alexsunlee.github.io/zh/>

## 语言

站点是中英双语的。默认语言是英文，放在根路径；中文放在 `/zh/` 下。每个页面右上角都有一个切换链接，指向另一种语言的同一页。

```
content/
├── index.md                  # 英文首页
├── guestbook.md
├── projects/                 # 项目拆解（笔记 + PPT）
│   ├── ponytail.md
│   └── ponytail.pptx
├── talks/                    # 演讲与文章
└── zh/                       # 同样的目录结构，中文版
    ├── index.md
    ├── guestbook.md
    ├── projects/
    └── talks/
```

同一篇笔记在两种语言下用同一个文件名，例如 `content/projects/ponytail.md` 和 `content/zh/projects/ponytail.md`。每个文件要写三样东西：

- `title`：该语言下的页面标题（文件名只决定网址）
- `lang`：`en` 或 `zh`
- 正文第一行是指向另一种语言的链接：`<p class="lang-switch"><a href="/projects/ponytail">English</a></p>`

界面文字（搜索、目录、日期）跟随站点语言设置 `en-US`。中文页面上几处看得见的标签，在 `quartz/styles/custom.scss` 里改成了中文。

原来的中文网址仍然可用：中文页面在 `aliases` 里列出了旧路径，Quartz 会为每个旧路径生成跳转页。

## 更新内容

笔记放在 `content/`（Obsidian 语法：双链、callout、mermaid 都支持）。新增笔记时，两种语言各放一份，并在两种语言的首页和目录页各加一张卡片。

```bash
npm ci
npx quartz build --serve   # 本地预览 http://localhost:8080
git add content && git commit -m "update notes" && git push   # push 到 main 后自动部署
```

站点由 [Quartz](https://quartz.jzhao.xyz) 生成（MIT），GitHub Actions 构建并发布到 GitHub Pages。
