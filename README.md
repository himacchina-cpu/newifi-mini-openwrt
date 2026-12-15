# Newifi Mini (Lenovo Y1) 车载精简版 OpenWrt 21.02.7 (5G WiFi)

基于官方 OpenWrt 21.02.7 ImageBuilder 构建，专为车载场景精简提速：

- **仅保留 5G WiFi (`mt76x2e`)**：移除 2.4G `rt2800` 驱动（省去 11 秒射频校准），预置 `Tesla-FSD` / `6336336336`（信道 149，VHT20，CN）。
- **保留 LuCI 中文后台**（`http://192.168.123.1`，`root` / `root`）与指示灯（INTERNET 灯绑定 `usb0`）。
- **仅保留 USB 手机 RNDIS 与中兴 F31pro 驱动**（`rndis_host`、`cdc_ether`、`cdc_ncm`、`usb-modeswitch`）。
- **彻底精简移除**：IPv6 全家桶、PPP/PPPoE、USB 存储、2.4G 驱动、`haveged`、`ucitrack`、`preinit` 2 秒等待。
- **预置全套黑名单**：25 条 Tesla 域名 + 9 条 DoH 域名屏蔽、`BLOCK_DOH` 防火墙规则、53 端口强制劫持。

## 使用 GitHub Actions 云端编译步骤

1. 在 GitHub 上新建一个仓库（例如 `newifi-mini-openwrt`）。
2. 将本目录所有文件（含 `.github/workflows/build.yml` 和 `files/`）推送到该仓库的 `main` 分支：
   ```bash
   git init
   git add .
   git commit -m "init newifi-mini fast 5g openwrt"
   git branch -M main
   git remote add origin https://github.com/你的用户名/newifi-mini-openwrt.git
   git push -u origin main
   ```
3. 打开 GitHub 仓库的 **Actions** 页面，等待 `Build Newifi Mini Fast OpenWrt` 运行完成（约 2–3 分钟）。
4. 在运行结果的 **Artifacts** 中下载 `newifi-mini-openwrt-21.02.7-fast-5g` 压缩包，解压得到 `openwrt-21.02.7-ramips-mt7620-lenovo_newifi-y1-squashfs-sysupgrade.bin`。
5. 进入路由器 **Breed**（通电前按住 Reset 键不放，访问 `192.168.1.1`），选择固件更新上传该 `.bin` 文件刷入即可。
