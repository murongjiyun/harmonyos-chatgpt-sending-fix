# 华为 Mate 80 / HarmonyOS 7.0（卓易通 / 出境易）ChatGPT 安卓版卡「正在发送」排查与修复指南

> 记录一次在 **华为 Mate 80 Pro Max（HarmonyOS `7.0.0.130`）** 上排查并根治安卓版 ChatGPT（`com.openai.chatgpt`）发送消息永久卡死在「正在发送」的完整定位过程、修复步骤，以及该方案对 Google 账号与 App 功能可能带来的影响评估。

---

## 一、问题现象

在满足以下对照组条件时，基本可以锁定本文所描述的问题：

- **同一代理节点**在原生安卓手机（具备原生硬件级 GMS）上运行 ChatGPT App **完全正常**；
- 华为 Mate 80 上使用**手机浏览器访问 `https://chatgpt.com`** 正常；
- 华为 Mate 80 上**卓易通 / 出境易内的网页小程序版 ChatGPT** 正常；
- 唯独容器内的**安卓原生版 ChatGPT（`com.openai.chatgpt`）**：可以进入主界面并看到历史会话，但发送任意消息后永久卡在 **「正在发送」**（长达数分钟无响应，或最终超时提示「无法连接服务器」）。

---

## 二、根本原因定位

通过 `hdc` 直连手机检查网络路由、代理请求记录及容器内置谷歌服务框架状态，最终确认**并非代理节点、分流规则或代理客户端本身的问题**：

1. **代理链路实测正常**：在 FlClash / ClashBox 的「最近请求」中，`android.chat.openai.com:443` 的连接均正常进入代理并命中对应策略组；但客户端在发送消息后会在数秒内连续发起多次重连，随后向 `o33249.ingest.sentry.io:443` 发送错误上报。
2. **定位到核心报错**：通过 `hdc` 唤起内置 microG 服务框架设置，进入 **Google 设备认证 → ChatGPT**，可以直接看到实机报错记录：
   ```text
   ExpressIntegrityService visited failed. DeferredCoroutine was cancelled
   ```
