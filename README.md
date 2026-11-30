# RouterOS 自定义应用商店

`apps.yaml` 是 RouterOS Apps 商店清单，使用 RouterOS 的应用 YAML 数组格式。`ubuntu-test` 是长期运行的测试容器，不开放服务端口，默认使用 Apps 的 internal 网络。

提交并推送到 GitHub 后，将实际分支对应的 raw 地址填入 RouterOS 的 `/app/settings` 的 `app-store-urls`。例如默认分支为 `main`：

```text
https://raw.githubusercontent.com/XasaKura/garysworld/main/apps.yaml
```

目录必须能从路由器访问。RouterOS Apps 会按商店清单创建独立容器；Windows 上的改动需要提交并推送后路由器才能获取。镜像由路由器配置的镜像源获取。

注意不要在公开仓库中保存密码、密钥或家庭网络的敏感配置。此清单不备份容器数据。

## 测试应用

`registry-cache-v3-test` 使用 Registry 3 和持久化目录；`REGISTRY_PROXY_REMOTEURL` 与 `REGISTRY_PROXY_TTL` 可以在 Apps 中覆盖。测试应用默认没有配置 TLS，生产使用前需单独配置证书。该目录没有容量配额。

`registry-docker` 和 `registry-ghcr` 使用各自的持久化缓存和证书目录；启用前需在各自 `certs` 卷放入 `server.crt`、`server.key`，并配置网络地址和上游连接。绝不把私钥提交到本仓库。

`zerotier-gateway-test` 默认不加入网络、不启用 NAT。可通过 Apps 环境变量设置 `ZEROTIER_JOIN_NETWORKS`、`ZT_NAT_SOURCES`（空格分隔网段）、`ZT_NAT_DESTINATION` 和 `ZT_INTERFACE`。启用 NAT 时，脚本会在缺少 iptables 时安装它；重建后可能再次需要联网安装。ZeroTier 身份存放在 state 卷。此模板仍需完成端到端迁移验证，不能与原网关使用同一身份同时运行。
