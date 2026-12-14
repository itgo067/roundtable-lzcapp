# roundtable-lzcapp

Roundtable 的**懒猫微服打包仓**。

- 源码 fork：https://github.com/itgo067/roundtable （分支 `lazycat`）
- 镜像：`ghcr.io/itgo067/roundtable-api`、`ghcr.io/itgo067/roundtable-web`，由 fork CI 在推 `v*` tag 时构建

## 四个服务

| 服务 | 镜像 | 说明 |
|---|---|---|
| `api` | ghcr.io/itgo067/roundtable-api | 后端（Lazycat 认证参数在 `.lazycat` Dockerfile 里） |
| `web` | ghcr.io/itgo067/roundtable-web | 前端 |
| `postgres` | registry.lazycat.cloud/…/library/postgres | 固定版本 |
| `searxng` | registry.lazycat.cloud/…/searxng/searxng | 固定版本 |

版本源取 `api`；postgres/searxng 为固定镜像不参与比对。

## 工作流

上游 `wonder-red/roundtable` **没有 release tag**，版本号由我们自己定：
```
上游 main 有更新
    ↓ 手动 git merge（冲突在此暴露）
itgo067/roundtable 分支 lazycat
    ↓ 打 tag vX.Y.Z（自己定）→ fork CI 构建 api/web 两个镜像
ghcr.io/itgo067/roundtable-{api,web}:X.Y.Z
    ↓ 本仓 Action 按镜像版本源跟版
自动 bump → 打包 → 两个镜像复制到懒猫仓 → 提交审核
```

## 与上游的差异（fork 分支）

| 提交 | 内容 |
|---|---|
| feat(api) | Lazycat 认证端点与路由调整 |
| feat(web) | 客户端、i18n、登录/注册页适配 |
| chore(docker) | compose/Dockerfile/searxng 配置；`.lazycat` 变体改用官方基础镜像 |
| ci | matrix 构建 api + web 镜像 |

## 注意

- manifest 里的 `#@build include` partials 已在打包仓**展平**为单文件，否则 Action 无法改写镜像行
- 应用信息已过审，Action 不重复上传，故无 `application` 块
- 上游无 tag，版本号完全由我们自己维护（当前 1.0.3）