3. **底层机制**：
   - ChatGPT 安卓客户端在发送消息前会调用 Google Play Integrity（`ExpressIntegrityService`）进行设备完整性校验；
   - 在 **华为 Mate 80 + HarmonyOS `7.0.0.130`** 的出境易 / 卓易通内置 microG 环境中，该接口触发上游已知异常（对应 [microg/GmsCore#3934](https://github.com/microg/GmsCore/issues/3934)，同款 Mate 80 + `7.0.0.130` 亦有社区复现，部分环境表现为 `Attempt to get length of null array` 或 `DeferredCoroutine was cancelled`）；
   - 由于完整性校验调用异常失败，客户端陷入长时间等待 / 重试循环，表现为消息一直卡在「正在发送」。

---

## 三、修复步骤（实测 1 分钟恢复 1–2 秒秒回）

**核心原则**：保持全局「Google 设备认证」开启，**仅针对 ChatGPT 单个应用关闭「允许请求」**。

### 步骤 1：打开内置 microG 设置页

纯血鸿蒙系统设置中通常隐藏了 microG 入口，最直接的方式是在电脑连接手机（开启开发者模式与 USB 调试）后，使用鸿蒙调试工具 `hdc` 一键唤起：

```bash
hdc shell aa start -b com.google.android.gms -a org.microg.gms.ui.SettingsActivity
```

> 若你的出境易 / 卓易通版本已提供「谷歌服务框架设置 / microG 设置」入口，也可以直接在手机端进入。

### 步骤 2：关闭 ChatGPT 单应用的设备认证请求

1. 在打开的 microG 设置页中，点击 **「Google 设备认证」**；
2. 保持顶部的全局 **「允许设备认证」** 为 **开启** 状态（不要关全局）；
3. 在下方 **「使用设备认证的应用」** 列表中找到并点击 **「ChatGPT」**；
4. 将 **「允许请求（允许应用程序请求设备身份验证）」** 开关关闭。

### 步骤 3：彻底重启 ChatGPT

在手机后台划掉 ChatGPT，或通过 `hdc` 强行停止后重新打开：

```bash
hdc shell aa force-stop com.openai.chatgpt
```

重新打开 ChatGPT 发送消息，实测从卡死数分钟恢复为 **1–2 秒正常秒回**。

---

## 四、安全性说明与可能带来的影响

### 1. 会导致我的 Google 账号受影响（封号 / 风控 / 掉登录）吗？

**不会。**

- 该操作仅在**手机本地**让 microG 拒绝向 `com.openai.chatgpt` 这一个应用响应设备完整性认证（Play Integrity / SafetyNet）IPC 请求；
- **不会**向 Google 服务器发送伪造凭据或异常请求，也**不会**修改你的 Google 账号登录状态；
- `Google 账号`、`向 Google 注册设备`、`Google 云端消息推送（FCM）`、`Play 商店服务` 以及全局 `Google 设备认证` 均保持原样开启；
- 手机中其他依赖 Google 服务或设备认证的应用（如 Gmail、YouTube、Play 商店、Telegram、bilibili 等）**完全不受影响**。

### 2. 实际可能带来的副作用（仅限 ChatGPT 单个 App）

| 影响项 | 说明 | 应对方式 |
| :--- | :--- | :--- |
| **重新登录 / 切换账号可能失败** | 关闭「允许请求」后，若退出当前账号重新登录，可能出现收不到邮箱验证码、或输入正确密码仍被拒的情况（上游 `#3934` 中 Mate 80 实测反馈）。 | 需要重新登录或切号时，先**临时重新打开** ChatGPT 的「允许请求」，完成登录进入主界面后**再次关闭**即可。 |
| **强设备校验类功能可能不可用** | 少数依赖严格 Play Integrity 校验的高风控子功能（例如部分设备绑定/远程控制类校验，如 Codex Remote Control 等）可能被服务端拒绝；日常文字对话、历史同步、语音、图片等核心功能不受影响。 | 涉及强校验的特殊功能可临时通过浏览器网页版 `https://chatgpt.com` 使用。 |
| **更新或清除容器数据后可能被重置** | 出境易 / 卓易通或内置服务框架更新、清除存储数据后，单应用配置可能恢复为默认开启。 | 如日后再次出现发消息卡「正在发送」，按本文步骤重新关闭一次即可。 |
| **未来 OpenAI 服务端策略变更风险** | 本方案依赖当前 ChatGPT 客户端在本地未获取到 Play Integrity 令牌时的容错降级机制；若未来 OpenAI 强制所有消息接口必须携带硬件级 `MEETS_DEVICE_INTEGRITY` / `STRONG` 令牌，此方法可能失效。 | 届时可关注 [microg/GmsCore#3934](https://github.com/microg/GmsCore/issues/3934) 上游修复进展，或直接使用浏览器访问 `https://chatgpt.com`（网页版不依赖 Play Integrity）。 |

---

## 五、排查避坑备忘（如何少走弯路）

在动手调代理软件之前，先做 10 秒对照即可避免误判：

1. **浏览器 / 小程序能开 `chatgpt.com`，但安卓 App 发消息卡死「正在发送」**：
   - 优先按本文检查 **microG → Google 设备认证 → ChatGPT**，不要盲目修改 FlClash / ClashBox 的 TUN 栈模式、DNS 劫持或更换节点。
2. **连浏览器也打不开 `chatgpt.com` 或报 `403`**：
   - 此时才属于网络/节点问题，重点排查：
     - 代理出口 IP 是否被 Cloudflare / OpenAI 识别为高风险机房 IP（返回 `403 {"type":"dc"}`）；
     - 代理客户端是否未接管容器流量，或鸿蒙 Wi-Fi / 容器网卡（`ancowlan0`）存在公网 IPv6 直连泄露绕过 `vpn-tun`。

---

## 六、致谢与协作说明

- 衷心感谢开源项目 [microg/GmsCore](https://github.com/microg/GmsCore) 维护者及 [Issue #3934](https://github.com/microg/GmsCore/issues/3934) 中贡献详实日志与实机复现验证的社区成员（包括但不限于 `@olaft1958`、`@ale5000-git`、`@YixiTang`、`@rongsenxi-netizen`、`@aurraro` 等）。
- 本文档的实机排查流程与内容总结由仓库作者与 **Google Antigravity (Gemini)** 协同排查并编写整理。
