# RouterOS 自定义应用商店

`apps.yaml` 是 RouterOS Apps 商店清单，使用 RouterOS 的应用 YAML 数组格式。`ubuntu-test` 是长期运行的测试容器，不开放服务端口，默认使用 Apps 的 internal 网络。

提交并推送到 GitHub 后，将实际分支对应的 raw 地址填入 RouterOS 的 `/app/settings` 的 `app-store-urls`。例如默认分支为 `main`：

```text
https://raw.githubusercontent.com/XasaKura/garysworld/main/apps.yaml
```

目录必须能从路由器访问。RouterOS Apps 会按商店清单创建独立容器；Windows 上的改动需要提交并推送后路由器才能获取。镜像由路由器配置的镜像源获取。

注意不要在公开仓库中保存密码、密钥或家庭网络的敏感配置。此清单不备份容器数据。
