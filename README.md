# my-docs

张瑾怡（学号：202403050435，计算机科学与技术24计科4班）的《开源软件开发》实验七项目：使用 MkDocs Material 编写静态技术文档，再由 GitHub Actions 自动构建并部署到 GitHub Pages。

- 在线文档：<https://zjy1022-nb.github.io/my-docs/>
- 源码分支：`main`（Markdown、站点配置、工作流）
- 发布分支：`gh-pages`（由工作流自动生成的静态站点）
- 工作流文件：`.github/workflows/deploy.yml`

## 本地预览

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install mkdocs-material
mkdocs serve
```

## 构建检查

```bash
mkdocs build --strict
```

推送到 `main` 后，只要改动涉及 `docs/**` 或 `mkdocs.yml`，工作流就会重新构建并更新 `gh-pages`。
