# JupyterLab

JupyterLab 相关项目与工具集合。

## 包含的子项目

### [jupyterhub-idle-culler](./jupyterhub-idle-culler) (v1.2.1)

JupyterHub 官方 idle culler 服务，用于自动清理空闲或超时的用户 notebook 服务器，释放集群资源。通过 JupyterHub REST API 定期检查并关闭不活跃的服务器。

关键特性：
- 基于 `last_activity` 的空闲超时 cull（`--timeout`，默认 600s）
- 基于 server 总运行时间的强制 cull（`--max-age`，默认禁用）
- 支持 named server 和 default server
- 可选的用户级 cull（`--cull-users`）
- 并发控制（`--concurrency`，默认 10）
- 支持 JupyterHub 2.0+ 分页 API 和 RBAC

详细分析笔记见 [jupyterhub-idle-culler-notes.md](./jupyterhub-idle-culler-notes.md)。

## 资源

- [JupyterLab 官网](https://jupyter.org/)
- [JupyterLab GitHub](https://github.com/jupyterlab/jupyterlab)
- [JupyterHub GitHub](https://github.com/jupyterhub/jupyterhub)
