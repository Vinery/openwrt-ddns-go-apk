# ddns-go APK feed for OpenWrt 25.12

This repository republishes the **original ImmortalWrt APK files** for
`aarch64_cortex-a53`. The APK files are downloaded as-is and are **not rebuilt
or modified**. Only the repository index (`packages.adb`) is signed with this
feed's own key.

## Included packages

- `ddns-go`
- `luci-app-ddns-go`
- `luci-i18n-ddns-go-zh-cn`

Upstream source: [ImmortalWrt packages-25.12, aarch64_cortex-a53](https://downloads.immortalwrt.org/releases/packages-25.12/aarch64_cortex-a53/)

## One-time repository setup

### 1. Generate an ECDSA P-256 key pair

Use OpenSSL on a trusted computer:

```sh
openssl ecparam -name prime256v1 -genkey -noout -out apk-private.pem
openssl ec -in apk-private.pem -pubout -out apk-public.pem
```

Keep `apk-private.pem` offline and private. Never commit it to this repository.

### 2. Add GitHub Actions secrets

In **Settings → Secrets and variables → Actions**, add these repository secrets:

- `APK_PRIVATE_KEY`: the complete contents of `apk-private.pem`.
- `APK_PUBLIC_KEY`: the complete contents of `apk-public.pem`.

### 3. Enable GitHub Pages

In **Settings → Pages**, set the deployment source to **GitHub Actions**.

### 4. Publish the feed

Open **Actions → Build and publish ddns-go APK feed → Run workflow**.
The workflow downloads the three original APK files, generates a deflate-compressed
ADB index signed with the private key, verifies the index with the public key,
and deploys the site.

The workflow also runs weekly. If ImmortalWrt changes package versions or removes
the pinned files, the run will fail safely instead of publishing an incomplete feed.

## Install on the router

After the first successful workflow run, execute as root on the OpenWrt 25.12
router:

```sh
mkdir -p /etc/apk/keys /etc/apk/repositories.d
wget -O /etc/apk/keys/vinery-ddns-go.pub \
  https://vinery.github.io/openwrt-ddns-go-apk/public-key.pem
echo 'https://vinery.github.io/openwrt-ddns-go-apk/packages/packages.adb' \
  >> /etc/apk/repositories.d/customfeeds.list
apk update
apk add ddns-go luci-app-ddns-go luci-i18n-ddns-go-zh-cn
```

Keep the official OpenWrt repositories enabled; they provide shared dependencies.
Do not use `--allow-untrusted` to bypass signature verification.

## Notes

- Target: OpenWrt 25.12, architecture `aarch64_cortex-a53`.
- APK payloads are original upstream files; only the ADB repository index is signed.
- The private key is used only in GitHub Actions and is never stored in the repository.
- If you ever rotate the key, install the new public key on the router before
  switching the feed to the new signing key.
