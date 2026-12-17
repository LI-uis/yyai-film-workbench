# 上传到 GitHub 指南

仓库目录已整理好：`yyai-film-workbench-github/`（本文件所在目录），可直接上传。

## 方式一：网页上传（最简单，无需 git / 无需命令行工具）

1. 打开 https://github.com → 登录 → 点右上角 **「+」→「New repository」**。
2. 填仓库信息：
   - Repository name：`yyai-film-workbench`（或你喜欢的名字）
   - Description：YYai影视工作台 · WorkBuddy 插件：剧本转分镜与 AI 提示词
   - 选 **Public**（公开）或 **Private**（私有）
   - **不要**勾选 "Add a README file" / "Add a LICENSE"（我们已有，避免冲突）
   - 点 **Create repository**。
3. 进入新仓库页面，点 **「Add file」→「Upload files」**。
4. 把 `yyai-film-workbench-github/` 里的**全部内容**（顶层文件 + `yy-ai-film-workbench/` 文件夹）拖进去：
   - `.gitignore`、`LICENSE`、`README.md`、`marketplace.json`、`上传GitHub指南.md`
   - `yy-ai-film-workbench/` 整个文件夹（保留内部目录结构）
5. 点 **Commit changes** 完成。

> 也可以直接用打包好的 `yyai-film-workbench-github-ready.zip`：先在本机解压，再把解压出的文件夹内容按上面步骤拖进去。（GitHub 网页版不支持直接上传 zip 并自动解压。）

## 方式二：命令行上传（需要 git）

当前 Mac 的 git 因缺少 Xcode 命令行工具不可用。若已装好，可执行：

```bash
cd yyai-film-workbench-github
git init
git add .
git commit -m "Initial release: YYai Film & TV Workbench v1.0.0"
git branch -M main
git remote add origin https://github.com/<你的用户名>/yyai-film-workbench.git
git push -u origin main
```

安装 git：执行 `xcode-select --install`，或用 Homebrew `brew install git`。

## 上传前已做的整理

- ✅ 排除了 `.DS_Store`、图标缓存等垃圾文件
- ✅ 补齐 `README.md`（仓库说明）、`LICENSE`（MIT）、`.gitignore`
- ✅ `marketplace.json` 改成通用名字 `yyai-film-workbench-marketplace`
- ✅ 核心技能文件与原包逐字节一致（SHA-256 校验通过）
- ✅ 无个人路径、无密钥、无敏感信息

## 上传后别人怎么安装

见仓库 README 的「安装到 WorkBuddy」一节：把仓库地址作为市场源添加，或把 `skills/script-to-storyboard/` 复制到 `~/.workbuddy/skills/`。
