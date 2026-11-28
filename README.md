# P4can-No-Reboot

**[English](README.en.md) · [Français](README.fr.md)**

**样本更新: 目前所有内测已确定解决重启，收到9个样本和视频（明显解决上电重启问题，但仍有部分概率重启，尤其是USB供电和300.12系统）**

**注意：需要自己手动在【更多】板块里打开【0x331】开关**

> 修好一件小事：**开了「被封车辆 + TLSSC 恢复」之后，车机不用每轮上电都自动重启一次了。**

这是给 **Waveshare ESP32-P4-C6 WiFi6 3×TWAI**（32 MB flash）板子的特斯拉 CAN 工具固件成品包，
基于 [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock) `v3.29.3`。
根目录是**编译好的固件**（`.bin`），完整源码在 [`source/`](source/) 子目录。

**界面默认中文**，右上角语言开关可切英文。

> [!WARNING]
> **只适用于 32 MB Flash 的板子**（微雪 ESP32-P4-C6-WIFI6 / rev3.2）。
> **16 MB 版本刷这个包会直接变砖** —— 分区表 `app5M_fat24M_32MB` 与 16 MB flash 不匹配，
> 烧进去连 bootloader 都起不来，只能用 USB 重新救回来。源码原理都在，自己让AI适配。

---

## 最新版更新（v3.29.3-alight-shift-gpio-rebootfix）

