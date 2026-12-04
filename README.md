# Ingot website publishing / Ingot 官网发布

The canonical website source is [Ingot](https://github.com/liuweichaox/Ingot). This repository publishes its combined static website and documentation using GitHub Actions. / 唯一网站源码位于 Ingot 主仓库；本仓库通过 GitHub Actions 发布组合官网与文档站。

Configure Settings → Pages → Source → GitHub Actions. Preserve the existing custom domain and DNS configuration. The workflow builds from Ingot main on manual dispatch and daily schedule. / 在 Pages 设置中选择 GitHub Actions，保留现有域名和 DNS；工作流支持手动发布及每日同步。

The old static export remains in Git history and the repository tree for rollback; it is not included in the new Actions artifact. / 旧静态产物保留在仓库及历史中供回滚，不进入新版发布产物。

The combined site keeps documentation under /docs/. Independent docs.ingotstack.com hosting requires separate configuration; this workflow does not change that domain. / 组合站文档位于 /docs/，独立文档域名须另行配置，本工作流不修改该域名。
