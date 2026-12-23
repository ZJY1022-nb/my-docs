# 上手指南

!!! info "实验档案"
    - **班级**：计算机科学与技术24计科4班
    - **姓名**：张瑾怡
    - **学号**：202403050435

本指南按“本地能预览、远程能构建、站点能访问”三个目标组织。开始之前，请确认已经安装 Git、Python 以及一个可用的浏览器。

## 1. 准备本地环境

在 Windows 上建议使用 Git for Windows 提供的 Git Bash 或 PowerShell。进入项目目录后，为 Python 创建独立的虚拟环境，避免不同项目的依赖互相影响。

```bash
cd /c/Users/Administrator/github-actions-lab/my-docs
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install mkdocs-material
```

安装完成后检查版本：

```bash
mkdocs --version
git --version
ssh -T git@github.com
```

最后一条命令用于验证 SSH 身份。看到 `successfully authenticated` 即表示密钥配对成功。GitHub 不提供交互式 shell，因此该命令返回后连接关闭属于正常现象。

## 2. 本地预览

在项目根目录运行：

```bash
mkdocs serve
```

浏览器访问 <http://127.0.0.1:8000>。修改 `docs/` 下的 Markdown 或 `mkdocs.yml` 并保存，页面会自动刷新。如果 8000 端口已被占用，可以改用 `mkdocs serve -a 127.0.0.1:8001`。

## 3. 严格模式构建

发布前先做一次与流水线一致的构建：

```bash
mkdocs build --strict
```

构建成功后，站点输出在 `site/` 目录。`--strict` 会把警告当作错误，能提前发现失效链接、缺失导航页等问题。由于 `site/` 是可重新生成的产物，它已经写入 `.gitignore`，不会被提交到 `main`。

## 4. 提交并触发部署

```bash
git status
git add mkdocs.yml docs
git commit -m "docs: 更新站点内容"
git push origin main
```

推送后打开仓库的 **Actions** 页面，选择 `Deploy MkDocs site` 工作流。一次成功的运行应依次完成：检出源码、安装 Python、安装 `mkdocs-material`、构建站点、把 `site/` 推送到 `gh-pages`。发布通常在几十秒内完成，首次访问或 CDN 缓存更新可能需要稍等。

## 5. 如何确认发布成功

- 在仓库首页切换到 `gh-pages` 分支，可以看到 `index.html`、`assets/`、`404.html` 等生成文件。
- Actions 运行详情里构建步骤和部署步骤均显示绿色对勾。
- 打开 <https://zjy1022-nb.github.io/my-docs/>，点击导航中的首页、关于、指南、API，四个页面都能正常打开。

## 6. 常见问题

| 现象 | 可能原因 | 处理方法 |
| --- | --- | --- |
| `Permission denied (publickey)` | 公钥没有添加到 GitHub，或 SSH 使用了错误的私钥 | 检查 `~/.ssh/config` 中的 `IdentityFile`，并用 `ssh -T git@github.com` 验证 |
| Actions 部署步骤提示 403 | 工作流令牌没有写入 `gh-pages` 的权限 | 在仓库 Settings → Actions → General 中设置读写权限，并保留工作流的 `permissions: contents: write` |
| 只改工作流文件后没有自动运行 | 推送事件的 `paths` 不包含该工作流文件 | 这是预期的过滤行为；可修改 `docs/` 或 `mkdocs.yml` 后一起推送，或手动运行工作流 |
| 页面 404 | 尚未完成第一次部署，或访问地址拼写错误 | 确认 Actions 成功且远端存在 `gh-pages`，注意仓库名大小写不改变 Pages 路径 |
| 本地构建有警告 | 导航引用了不存在的文件、链接失效等 | 根据报错位置修复 Markdown 或 `nav`，直到 `mkdocs build --strict` 通过 |
| `Set up Python` 提示没有匹配的依赖文件 | 启用了 `cache: pip`，但仓库中没有 `requirements.txt` 或 `pyproject.toml` | 删除该缓存选项，继续用 `pip install mkdocs-material` 安装；或者补充依赖清单后再启用缓存 |
