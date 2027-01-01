# hello-workbuddy · 个人主页与学习笔记

这是 **Yi1985-a** 的个人主页源码仓库，用来记录 Git / GitHub、英语学习与 AI 工具实践，并介绍政府 AI 审计工作台的产品思路。

页面是纯静态 HTML/CSS，不需要安装依赖或执行构建。

**在线预览：** <https://yi1985-a.github.io/hello-workbuddy/>

## 页面内容

- **关于我**：审计工作方向与近期在做的事。
- **学习笔记**：Git / GitHub 协作流程、英语学习和 AI 工具使用心得。
- **政府 AI 审计工作台**：介绍工作台的业务范围、处理流程、模型能力与人工核实边界。

> 本仓库只包含个人主页和工作台介绍页，不包含政府 AI 审计工作台的应用程序、模型代码或真实审计数据。AI 输出仅作为待核实疑点，不能直接作为审计结论。

## 两个仓库的分工

| 仓库 | 可见性 | 用途 | 线上页面来源 |
| --- | --- | --- | --- |
| [Yi1985-a/hello-workbuddy](https://github.com/Yi1985-a/hello-workbuddy) | 公开 | 正式主页源码，持续维护和更新 | 是 |
| `Yi1985-a/hello-workbuddy-private-backup` | 私有 | 保存公开仓库的文件快照，作为备份 | 否 |

- GitHub Pages 只从公开仓库的 `main` 分支 `docs/` 目录发布。
- 私有备份没有启用 Pages，修改它不会更新线上主页。
- 两个仓库的提交历史彼此独立；更新公开主页后，需要单独同步私有备份，不能视为自动镜像。

## 目录结构

```text
hello-workbuddy/
├── README.md
├── .gitignore
└── docs/
    └── index.html
```

`docs/index.html` 同时包含页面内容和内嵌样式，发布时不需要额外资源。`.gitignore` 用于阻止环境变量、密钥、日志和常见构建产物被误提交。

## 本地预览

可以直接用浏览器打开 `docs/index.html`，也可以在仓库根目录启动任意静态文件服务器。例如：

```bash
python -m http.server 8000 --directory docs
```

然后访问 <http://localhost:8000/>。

## 修改与发布

建议先在分支上修改，再通过 Pull Request 合入 `main`：

```bash
git clone https://github.com/Yi1985-a/hello-workbuddy.git
cd hello-workbuddy
git checkout -b docs/update-home
# 编辑 docs/index.html
git add docs/index.html
git commit -m "docs: 更新主页内容"
git push -u origin docs/update-home
```

合并进公开仓库的 `main` 后，GitHub Pages 会自动从 `main/docs` 重新构建并发布。

## 维护约定

- 公开仓库是唯一正式版本；私有备份只保存文件快照。
- 不提交密码、Token、私钥、真实审计材料或其他敏感数据。
- 提交信息说明具体改动；一次提交只完成一件事。
- 修改页面后同时检查桌面端与手机端显示效果。

## 学习记录

仓库历史保留了从创建仓库、写 README、开分支、提 Issue 和 Pull Request，到启用 GitHub Pages 的完整实践过程。早期 Git 学习流程由 [WorkBuddy](https://www.workbuddy.cn) 协助搭建，后续内容持续更新。
