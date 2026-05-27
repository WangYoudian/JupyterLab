# JupyterHub Idle Culler 源码分析与行为逻辑

> 基于 jupyterhub-idle-culler v1.2.1 源码分析
> 仓库：https://github.com/jupyterhub/jupyterhub-idle-culler

---

## 目录

- [一、整体架构与流程](#一整体架构与流程)
- [二、核心行为逻辑](#二核心行为逻辑)
  - [1. 服务器级 cull（handle_server）](#1-服务器级-cullhandle_server)
  - [2. 用户级 cull（handle_user）](#2-用户级-cullhandle_user)
  - [3. 并发控制](#3-并发控制)
  - [4. 分页支持](#4-分页支持)
- [三、关键参数列表](#三关键参数列表)
- [四、数据模型与 API 链路](#四数据模型与-api-链路)
  - [1. API 请求序列](#1-api-请求序列)
  - [2. user model 关键字段](#2-user-model-关键字段)
  - [3. server_name 的作用](#3-server_name-的作用)
  - [4. last_activity 更新与 cull 的关系](#4-last_activity-更新与-cull-的关系)
- [五、JupyterHub 2.0+ RBAC Scopes](#五jupyterhub-20-rbac-scopes)
  - [API 操作 → Scope 映射](#api-操作--scope-映射)
  - [scope 缺失的影响](#scope-缺失的影响)
  - [推荐配置](#推荐配置)
- [六、自定 cull 逻辑（v1.4.x+）](#六自定-cull-逻辑v14x)
- [七、v1.2.1 vs v1.4.x 关键差异](#七v121-vs-v14x-关键差异)
- [八、注意事项](#八注意事项)

---

## 一、整体架构与流程

```
启动
  │
  ├─ 立即执行一次 cull()
  │    ├─ GET / → 获取 Hub 版本，判断是否支持 state 过滤（>= 1.3.0）
  │    ├─ GET /users?state=ready （及 ?state=inactive）→ 拉取用户列表
  │    │
  │    ├─ 对每个 user → handle_user()
  │    │    └─ 遍历 user["servers"] 字典
  │    │         ├─ key=""        → default server
  │    │         └─ key="xxx"     → named server
  │    │
  │    │         └─ handle_server(user, server_name, server, max_age, inactive_limit)
  │    │              ├─ pending?        → 跳过
  │    │              ├─ not ready?      → 跳过
  │    │              ├─ inactive >= timeout? → DELETE 服务器
  │    │              ├─ age >= max_age?      → DELETE（无视活跃度）
  │    │              └─ 以上都不满足         → 保留
  │    │
  │    └─ 如果 cull_users=true 且所有服务器已停
  │         └─ user 超时/超龄 → DELETE /users/{name}
  │
  └─ PeriodicCallback(cull_every 秒)
       └─ 重复以上流程
```

---

## 二、核心行为逻辑

### 1. 服务器级 cull（`handle_server`）

```python
# 路径：line 171-290
# 对每台 server 独立判断
```

#### 跳过条件
- **pending 中**的 server（正在启动/停止）→ 不 cull，打 warning 日志
- **not ready** 的 server（未就绪且无 URL）→ 不 cull

#### Cull 判断（两个条件任一满足即触发）

| 条件 | 计算方式 | 参数 |
|---|---|---|
| **空闲超时** | `now - server["last_activity"] >= inactive_limit` | `--timeout`（默认 600s=10min） |
| **最大年龄** | `now - server["started"] >= max_age` | `--max-age`（默认 0=禁用） |

`max_age=0` 时，整个 max_age 判断块被跳过（`if max_age and not should_cull:` 直接为 False），server 运行多久都不会因为年龄被 cull。

#### default server vs named server 的差异

**v1.2.1 中：没有区别对待。** 所有服务器使用同一套判断逻辑，不会因为它是 default 或 named 就跳过。

```python
should_cull = (
    inactive is not None and inactive.total_seconds() >= inactive_limit
)
```

后续版本（1.4.x）才引入了 `cull_named_servers` / `cull_default_servers` 独立开关。

#### 执行 cull（DELETE）

| server 类型 | API 路径 | 备注 |
|---|---|---|
| default server（`server_name == ""`） | `DELETE /users/{name}/server` | 直接停止 |
| named server（`server_name != ""`） | `DELETE /users/{name}/servers/{name}` | 可选 body: `{"remove": true}` |

`remove_named_servers` 参数的含义：
- `False`（默认）→ 仅停止 named server，保留记录，用户可一键重启
- `True` → 停止并彻底删除，用户需重新创建

返回 HTTP 202 → 服务器停止缓慢，标记为 False，避免同时 cull user。

### 2. 用户级 cull（`handle_user`，仅 `--cull-users=true` 时）

条件：
1. 该用户的 **所有 server 都已停止**
2. 用户空闲超时（`now - user["last_activity"] >= inactive_limit`）
3. 管理员豁免控制：`--cull-admin-users`（默认 True，即管理员也被 cull）
4. 或用户创建时间超过 `--max-age`

满足条件 → `DELETE /users/{name}`

### 3. 并发控制

通过 `asyncio.Semaphore(concurrency)` 限制并发请求数（默认 10），防止大量 DELETE 请求压垮 Hub。

### 4. 分页支持

通过 `Accept: application/jupyterhub-pagination+json` 头启用 JupyterHub 2.0 分页 API，通过 `_pagination.next.url` 逐页获取。

---

## 三、关键参数列表

| 参数 | 默认值 | 作用 |
|---|---|---|
| `--timeout` | 600s (10min) | 空闲超时阈值 |
| `--max-age` | 0 (禁用) | 服务器/用户最大存活时间，超时强制杀死（无视活跃度） |
| `--cull-every` | timeout/2 | 检查间隔（秒） |
| `--cull-users` | False | 是否同时清理用户（tmpnb 场景） |
| `--cull-admin-users` | True | 管理员是否也被 cull |
| `--remove-named-servers` | False | named server 停止后是否彻底删除（而非仅停止） |
| `--concurrency` | 10 | 并发请求数 |
| `--ssl-enabled` | False | 是否启用 TLS |
| `--api-page-size` | 0 | 分页大小（0=使用服务端默认） |

---

## 四、数据模型与 API 链路

### 1. API 请求序列

| 顺序 | API 请求 | 用途 |
|---|---|---|
| 1 | `GET /` | 获取 Hub 版本 |
| 2 | `GET /users?state=inactive` | （仅 cull_users 时）获取无运行中服务器的空闲用户 |
| 3 | `GET /users?state=ready` | 获取所有有运行中服务器的用户（分页） |
| 4 | `DELETE /users/{name}/server` | 停止 default server |
| 5 | `DELETE /users/{name}/servers/{name}` | 停止 named server |
| 6 | `DELETE /users/{name}` | 删除用户（仅 cull_users 时） |

### 2. user model 关键字段

```python
user = {
    "name": "alice",              # 用户名
    "admin": False,               # 是否管理员
    "server": "/user/alice/",     # default server URL（如有）
    "pending": None,              # pending 状态
    "last_activity": "...",       # 最后活跃时间（ISO8601）
    "created": "...",             # 创建时间
    "servers": {                  # 该用户的所有 server
        "": {                     # 空字符串 key = default server
            "name": "",
            "last_activity": "...",
            "started": "...",
            "pending": None,
            "ready": True,
            ...
        },
        "my-named-server": {      # 非空 key = named server
            "name": "my-named-server",
            "last_activity": "...",
            "started": "...",
            ...
        },
    },
}
```

### 3. server_name 的作用

`server_name` 是 `user["servers"]` 字典的 key，在 handle_server 中决定：

- **日志标识**：`""` → `"alice"`，`"my-named"` → `"alice/my-named"`
- **DELETE 路径**：`""` → `/users/alice/server`，`"my-named"` → `/users/alice/servers/my-named`

### 4. last_activity 更新与 cull 的关系

每个 server 的 `last_activity` 互相独立。更新特定 named server 的 `last_activity` 只会影响该 server 的 cull 判断：

```
更新 serverA.last_activity → serverA 的 inactive 变小 → serverA 不会被 cull
serverB.last_activity 不变  → serverB 照常被 cull
```

注意：culler 在每次周期开始时会一次性 `fetch_paginated` 拉取所有数据的快照，后续判断都基于这份快照。更新操作需要在下一个周期开始前完成才会生效。

---

## 五、JupyterHub 2.0+ RBAC Scopes

culler 使用 API Token 与 Hub 通信，需要以下 scopes 才能获取完整的用户/服务器信息并执行 cull 操作。

### API 操作 → Scope 映射

| API | 所需 Scope |
|---|---|
| `GET /` | `read:hub` |
| `GET /users` | `list:users` + `read:users` + `read:servers` |
| `DELETE /users/{name}/server` | `delete:servers` |
| `DELETE /users/{name}/servers/{name}` | `delete:servers` |
| `DELETE /users/{name}` | `delete:users` |

### scope 缺失的影响

| 缺失 scope | 现象 |
|---|---|
| `list:users` | `GET /users` 返回空或 403 |
| `read:users` | 无法读取用户信息 |
| `read:servers` | 拉到的 user model 中 `servers` 字典为空，culler 看不到任何 server |
| `delete:servers` | culler 判断应该 cull，但 DELETE 返回 403 |

### 推荐配置

**方式一：admin 模式（简单）**
```python
c.JupyterHub.services = [{
    'name': 'idle-culler',
    'admin': True,
    'command': [...],
}]
```

**方式二：精细 scope 控制（推荐）**
```python
c.JupyterHub.services = [{
    'name': 'idle-culler',
    'api_token': '...',
    'command': [...],
}]

c.JupyterHub.load_roles = [{
    'name': 'idle-culler-role',
    'scopes': [
        'list:users',
        'read:users',
        'read:servers',
        'read:users:activity',
        'delete:servers',
        'delete:users',     # 如果启用 cull_users
    ],
    'services': ['idle-culler'],
}]
```

---

## 六、自定 cull 逻辑（v1.4.x+）

v1.2.1 中只有一段注释占位，需直接改源码：

```python
# CUSTOM CULLING TEST CODE HERE
# if server['state']['profile_name'] == 'unlimited':
#     return False
# inactive_limit = server['state']['culltime']
```

v1.4.0+ 提供了 `cull_arbiter_hook` 可插拔钩子：

```python
def my_cull_arbiter(*, inactive, inactive_limit, server, **kwargs):
    if server['state']['profile_name'] == 'unlimited':
        return False
    return inactive.total_seconds() >= inactive_limit

c.IdleCuller.cull_arbiter_hook = my_cull_arbiter
```

---

## 七、v1.2.1 vs v1.4.x 关键差异

| 方面 | v1.2.1 | v1.4.x |
|---|---|---|
| 配置框架 | `tornado.options`（define/options） | `traitlets.config.Application` |
| `cull_named_servers` | ❌ 不支持 | ✅ 支持 |
| `cull_default_servers` | ❌ 不支持 | ✅ 支持 |
| `cull_arbiter_hook` | ❌ 无，需改源码 | ✅ 可插拔钩子 |
| 日志 | `tornado.log.app_log` | traitlets Logger |
| 版本比较 | `distutils.version.LooseVersion` | `packaging.version.Version` |
| 字符串格式化 | `%` 格式化 | f-strings |
| utils.py | ❌ 无 | ✅ `maybe_future`（支持 async cull arbiter） |

---

## 八、注意事项

1. **长时间运行的任务**：culler 会杀死空闲内核，建议关键任务使用 `nohup`、`screen` 或 `tmux`
2. **日志**：`jupyter lab --log-level=INFO` 可查看 culling 日志，`[Culler]` 前缀
3. **max_age=0** 表示禁用年龄检查，server 可以无限期运行（只要保持活跃）
4. **cull_every** 默认是 timeout/2，即如果 timeout=600s（10min），则每 5 分钟检查一次
5. 更新 `server["last_activity"]` 可以阻止特定 server 被 cull，但需确保在 culler 的下一个 fetch 周期前完成

---

## 九、References

- [jupyterhub/jupyterhub-idle-culler — GitHub](https://github.com/jupyterhub/jupyterhub-idle-culler) — 官方仓库，v1.2.1 源码
- [JupyterHub RBAC 文档](https://jupyterhub.readthedocs.io/en/stable/rbac/) — JupyterHub 2.0+ 权限体系
- [JupyterHub API 参考](https://jupyterhub.readthedocs.io/en/stable/api/) — REST API 端点说明
- [TLJH Idle Culler 文档](https://tljh.jupyter.org/en/stable/topic/idle-culler.html) — TLJH 部署场景的 idle culler 配置
- [Z2JH Culling 配置](https://infrastructure.2i2c.org/sre-guide/manage-k8s/culling/) — Zero to JupyterHub on Kubernetes 的 culling 实践
- [jupyterlab-kernel-terminal-workspace-culler-extension](https://www.npmjs.com/package/jupyterlab_kernel_terminal_workspace_culler_extension) — JupyterLab 前端内核/终端/workspace culling 扩展