最新成品发布在 [Releases 页面](https://github.com/baicyber/P4can-No-Reboot/releases/latest)，

本版在 TLSSC 免重启之上新增：

- **灯光功能整页升级**：换用作者 v3.35.8 官方 lighting 模块（远光频闪 / 手动远光 / 后雾灯爆闪，拨杆手势触发），替换旧的灯光实现。
- **SmartShift 自动换挡**：从作者 v3.35.8 移植，默认关闭，设置页可开；带刹车确认。
- **CAN GPIO 改针脚**：设置页可改 CAN TX/RX 引脚（默认 20/21、22/23、26/27）；NVS 记录损坏时自动回退默认针脚，避免「刷完连不上」。
- **免重启再修复（rebootfix）**：修复休眠唤醒后车机重启与 P 挡随机重启。补发/echo 改为单次持锁读 epoch → 判 TX 屏障 → 发送，消除与每 5 ms 灯光任务的竞态；休眠唤醒后重新打开补发窗口；Model Y L 不补发未经确认的 0x331 路由。实车测试：不上电重启、不随机重启。
- **连接状态与灯光开关修复**：打开灯光等面板不再误报「未连接」；灯光开关可正常打开并保持。
- **开源项目地址**更新为 `P4can-No-Reboot`。

> [!NOTE]
> 本版含从作者内测源码移植的功能，**只发布成品 bin，不公开这部分源码**。TLSSC 免重启的最小修复仍见 [upstream PR #15](https://github.com/06066060606060/P4can-universal-unlock/pull/15)。

下载与校验见下方 [下载](#下载) 一节；刷完请对照页面顶部版本号确认。

---

## 它修复了什么

### 现象

「被封车辆 + TLSSC 恢复」开着时，**每轮上电都要自动重启一次车机**才有 TLSSC。

### 根因

TLSSC 恢复只做 `0x331` 的读-改-重发：**车发一帧，我们改一帧**。
而车机只在**自己启动时读一次** DAS 配置并锁存 —— 那一刻总线上要是还没有被改过的
`0x331`，车机就锁存「封禁」，得自动重启车机才重读。上游 Flipper 项目文档也把它直接标成
"Triggers MCU reboot"。

### 做法

把这个动作**提前到车机读配置之前**：

| 步骤 | 做法 |
|---|---|
| 缓存 | 把补丁后的 `0x331` 载荷存进 NVS（每个上电周期最多写一次，护 flash） |
| 补发 | 每次上电 CAN B 就绪后开 60 s 窗口，以 10 Hz 补发缓存帧，不等车先发 |
| 让位 | 车自己开始发 `0x331`（2 s 内有新鲜帧）就立刻停手，回到读-改-重发 |
| 收尾 | 窗口到期或补到 600 帧彻底停手，不会无限期造帧 |

只在「被封车辆」+「TLSSC 恢复」**都开着**时才动作；没有缓存帧（第一次用）就什么都不发；
走 CAN B，过与其它注入相同的 TX 屏障 / 管理员挂起 / USB 被动 / epoch 检查。

后续还修了一处：补发计数里偶发的「失败 1」不是帧发不出去，而是抢 TX 屏障锁时撞上
爆闪 / AP 注入返回 `ESP_ERR_TIMEOUT`，被误记成失败。现在单列为「让位」，不计失败、
下个周期自动重试；错误读数也从 `int8_t` 改 `int16_t`，不会再截断。

**0x331免重启开关默认关闭**：需要手动打开开关；

### 怎么验证

页面「更多功能 → TLSSC」开关下方的状态行分五种：关闭 / 缺前提 / 待首帧 / 车在自己发 / 补发 N 帧。
接口 `status.eapNr` 给可读字段：`enabled` / `prereq` / `cacheValid` / `cacheHex` /
`stockRx` / `replayOk` / `replayFail` / `burst` / `lastErr`。

**能保证什么：** 只要本机 CAN 比车机读配置先上线，车机读到的就是 `SELF_DRIVING` 的
`0x331`，不用自动重启；即使车机晚读，缓存帧也会在窗口内一直挂在总线上。

**不能保证什么：** 如果这辆车的 `0x331` 是周期性常发（本机会让位，改走读-改-重发），
而车机又在本机 CAN 上线之前就读完了配置，那一次仍然需要自动重启一次车机 ——
这是总线时序决定的，软件补不回来。以 `stockRx` / `replayOk` / `cacheHex` 三个读数判定。

### 顺带带来的能力

固件同时带：灯光功能整页（作者 v3.35.8）、更多功能页（滚轮换挡/动力狂暴/越野/
ESP 关闭/维护模式）、网页 OTA 升级、Wi-Fi 中继、抓包页、中英双语。这些是随基线一起
带出来的附带改动，不是本仓库的主要目的。

---

## 下载

**最新版（推荐）** 在 [Releases 页面](https://github.com/baicyber/P4can-No-Reboot/releases/latest) 下载：

---

## 刷机

### 升级包 `*-ota.bin` —— 平时更新用

OTA 只写 app 分区，**改不了 bootloader、分区表和 flash 参数**。

### 完整包 `*-full.bin` —— 首次烧录 / 救砖用

## 安全与合规

这是给**封闭场地调试**用的工具。改动车身行为（灯光爆闪、免打扰抑制、
驾驶员监控抑制等）在公共道路上可能违法，也可能让车辆进入不符合型式认证的状态。

- 一切后果自负，作者不承担任何责任
- 不要在公共道路使用影响灯光、喇叭、限速识别的功能
- 刷机前确认你有办法救砖（完整包 + USB 线）

与特斯拉公司无任何关联。特斯拉、Model 3/Y 等商标归其所有者。
固件基线的版权与条款见 [NOTICE](NOTICE)，本项目新增部分的授权见 [LICENSE](LICENSE)。

---

## ☕ 赞助

> 固件免费。如果它帮你省下了折腾的时间，欢迎请作者喝杯咖啡，助力后续更新~

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="支付宝收款码"><br><sub><b>支付宝</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="微信赞赏码"><br><sub><b>微信赞赏</b></sub></td>
  </tr>
</table>

## 📮 联系作者

> 问题反馈，更多项目。

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="抖音二维码"><br><sub><b>抖音 · @耶基大学懂事长</b><br>抖音号 <code>yejiuni</code></sub></td>
  </tr>
</table>

---

[English](README.en.md) · [Français](README.fr.md)
