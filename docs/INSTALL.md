# Installation — luci-app-substore

> 包名中的版本号需与 Makefile 的 `PKG_VERSION` / `PKG_RELEASE` 保持同步（当前 2.8.0-r1）。
> 实际安装建议用文件通配符（翻译包版本不同名，见下）。

**最低支持 OpenWrt / ImmortalWrt 24.10**（更早的版本不在支持范围内）。控制器与模板
都是原生 ucode，不再需要 `luci-lua-runtime` / `luci-compat`。

## Install (opkg — OpenWrt / ImmortalWrt 24.10)

```bash
opkg install luci-app-substore_*.ipk
```

## Install (apk — OpenWrt / ImmortalWrt 25.12+)

```bash
apk add --allow-untrusted luci-app-substore-*.apk
```

## Install the Simplified Chinese translation (optional, separate package)

主包**不含**译文：界面文本是英文 msgid，简体中文由独立的翻译包提供，
不装时界面为英文。

```bash
opkg install luci-i18n-substore-zh-cn_*.ipk                 # 24.10 及更早
apk add --allow-untrusted luci-i18n-substore-zh-cn_*.apk    # 25.12+
```

该包的版本号由 `po/` 目录的提交时间推导（LuCI 的 `PKG_PO_VERSION`），
与主包的 `2.8.0-r1` 不同名，按文件名通配安装即可。它会安装
`/usr/lib/lua/luci/i18n/substore.zh-cn.lmo`，并通过 uci-defaults 把
`zh_cn` 加进 `luci.languages`；把 LuCI 语言切到「简体中文」即生效。

Refresh LuCI:

```bash
rm -f /tmp/luci-indexcache
/etc/init.d/luci reload
```

Then open LuCI menu: **Services → Subscriptions** (or **System → Subscriptions** depending on firmware).
