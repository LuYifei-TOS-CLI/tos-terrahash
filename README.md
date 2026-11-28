# terrahash for TerraMaster TOS

为存放在 NAS 的 Terraform 项目记录并核对模块摘要。上游开发者为 The terrahash Authors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-terrahash/releases)

```sh
terrahash init
terrahash check
```

应先在项目目录运行 terraform init。保留 .terraform.module.lock.hcl 可在后续验收环境核对相同版本的模块文件。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/ned1313/terrahash/releases/tag/v0.1.0) · [对应版本源码](https://github.com/ned1313/terrahash/tree/v0.1.0)
