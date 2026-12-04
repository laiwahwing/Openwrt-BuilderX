# Openwrt-BuilderX

基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 的 GitHub Actions 固件编译仓库，支持以下设备：

| 预设 | 设备 | 目标 |
|------|------|------|
| `mt2500` | GL.iNet GL-MT2500 (Airoha) | MediaTek Filogic |
| `mt6000` | GL.iNet GL-MT6000 | MediaTek Filogic |
| `gl1800` | GL.iNet GL-AX1800 | Qualcomm IPQ6000 (qualcommax/ipq60xx) |
| `easepi` | 易微联 EasePi R1 | Rockchip RK3568 |

软件包均来自 ImmortalWrt 官方 feed（`packages`、`luci` 等），**不追加第三方 feed**。

> **GL-AX1800 注意**：ImmortalWrt 官方树不含 QCA NSS 卸载（`qca-nss-drv` / ECM）和 ath11k NSS 补丁，NAT/Wi-Fi 走 CPU 转发，吞吐会低于 lede 的 NSS 固件；本预设面向 ImmortalWrt 官方源的稳定性和可维护性。

> **不含 shadowsocks-rust**：`shadowsocks-rust` 依赖 `rust/host` 主机编译器，而 `openwrt-25.12` 的 rust 1.96.0 需要从 rust-lang CI 拉预编译 LLVM（该产物已 404，上游失效），会导致编译失败。SS 出站请用固件里已有的 **sing-box / xray-core**；确实需要 ss-rust 可在设备上 `apk add shadowsocks-rust-sslocal`。

> **不含 smartdns-ui**：独立 WebUI `smartdns-ui` 依赖 `rust-bindgen/host`，同样会拉起 rust 并触发上述 LLVM 404。`smartdns` 核心和 LuCI 配置页（`luci-app-smartdns`）仍保留。

## 使用方法

1. 在 GitHub 仓库 **Actions** 页面选择 **Build OpenWrt**。
2. 点击 **Run workflow**，选择目标设备（`mt2500` / `mt6000` / `gl1800` / `easepi`）。
3. 可选：修改 ImmortalWrt 分支（默认 `openwrt-25.12`）。默认会发布到 **GitHub Release**。
4. 编译成功后下载固件：
   - **Actions Artifacts**（推荐）：打开该次 workflow run 页面，**滚到最底部** → **Artifacts** → 下载 `firmware-<device>-<时间戳>.zip`
   - **GitHub Releases**：仓库 **Releases** 页，附件中含 `FLASH-*` 或 `*sysupgrade.img.gz` / `*sysupgrade.bin`
   - EasePi 刷机文件：`*-sysupgrade.img.gz`；MT2500/MT6000/GL-AX1800：`*-sysupgrade.bin`

## 目录结构

```
configs/                  # 各设备 .config 预设
  mt2500.config
  mt6000.config
  gl1800.config
  easepi.config
  default.packages.txt    # 共用额外软件包清单（ImmortalWrt 官方源内）
scripts/ci/
  devices/                # 设备专属配置微调
  patches/                # 源码补丁（如 EasePi rkbin hash）
```

## 自定义

- **修改软件包**：编辑 `configs/default.packages.txt`，然后运行 `scripts/ci/apply-default-packages.sh <device>` 重新生成对应 `.config`（需在 ImmortalWrt 源码树内执行）。
- **设备专属设置**：在 `scripts/ci/devices/<device>.sh` 中添加 sed / 补丁逻辑。

## Credits

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)（原始模板）

## License

[MIT](LICENSE)
