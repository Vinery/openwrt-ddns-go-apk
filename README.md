# ddns-go APK feed for OpenWrt 25.12

This repository republishes the **original ImmortalWrt APK packages** for
`aarch64_cortex-a53`. Packages are not rebuilt. The workflow adds this
repository's APK signature to each downloaded package and creates a signed
`packages.adb` index, so an OpenWrt router can verify the feed using the
public key published by this repository.

## Included packages

- `ddns-go`
- `luci-app-ddns-go`
- `luci-i18n-ddns-go-zh-cn`

Upstream source: [ImmortalWrt packages-25.12, aarch64_cortex-a53](https://downloads.immortalwrt.org/releases/packages-25.12/aarch64_cortex-a53/)

## One-time repository setup

1. In **Settings → Secrets and variables → Actions**, add these repository secrets:
   - `APK_PRIVATE_KEY`: the PEM-encoded RSA private key.
   - `APK_PUBLIC_KEY`: the matching PEM-encoded public key.
2. In **Settings → Pages**, set the build/deployment source to **GitHub Actions**.
3. Run **Actions → Build and publish ddns-go APK feed → Run workflow** once.

Never commit the private key. Keep a secure offline backup of it. The public key
is published as `public-key.pem` with the feed.

## Router installation

After the first successful workflow run, add the public key and feed on the
OpenWrt 25.12 router:

```sh
mkdir -p /etc/apk/keys /etc/apk/repositories.d
wget -O /etc/apk/keys/vinery-ddns-go.rsa.pub \
  https://vinery.github.io/openwrt-ddns-go-apk/public-key.pem
echo 'https://vinery.github.io/openwrt-ddns-go-apk/packages/packages.adb' \
  >> /etc/apk/repositories.d/customfeeds.list
apk update
apk add ddns-go luci-app-ddns-go luci-i18n-ddns-go-zh-cn
```

Keep the official OpenWrt repositories enabled; they provide shared dependencies.

## Notes

- This feed targets OpenWrt 25.12 and `aarch64_cortex-a53` only.
- The workflow runs weekly and can also be started manually.
- Upstream package version changes may require updating the three package
  filenames in `.github/workflows/publish.yml`.
- Package payloads are from ImmortalWrt; the APK signatures are applied with
  this repository's own key. This is signing, not recompilation.
