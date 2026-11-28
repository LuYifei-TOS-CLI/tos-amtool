# amtool for TerraMaster TOS

在终端运行 amtool，核对 Alertmanager 配置并检查告警会发送至哪个接收器。上游开发者为 The Prometheus Authors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。在 Release 中下载设备架构对应的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-amtool/releases)

```sh
amtool config routes test --config.file=alertmanager.yml severity=critical
```

## 来源

Deb 使用已校验的上游 Linux 可执行文件，随包分发上游许可证。 [官方 Release](https://github.com/prometheus/alertmanager/releases/tag/v0.35.1) · [对应版本源码](https://github.com/prometheus/alertmanager/tree/v0.35.1)
