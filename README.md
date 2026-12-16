# my-docs

本项目是《开源软件开发》课程实验七的 MkDocs 静态文档站点，使用 Markdown 编写首页、关于、指南和 API 参考四个页面，并通过 GitHub Actions 自动构建、部署到 GitHub Pages（gh-pages 分支）。

网站地址：https://XiaPu-a11y.github.io/my-docs/

## 目录结构

- `docs/`：Markdown 文档源文件
- `mkdocs.yml`：MkDocs 站点配置
- `.github/workflows/deploy.yml`：自动构建与部署工作流

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
mkdocs build
```