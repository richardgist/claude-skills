---
name: github-uploader
description: 将本地项目一键上传到 GitHub 的自动化工作流。当用户需要将本地代码/笔记上传到 GitHub、创建新的 GitHub 仓库、或者说"上传到 GitHub"、"推送到 GitHub"、"创建 GitHub 仓库"时，应使用此技能。
---

# GitHub Uploader

将本地项目自动化上传到 GitHub 的完整工作流。

## 触发条件

当用户提到以下关键词时激活：
- "上传到 GitHub"、"推送到 GitHub"
- "创建 GitHub 仓库"、"同步到 GitHub"
- "git 上传"、"代码托管"

## 工作流程

### Step 1: Git 仓库初始化

检查项目是否已有 Git 仓库：

```bash
git status
```

如果未初始化，执行：

```bash
git init
```

### Step 2: 创建 .gitignore

根据项目类型创建合适的 `.gitignore` 文件。常见配置：

**通用配置：**
```
# OS files
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/
*.swp

# Dependencies
node_modules/
__pycache__/
*.pyc
```

**Obsidian 项目：**
```
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/plugins/
.obsidian/community-plugins.json
.trash/
```

### Step 3: 初始提交

```bash
git add .
git commit -m "Initial commit"
```

### Step 4: 检查 GitHub CLI

检查是否安装 GitHub CLI：

```bash
gh --version
```

或使用完整路径（Windows）：

```bash
"C:\Program Files\GitHub CLI\gh.exe" --version
```

**如果未安装：**

提示用户安装：
- Windows: `winget install --id GitHub.cli -e`
- macOS: `brew install gh`
- Linux: 参考 https://cli.github.com/

安装后可能需要重启终端让 PATH 生效。

### Step 5: GitHub 登录

检查登录状态：

```bash
gh auth status
```

如果未登录，引导用户执行：

```bash
gh auth login
```

推荐选择：
1. `GitHub.com`
2. `SSH` 或 `HTTPS`
3. `Login with a web browser`（最简单）

或使用 Personal Access Token（需要 `repo`, `read:org`, `admin:public_key` 权限）。

### Step 6: 创建仓库并推送

一条命令完成创建和推送：

```bash
gh repo create <repo-name> --private --source=. --remote=origin --push
```

参数说明：
- `--private`: 创建私有仓库（改为 `--public` 创建公开仓库）
- `--source=.`: 使用当前目录作为源
- `--remote=origin`: 设置远程名称
- `--push`: 自动推送代码

### Step 7: 确认结果

命令成功后会输出仓库 URL，格式如：
```
https://github.com/<username>/<repo-name>
```

## 常见问题处理

### gh 命令找不到

Windows 上 GitHub CLI 安装后可能未加入 PATH，使用完整路径：

```bash
"C:\Program Files\GitHub CLI\gh.exe" <command>
```

或手动添加到 PATH。

### remote origin 已存在

如果已有 remote，先删除再添加：

```bash
git remote remove origin
gh repo create <repo-name> --private --source=. --remote=origin --push
```

### 认证失败

重新登录：

```bash
gh auth logout
gh auth login
```

## 输出示例

成功上传后的典型输出：

```
✓ Created repository <username>/<repo-name> on GitHub
✓ Added remote https://github.com/<username>/<repo-name>.git
branch 'master' set up to track 'origin/master'.
To github.com:<username>/<repo-name>.git
 * [new branch]      HEAD -> master
```
