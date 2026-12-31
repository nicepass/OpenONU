# 自用第三方插件（AN7581 / AN7583）

仅由 `configs/common.config` 启用，只影响 `.github/workflows/build-firmware.yml`
（AN7581 = nokia_xg-040g-md-ubi，AN7583 = nokia_xg-040g-mf-ubi 两款自用机）。

## 仓库内自带（vendor 进 package/）

| 包 | 目录 | 上游 | 固定 commit |
|---|---|---|---|
| EasyTier（`easytier` / `easytier-noweb` / `luci-app-easytier`） | `package/luci-app-easytier/` | https://github.com/EasyTier/luci-app-easytier | `309d79da3c7672ee7ad68e91def2393e0f19cc28` |
| GecooOS AC（`gecoosac` + `luci-app-gecoosac`） | `package/gecoosac/`、`package/luci-app-gecoosac/` | https://github.com/VIKINGYFY/packages | `8bcd112e9e002fcb11f10de1fe2b1eb1cd2468cb` |
| Aurora 主题 | `package/luci-theme-aurora/` | https://github.com/eamonxg/luci-theme-aurora | `d297158b006d2cbfb5b31dd04c1a67c6fa0667a4` |
| MaoFan 主题四包（`luci-theme-maofan` / `luci-app-maofan` / `maofan-data` / `maofan-stun`） | `package/<包名>/` | https://github.com/huladabang/luci-theme-maofan | `a919f4376efcd5f7974105e0faa5c99c0899cd62` (v1.3.6) |

老版本目录 `packages/maofan-screen`（GL.iNet 屏幕专用）**未**引入。

### easytier 的两处本地改动（升级时别丢）
1. `package/luci-app-easytier/version.mk`：`EASYTIER_VERSION=2.7.2`（对齐 EasyTier 最新 release；
   上游 version.mk 仍写 2.7.0，核心包按该版本号从 GitHub release 下载预编译 zip）。
2. 三个 Makefile（`easytier/`、`easytier-noweb/`、`luci-app-easytier/`）里上游写的
   `-include $(dir $(lastword $(MAKEFILE_LIST)))../version.mk` 在 OpenWrt 中**静默失效**
   （`include rules.mk` 之后 `$(lastword $(MAKEFILE_LIST))` 已变成别的文件，`-include` 被忽略，
   `EASYTIER_VERSION` 为空 → 退回兜底 2.7.0），已改为绝对路径
   `-include $(TOPDIR)/package/luci-app-easytier/version.mk`。

## 直接用官方 feed（不 vendor）

| 包 | 来源 |
|---|---|
| `frpc` + `luci-app-frpc` | `packages` 喂的 `net/frp` + `luci` 喂的 `applications/luci-app-frpc` |
| `luci-app-tailscale-community` | `luci` 喂自带（作者即 Tokisaki-Galaxy），`tailscale` 本体已在 common.config 启用 |
| `luci-app-filemanager` | `luci` 喂 `applications/luci-app-filemanager` |

## 升级做法

```sh
SRC=/tmp/onu-up && rm -rf $SRC && mkdir -p $SRC && cd $SRC
git clone --depth=1 https://github.com/EasyTier/luci-app-easytier.git
# 复制三个包目录 + version.mk 到 package/luci-app-easytier/，再重做上面两处改动
```
升级后同步更新本文件里的 commit，并跑 `make defconfig` 确认 `configs/common.config`
里的 16 条 `CONFIG_PACKAGE_*` 全部为 `=y`（kconfig 对未注册包会静默丢弃，
workflow 里已加 `assert_cfg` 兜底）。
