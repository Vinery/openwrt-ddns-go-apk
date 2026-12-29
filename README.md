# ddns-go for openwrt

为 OpenWrt 25.12（`aarch64_cortex-a53`）提供 ddns-go 及 LuCI 管理界面的 APK 软件源。

本仓库直接分发 ImmortalWrt 官方 feed 中的原始 APK，不重新编译、不修改 APK 文件；仅使用本仓库的私钥对 APK 软件源索引 `packages.adb` 进行签名。

## 当前版本

三个软件包的实际版本号会随上游 feed 自动检测，并在每次版本更新时自动发布 GitHub Release。每个 Release 的标题和说明中均列出对应版本号。

- **当前版本清单：** https://vinery.github.io/openwrt-ddns-go-apk/versions.json
- **版本发布及 APK 下载：** https://github.com/Vinery/openwrt-ddns-go-apk/releases
- **APK 软件源索引：** https://vinery.github.io/openwrt-ddns-go-apk/packages/packages.adb

包含的软件包：

| 软件包 | 用途 |
|---|---|
| `ddns-go` | DDNS 主程序 |
| `luci-app-ddns-go` | LuCI 管理界面 |
| `luci-i18n-ddns-go-zh-cn` | LuCI 简体中文语言包 |

## 安装

在 OpenWrt 路由器 SSH 终端中以 root 身份执行以下命令：

```sh
mkdir -p /etc/apk/keys /etc/apk/repositories.d

wget -O /etc/apk/keys/vinery-ddns-go-repo.pem \
  https://vinery.github.io/openwrt-ddns-go-apk/public-key.pem

printf '%s\\n' \
  'https://vinery.github.io/openwrt-ddns-go-apk/packages/packages.adb' \
  > /etc/apk/repositories.d/vinery-ddns-go.list

apk update
apk add ddns-go luci-app-ddns-go luci-i18n-ddns-go-zh-cn
```

安装完成后，登录 LuCI 管理页面，在“服务”菜单中打开 ddns-go，填写 DDNS 服务商、域名及认证信息，保存并启用即可。

## 更新

上游发布新版本后，本仓库会自动检测并创建新的 GitHub Release。路由器执行：

```sh
apk update
apk upgrade ddns-go luci-app-ddns-go luci-i18n-ddns-go-zh-cn
```

也可以使用以下命令重新安装或指定安装：

```sh
apk add ddns-go luci-app-ddns-go luci-i18n-ddns-go-zh-cn
```

## 适用范围与说明

- **适用系统：** OpenWrt 25.12
- **适用架构：** `aarch64_cortex-a53`
- **上游软件源：** [ImmortalWrt packages-25.12](https://downloads.immortalwrt.org/releases/packages-25.12/aarch64_cortex-a53/)
- 请保留 OpenWrt 官方 APK 软件源，以便安装共享依赖。
- 不要使用 `--allow-untrusted` 跳过软件包签名验证。
- 本仓库私钥仅保存在 GitHub Actions Secrets 中，不会发布；路由器只需安装上面的公钥。
