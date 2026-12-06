# 高质量<免费>交流群

[IPQ技术讨论群](https://qm.qq.com/q/v7nMhzB4oU)

# 高质量<付费>中转站

[Krill-Code](https://www.krill-code.com/register?invite=959NHQCZGT)

# 本地编译器

https://github.com/VIKINGYFY/OWRT-Tools.git

# 自用修改版插件

https://github.com/VIKINGYFY/packages.git

# CloseWRT-CI

源码：

https://github.com/chasey-dev/immortalwrt-mt798x-rebase.git

https://github.com/Yuzhii0718/immortalwrt-mt798x-6.6-padavanonly.git

# U-BOOT

全新版：

https://github.com/VIKINGYFY/UBOOT-CI/releases

# 注意

本项目仅支持编译带有defconfig目录的MTK SDK闭源项目。

# 固件简要说明

固件每周一早上5点自动编译。

固件信息里的时间为编译开始的时间，方便核对上游源码提交时间。

# 目录简要说明

workflows——自定义CI配置

Scripts——自定义脚本

Config——自定义配置

# BPI R3 mini 专用编译

工作流：`CWRT-BPI-R3MINI`

- 源码：`chasey-dev/immortalwrt-mt798x-rebase@25.12`（内核 6.12）
- 设备：`bananapi_bpi-r3-mini`，eMMC 固件
- Wi-Fi：MTK SDK 闭源 `kmod-mt_wifi`（沿用 `Config/GENERAL.txt`）
- 主机名：`HOMR`
- LAN IP：`192.168.100.1`
- WiFi 名称：`R3MINI`
- WiFi 密码：`@1234567890`
- 已移除：`luci-app-homeproxy`
- 已加入：`honk` + `luci-app-honk`
- 5G：QMI/MBIM/ModemManager/UQMI/UMBIM + `luci-app-qmodem-next`
- 新增 feeds：`honk`、`small`、`qmodem`
- honk 内核选项通过 CI 自动写入 `target/linux/mediatek/filogic/config-6.12`

首次使用建议先以 `TEST=true` 运行，只输出 `.config` 检查包选择；确认后再取消 TEST 进行完整编译。

## Star History

<a href="https://www.star-history.com/?repos=vikingyfy%2Fclosewrt-ci&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=vikingyfy/closewrt-ci&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=vikingyfy/closewrt-ci&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=vikingyfy/closewrt-ci&type=date&legend=top-left" />
 </picture>
</a>
