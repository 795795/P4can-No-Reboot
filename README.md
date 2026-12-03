# P4can-No-Reboot

**[English](README.en.md) · [Français](README.fr.md)**

**样本更新: 目前所有内测已确定解决重启，收到11个样本和视频（明显解决上电重启问题，但仍有部分概率重启，尤其是USB供电和300.12系统）**

**注意：需要自己手动在【设置】板块里打开【0x331】开关**

> 修好一件小事：**开了「被封车辆 + TLSSC 恢复」之后，车机不用每轮上电都自动重启一次了。**

**界面默认中文**，右上角语言开关可切英文。

> [!WARNING]
> **微雪ESP32-P4-C6专用**（不同版本不可通刷）。
> 
> **32M和16M版本** —— 分区表 不匹配， 烧进去连 bootloader 都起不来，只能用 USB 重新救回来，确认好自己的对应版本。

---

## 最新版更新（v3.29.3-chiptemp）

最新成品发布在 [Releases 页面](https://github.com/baicyber/P4can-No-Reboot/releases/latest)，当前 tag 为 `v3.29.3-chiptemp`。

本版相对 `v3.29.3-nr-wifi9-pollfix` 新增，已完整编译验证；之前的新 UI、灯光、SmartShift、CAN GPIO 改针脚、免重启等既有功能全部保留：

- **顶栏板载芯片温度**：新增 `board_temp.h` 与 `/api/system/chip-temp`，顶栏由电池包温度改为 P4-CAN 板载 ESP32-P4 芯片温度。
- **后雾灯左滚轮三击**：2.5 秒窗口内三次按压触发，不再读音量位 `d2`，避免误把音乐调小；旧手势保留为可选。
- **远光按住拨杆爆闪**：按住起闪、松手停，往外 PUSH 的安全让位保留；与三连拨 + 时长模式二选一。
- **前端慢滑回滚修复**：持续滑动时保持 viewport 守卫，避免慢滑被地址栏收缩拉回旧位置。

更早的 WiFi6–WiFi9 累积功能（爆闪 2–15 秒与手动停止档、热点自动休眠、上电恢复 WiFi、Wi-Fi 总开关、设置页轮询弹回修复等）全部保留。

> [!NOTE]
> 本版含 [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock) 作者内测源码移植的功能，**（仅灯光和UI部分没开源，需要等上游先开源，其余全部开源可查）**；仅做过小范围实车测试，请自行评估风险。TLSSC 免重启的最小修复仍见 [upstream PR #15](https://github.com/06066060606060/P4can-universal-unlock/pull/15)。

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

| 文件 | 大小 | 用途 |
|---|---|---|
| `P4can-No-Reboot-v3.29.3-chiptemp-ota.bin` | 1,574,240 B（1.50 MB） | **日常升级**：只写 app 分区，失败可回滚 |
| `P4can-No-Reboot-v3.29.3-chiptemp-full.bin` | 33,554,432 B（32 MB） | **首次刷机 / 救砖**：整片镜像，含 bootloader 与分区表 |

校验和（最新版，已核对）：

| 文件 | sha256 |
|---|---|
| OTA | `5e329e0cb1332e80fde09a198db6ddccbc02f7666b01816b577be3b0d2a637f9` |
| full | `ec5ef552e7e17b2e26cf2c268eabdf00923734e37226667419ea0b1835471c67` |

刷完请确认页面顶部版本号为 `v3.29.3-chiptemp`。

---

## 致谢

**上游源头**  [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock)

---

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

> 固件免费。如果它确实帮到了你，欢迎资助作者一些token，助力后续更新~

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
