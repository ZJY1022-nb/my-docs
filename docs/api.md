# API 参考

!!! info "实验档案"
    - **班级**：计算机科学与技术24计科4班
    - **姓名**：张瑾怡
    - **学号**：202403050435

本页整理与实验仓库相关的 GitHub REST API。这里的接口由 GitHub 提供，本站只做只读查询说明；所有示例均以公开仓库 `ZJY1022-nb/my-docs` 为例，无需在文档中保存任何访问令牌。

## 基础约定

| 项目 | 值 |
| --- | --- |
| Base URL | `https://api.github.com` |
| 数据格式 | JSON |
| 推荐请求头 | `Accept: application/vnd.github+json` |
| 推荐用户代理 | `User-Agent: my-docs-reader` |
| 时间格式 | ISO 8601，例如 `2026-12-23T01:20:30Z` |

未认证请求受较低的小时限额约束；携带令牌可以提升限额，但令牌属于敏感凭据，只能保存在本地环境变量或密钥存储中，不能提交到仓库。

## 1. 查询仓库信息

**请求**

```http
GET /repos/{owner}/{repo}
```

**示例**

```bash
curl -L -H "Accept: application/vnd.github+json" \
  -H "User-Agent: my-docs-reader" \
  https://api.github.com/repos/ZJY1022-nb/my-docs
```

**常用响应字段**

| 字段 | 含义 |
| --- | --- |
| `full_name` | 仓库全名 `ZJY1022-nb/my-docs` |
| `private` | 是否为私有仓库，本实验应为 `false` |
| `default_branch` | 默认分支，通常是 `main` |
| `html_url` | 浏览器访问的仓库地址 |
| `homepage` | 可选的站点主页地址 |

## 2. 查询分支列表

**请求**

```http
GET /repos/{owner}/{repo}/branches?per_page=100
```

**示例**

```bash
curl -sS -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/ZJY1022-nb/my-docs/branches?per_page=100"
```

响应数组中的每个元素包含 `name` 和 `commit.sha`。首次部署成功后，列表中应同时出现 `main` 和 `gh-pages`：前者保存源码，后者保存构建产物。

## 3. 查询工作流运行记录

**请求**

```http
GET /repos/{owner}/{repo}/actions/workflows/{workflow_id}/runs
```

其中 `workflow_id` 可以使用工作流文件名 `deploy.yml`。常用查询参数如下：

| 参数 | 说明 |
| --- | --- |
| `branch=main` | 只看 `main` 分支触发的运行 |
| `status=success` | 按状态筛选，也可使用 `failure`、`in_progress` 等值 |
| `per_page=5` | 每页返回条数，最大 100 |
| `page=1` | 页码，从 1 开始 |

**示例**

```bash
curl -sS -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/ZJY1022-nb/my-docs/actions/workflows/deploy.yml/runs?branch=main&per_page=5"
```

**关键字段**

```json
{
  "total_count": 1,
  "workflow_runs": [
    {
      "id": 12345678901,
      "name": "Deploy MkDocs site",
      "event": "push",
      "status": "completed",
      "conclusion": "success",
      "head_branch": "main",
      "run_number": 1,
      "html_url": "https://github.com/ZJY1022-nb/my-docs/actions/runs/..."
    }
  ]
}
```

上面的数值仅用于说明字段类型，实际值以接口返回为准。`conclusion` 为 `success` 才表示构建与部署作业全部成功；`status` 为 `queued` 或 `in_progress` 时应继续等待。

## 4. 列出指定分支的文件

**请求**

```http
GET /repos/{owner}/{repo}/contents/{path}?ref=main
```

**示例：查看文档目录**

```bash
curl -sS -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/ZJY1022-nb/my-docs/contents/docs?ref=main"
```

目录接口返回对象数组，`name` 是文件名，`type` 为 `file`，`download_url` 可用于获取原始内容。若省略 `ref`，默认读取仓库的默认分支。

## 状态码与排查

| 状态码 | 含义 | 排查建议 |
| --- | --- | --- |
| `200 OK` | 请求成功 | 解析 JSON 响应 |
| `301` | 资源位置变更 | 使用 `curl -L` 跟随重定向 |
| `403 Forbidden` | 被拒绝访问或触发速率限制 | 查看响应头和 `documentation_url`，不要立即循环重试 |
| `404 Not Found` | 仓库、分支或文件不存在 | 检查所有者、仓库名、路径和大小写；私有资源未认证时也会返回 404 |
| `422 Unprocessable Entity` | 参数格式不合法 | 检查查询参数和请求方法 |

## 相关链接

- GitHub REST API 官方文档：<https://docs.github.com/rest>
- 本实验仓库：<https://github.com/ZJY1022-nb/my-docs>
- 本站首页：<https://zjy1022-nb.github.io/my-docs/>
