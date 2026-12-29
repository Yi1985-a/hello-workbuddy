# hello-workbuddy

我的第一个 GitHub 仓库，用于熟悉 Git / GitHub 的完整协作流程。

## 这个仓库是干什么的

不是要写什么正经项目，而是把「一个人在自己电脑上改代码」和「一群人围绕代码协作」这两件事之间的桥走一遍。

> **在线预览**：<https://yi1985-a.github.io/hello-workbuddy/>
> 页面源码在 `docs/` 目录，由 GitHub Pages 托管。走完之后，下面这些概念你会有肌肉记忆：

- 仓库（Repository）是什么
- 提交（commit）在记录什么
- 分支（branch）为什么能让人并行干活而不互相踩脚
- Pull Request 为什么是协作的核心
- Issue 怎么把「想法」变成「可追踪的任务」

## 当前进度

- [x] 创建仓库
- [x] 写第一份 README
- [x] 提交第一个 Issue
- [x] 开第一条分支
- [x] 提第一个 Pull Request
- [x] 合并进 main

> 第一个 PR：[#1](https://github.com/Yi1985-a/hello-workbuddy/pull/1) —— 从 `feature/update-readme` 合入 `main`。

## 常用命令速查

```bash
git clone git@github.com:Yi1985-a/hello-workbuddy.git   # 拉到本地
git checkout -b feature/first-change                    # 开分支
git add . && git commit -m "说明这次改了什么"            # 提交
git push -u origin feature/first-change                 # 推上去
```

提 PR、评审、合并这几步在网页上做更直观。

## 几条踩过的坑

1. **别提交密钥。** 密码、token、私钥一旦推上去，即使立刻删掉，commit 历史里仍然能翻出来，爬虫几分钟内就会抓走。
2. **提交信息写清楚。** 半年后回头看 `update`、`fix bug` 这种信息，等于什么都没说。
3. **一个提交只做一件事。** 把「改格式」和「改逻辑」混在一个 commit 里，出问题时没法回滚其中一半。
4. **分支名带语义。** `feature/xxx`、`fix/xxx`、`docs/xxx` 比 `test1`、`new` 有用得多。

## 说明

本仓库由 [WorkBuddy](https://www.workbuddy.cn) 协助搭建，内容用于学习记录。
