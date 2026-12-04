<div align="right">
  <b>Language / 语言:</b> 
  <a href="#chinese"> 中文</a> | 
  <a href="#english"> English</a>
</div>

<span id="chinese"></span>

# 隐私政策

**版本生效日期：** 2025年12月9日  
**最近更新日期：** 2026年12月4日  
**开发者：** yokodev（以下简称“我们”）

---

### 导言
PrecisEQ 是一款由 yokodev 独立研发的音频数字信号处理（DSP）与均衡工具应用。我们深知个人信息对您的重要性，并始终致力于保护用户的隐私安全。

**【特别提示】**  
1. **本应用为纯本地音频 DSP 处理工具，所有音频均衡、卷积及空间音频运算均 100% 在您的设备本地即时处理完成。本应用绝不录音、绝不离线保存、绝不上传任何您的<b><u>音频流</u></b>或<b><u>通话内容</u></b>。**
2. 本应用不强制要求注册账号，不收集您的<b><u>真实姓名</u></b>、<b><u>身份证号</u></b>、<b><u>通讯录</u></b>或<b><u>精确地理位置</u></b>等个人身份信息。
3. **本政策已使用“加粗并下划线”的方式对涉及的个人敏感信息及关键设备/交易标识符进行了重点提示，请您仔细阅读并充分理解。**

请您在使用我们的服务前仔细阅读并理解本《隐私政策》。如您使用或继续使用我们的服务，即意味着同意我们按照本政策处理您的相关信息。

---

### 1. 我们如何收集和使用信息

为了向您提供稳定的音频增强服务，我们仅在以下合法、正当、必要的范围内收集和使用信息（目的、方式与范围如下）：

#### 1.1 音频处理与系统权限说明（重要）
* **录制音频权限（`RECORD_AUDIO`）**：
  * **目的与范围**：仅用于通过系统底层接口捕获其他正在播放音频的应用的本地<b><u>数字音频流</u></b>，以便在设备本地进行 DSP 均衡与空间音频滤波处理。
  * **方式与声明**：仅在您主动开启音频处理服务时调用系统捕获通道，**绝不会启用硬件麦克风进行环境录音，绝不录制、缓存或上传任何您的<b><u>声音数据</u></b>。**
* **媒体投影权限（`MediaProjection`）**：
  * **目的与范围**：部分基础工作模式下需要通过媒体投影前台服务获取系统音频捕获授权。
  * **方式与声明**：仅在您授权并开启对应模式时运行，**在此郑重声明：本应用仅利用该服务获取音频捕获通道，绝不截取、录制、存储或上传您的<b><u>屏幕图像</u></b>、<b><u>操作轨迹</u></b>或<b><u>显示画面</u></b>。**
* **通知权限（`POST_NOTIFICATIONS`）**：
  * **目的、方式与范围**：仅用于在系统通知栏展示前台音频处理服务的实时运行状态及快捷控制入口，不收集任何通知内容。
* **获取 Wi-Fi 与网络状态权限（`ACCESS_WIFI_STATE` / `ACCESS_NETWORK_STATE`）**：
  * **目的、方式与范围**：`ACCESS_NETWORK_STATE` 用于检查网络连接状态以完成耳机校准曲线更新与支付/统计通信；`ACCESS_WIFI_STATE` 仅在官方国内分发渠道接入支付宝客户端 SDK 时，由支付风控模块在本机检测网络连通性并执行交易反欺诈校验，**绝不用于物理位置定位或周边热点数收集**。
* **特定应用信息及安装状态检测**：
  * **目的、方式与范围**：本应用仅在本地检测特定辅助工具（Shizuku，用于高阶音频路由模式）或官方渠道支付客户端（支付宝）是否已安装，以便正常拉起对应工作模式或支付界面；当您主动启用 Shizuku 高阶音频路由模式时，仅在设备本地读取相关音频应用的名称与图标用于白名单/黑名单界面展示与音频路由过滤。**本应用绝不读取、收集或上传您设备上的<b><u>完整软件安装列表</u></b>。**

#### 1.2 应用数据统计与基础运行环境信息
* **目的、方式与范围**：为分析应用功能使用情况与不同设备环境下的兼容性，**仅在您明确同意本政策后**，我们通过第三方统计工具（Firebase Analytics）在本机采集并通过 HTTPS/TLS 加密传输以下信息：<b><u>Android_ID</u></b>、<b><u>应用实例标识</u></b>、设备型号、操作系统版本、应用包名及版本号，以及**去标识化的应用内操作计数事件**（包括页面访问、DSP 功能与音频捕获运行配置使用时长心跳、新用户首次音频捕获流程漏斗计数、免费/高级版用户状态，及自定义配置导入、分享操作的触发次数）。**上述统计绝不采集您的<b><u>音频流</u></b>、自定义 EQ/校准参数内容，亦不会收集或上报分享去向的第三方应用名称或包名。**
* 当您同意本政策并正常使用相关功能时，本应用还会执行有限的公开资源网络访问：从指定的公开在线仓库拉取/更新耳机校准曲线列表（不主动上报设备唯一标识符）。

#### 1.3 支付、订单校验与账号授权信息
* **目的、方式与范围**：当您购买高级版、恢复购买或核销兑换码时，交易由第三方支付渠道及开发者自有订单校验服务器协同完成。我们会在本地缓存并在服务端记录、校验<b><u>订单流水号（Order ID）</u></b>、<b><u>支付状态</u></b>及您提交的<b><u>兑换码（Redeem Code）</u></b>，以激活并维持您的高级版权益。
* 在官方国内分发渠道（支付宝）使用“恢复购买”或“兑换码核销”功能时，在您手动确认后，本应用会调起支付宝授权登录获取临时<b><u>auth_code（授权码）</u></b>并加密发送至订单校验服务器，用于识别与绑定您的支付宝账号关联的历史权益记录。**我们不会也无法获取您的<b><u>银行卡号</u></b>、<b><u>支付密码</u></b>等任何敏感金融信息。**

#### 1.4 无广告业务承诺
* **本应用不包含任何商业广告业务，已明确禁用 Google 广告标识符（如 AD_ID/GAID）及广告归因权限采集。本应用自身绝不收集 <b><u>OAID（开放匿名设备标识符）</u></b>；仅在官方国内分发渠道中，第三方支付宝客户端 SDK 内部风控模块可能在本机采集 <b><u>OAID</u></b> 用于交易安全与反欺诈校验，绝不用于任何商业广告追踪或营销共享。**

---

### 2. 第三方 SDK 目录及数据共享说明

为了保障本应用特定功能的实现，我们会接入由具备资质的第三方提供的 SDK。接入的 SDK 清单、收集的个人信息及使用规则如下：

| SDK 名称 | 所属机构 | 使用目的 | 使用场景 | 收集/共享方式 | 收集的个人信息范围 | 官网/隐私政策链接 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **支付宝客户端 SDK**<br>*(仅限官方国内分发渠道)* | 蚂蚁科技集团股份有限公司 | 提供高级版安全支付、支付宝账号授权登录（恢复购买/核销兑换码）及支付交易安全风控与反欺诈校验 | 用户明确同意本政策后进入应用初始化支付环境（未购买高级版时），以及用户点击购买、恢复购买、核销兑换码时 | SDK 本机采集并加密传输至蚂蚁集团支付/风控服务器 | <b><u>OAID（开放匿名设备标识符）</u></b>、<b><u>Android_ID</u></b>、<b><u>传感器信息</u></b>（设备传感器列表与运动等传感器数据）、设备型号、操作系统参数、网络状态、<b><u>Wi-Fi 状态（BSSID/SSID）</u></b>、<b><u>MAC 地址</u></b>、<b><u>特定支付应用安装状态</u></b>（注：部分字段受系统版本与权限限制可能无法获取） | [支付宝隐私政策](https://opendocs.alipay.com/open/54/01g6qm) |
| **Google Play Billing**<br>*(仅限 Google Play 渠道)* | Google LLC | 提供海外应用内购买、订单校验及恢复购买服务 | 用户点击购买或同步 Google Play 权益状态时 | SDK 本机采集并加密传输至 Google Play 服务器 | <b><u>购买凭证（Purchase Token）</u></b>、<b><u>订单号（Order ID）</u></b>、<b><u>Google 账户匿名标识</u></b> | [Google 隐私政策](https://policies.google.com/privacy) |
| **Firebase Analytics** | Google LLC | 统计应用页面访问、功能与捕获配置使用时长心跳、首次使用漏斗转化、付费状态分布及配置导入/分享次数，分析运行环境兼容性 | 用户明确同意本政策后的应用启动及前台使用过程中（未同意或撤回同意后不采集） | SDK 本机采集并加密传输至 Google LLC 服务器 | <b><u>Android_ID</u></b>、<b><u>应用实例标识</u></b>、设备型号、操作系统版本、应用包名及版本号、去标识化的应用内操作计数事件（不含音频数据、自定义 EQ 参数及第三方应用包名） | [Firebase 隐私政策](https://firebase.google.com/support/privacy) |

除上述因实现支付与统计所必需的第三方 SDK 及开发者自有订单校验服务外，我们**不会主动将您的个人信息出售、共享、转让或公开披露给任何无关第三方**。

---

### 3. 信息的存储与安全

1. **存储地点与跨境传输说明**：我们在中华人民共和国境内运营中收集的订单校验凭证存储于对应服务端。因使用 Google LLC 提供的 Firebase Analytics 进行应用运行统计，**去标识化的应用内统计事件、设备基础型号、操作系统版本以及 <b><u>Android_ID</u></b> / <b><u>应用实例标识</u></b> 将通过 HTTPS/TLS 加密传输至位于境外的 Google LLC 服务器**进行统计分析（我们已禁用 Google 广告标识符采集）。如您不同意或后续撤回同意，上述数据收集与传输将立即停止。
2. **存储期限**：我们仅在实现服务目的所必需的最短期限内保留信息（如高级版<b><u>订单凭据</u></b>在提供服务期间持续保留）。
3. **安全防护**：我们采用业界通行的安全防护标准（包括本地数据沙盒隔离、数据传输 HTTPS 加密等）保障信息安全，防止未经授权的访问、泄露或篡改。

---

### 4. 您的权利（查询、撤回同意、数据清除与注销）

1. **随时查看与撤回同意**：在您同意本政策进入应用后，仍可随时在主界面底部点击《协议与政策》再次查阅全文，并可通过“**撤回授权**”按钮随时撤回您的授权同意；确认撤回后，本应用将立即停止统计采集与相关服务运行，并退回协议确认界面。
2. **权限撤回**：您可以随时在 Android 系统“设置 - 应用权限管理”中关闭录音、通知等授权。关闭后相应功能将停止，但不影响其他独立功能使用。
3. **数据清除**：由于本应用不设用户注册体系，所有均衡器配置、自定曲线数据均存储于本地。您可通过 Android 系统“应用管理 - 清除数据/清除缓存”或直接卸载本应用来彻底删除所有本地数据。
4. **退订与客服响应**：如您对已绑定的订单有任何疑问或需要协助注销相关订单记录，可通过本政策公布的邮箱与我们联系，我们将在 15 个工作日内予以核查并答复。

---

### 5. 未成年人保护

1. 我们非常重视对未成年人个人信息的保护。本应用主要面向具备完全民事行为能力的成年人，若您为未成年人，请在监护人指导下阅读本政策。
2. 未成年人未经监护人同意，不得在应用内进行高级版充值或购买操作。

---

### 6. 隐私政策的更新

我们可能会适时对本《隐私政策》进行修订。当条款发生重大变更时，我们将在应用版本更新时向您展示弹窗或在关于页面展示更新后的内容。若您在变更生效后继续使用本服务，即表示您已充分理解并同意最新政策。

---

### 7. 联系我们

如果您对本隐私政策、个人信息保护有任何疑问、意见、投诉或建议，请通过以下方式联系开发者：

* **联系邮箱：** yokodev.pro@gmail.com  
* **响应时限：** 我们将在收到您的邮件并在验证身份后的 15 个工作日内给予答复与处理。

---
<br>

<span id="english"></span>

<div align="right">
  <b>Language / 语言:</b> 
  <a href="#chinese"> 中文</a> | 
  <a href="#english"> English</a>
</div>

# Privacy Policy

**Effective Date:** December 9, 2025  
**Last Updated:** December 4, 2026  
**Developer:** yokodev ("we", "us", or "our") 

---

### Introduction
PrecisEQ is a professional digital signal processing (DSP) and audio equalization tool independently engineered by yokodev. We understand the paramount importance of your personal information and are committed to safeguarding your privacy.

**【SPECIAL NOTICE】**  
1. **100% Local On-Device Audio DSP Processing**: All audio equalization, convolution filters, and spatial acoustic processing are executed strictly on your local device in real-time. This Application NEVER records environmental audio, NEVER caches audio recordings locally, and NEVER uploads or streams your <b><u>audio streams</u></b> or <b><u>call content</u></b>.  
2. **No Mandatory Account Registration**: The Application requires no sign-up or user account, and does not collect personally identifiable information such as <b><u>legal names</u></b>, <b><u>national ID numbers</u></b>, <b><u>contacts</u></b>, or <b><u>precise GPS locations</u></b>.
3. **Sensitive personal information and key device/transaction identifiers in this Policy are highlighted in bold and underlined for your explicit attention.**

Please read and understand this Privacy Policy before utilizing our services. Using or continuing to use the Application constitutes your acceptance of the data handling practices outlined herein.

---

### 1. Information Collection and Usage

To deliver stable and reliable audio enhancement capabilities, we collect and process information only within a legitimate, lawful, and necessary scope (purpose, method, and scope detailed below):

#### 1.1 Audio Processing & System Permissions (Important)
* **Audio Recording Permission (`RECORD_AUDIO`)**:
  * **Purpose & Scope**: Requested strictly to capture internal <b><u>digital audio playback streams</u></b> from media apps via standard Android OS routing APIs for local on-device DSP equalization and spatial audio processing.
  * **Method & Statement**: Invoked only when you actively enable the audio processing service. **The Application NEVER activates the hardware microphone for ambient recording, nor does it record, store, or transmit your <b><u>voice or sound data</u></b>.**
* **Media Projection Permission (`MediaProjection`)**:
  * **Purpose & Scope**: Required in select basic operational modes to acquire system audio loopback authorization via a foreground service.
  * **Method & Statement**: Active only upon your authorization for the selected mode. **Solemn Statement: The Application strictly uses this service for audio capture authorization only. It NEVER screenshots, records, stores, or uploads your <b><u>screen graphics</u></b>, <b><u>display contents</u></b>, or <b><u>user interactions</u></b>.**
* **Notification Permission (`POST_NOTIFICATIONS`)**:
  * **Purpose, Method & Scope**: Used solely to display the ongoing real-time operational status and quick controls of the foreground audio processing service in your system notification drawer; no notification content is collected.
* **Wi-Fi & Network State Permissions (`ACCESS_WIFI_STATE` / `ACCESS_NETWORK_STATE`)**:
  * **Purpose, Method & Scope**: `ACCESS_NETWORK_STATE` is used to verify network connectivity for headphone target curve updates, order verification, and analytics; `ACCESS_WIFI_STATE` is used exclusively in the official domestic distribution by the Alipay Client SDK's anti-fraud risk-control module locally to check network connectivity and payment security; **NEVER used for geographic location tracking or nearby hotspot scanning**.
* **Specific App Info & Installation Checks**:
  * **Purpose, Method & Scope**: The Application only checks locally whether specific companion utilities (Shizuku for advanced audio routing) or payment apps (Alipay in the official domestic distribution) are installed to launch the corresponding features or checkout flow. When you actively enable Shizuku advanced routing mode, it reads the names and icons of relevant audio apps strictly on-device for whitelist/blacklist UI display and routing filtering. **We NEVER read, collect, or upload your <b><u>complete list of installed applications</u></b>.**

#### 1.2 Usage Analytics & Basic Runtime Telemetry
* **Purpose, Method & Scope**: To understand feature usage and verify runtime compatibility across devices, **strictly after you accept this Policy**, we collect locally and transmit over HTTPS/TLS via **Firebase Analytics**: <b><u>Android_ID</u></b>, <b><u>app instance identifiers</u></b>, device model, OS version, app package name and version, and **de-identified in-app interaction counts** (screen views, DSP feature and capture configuration heartbeat durations, first-time capture funnel counts, Free/Pro tier status, and target curve QR import/share action counts). **We NEVER collect or upload any <b><u>audio streams</u></b>, custom EQ/calibration values, or the names/package names of third-party apps you choose to share to.**
* During normal usage after Policy acceptance, the Application performs limited public network requests to fetch headphone compensation curves from designated public repositories without proactively reporting unique device identifiers.

#### 1.3 In-App Purchases, Order Verification & Account Authorization
* **Purpose, Method & Scope**: When upgrading to the Pro Edition, restoring purchases, or redeeming codes, verification is processed via authenticated payment providers and the developer's verification server. We cache locally and record/validate on the server <b><u>Order IDs</u></b>, <b><u>payment completion statuses</u></b>, and submitted <b><u>redeem codes</u></b> to grant and maintain Pro entitlements.
* In the official domestic distribution (Alipay), when you actively initiate "Restore Purchases" or "Redeem Code", the Application invokes Alipay account authorization upon your confirmation to obtain a temporary <b><u>auth_code</u></b>, which is encrypted and sent to our verification server to bind and retrieve your historical Pro entitlement records. **We neither receive nor store sensitive financial credentials such as <b><u>credit card numbers</u></b> or <b><u>payment passwords</u></b>.**

#### 1.4 No Advertising Commitment
* **The Application is completely ad-free. We have explicitly disabled Google advertising identifiers (e.g., AD_ID/GAID) and ad-attribution permissions. The Application itself NEVER collects <b><u>OAID (Open Anonymous Device Identifier)</u></b>; solely in the official domestic distribution, the third-party Alipay Client SDK's risk-control module may collect <b><u>OAID</u></b> locally for transaction security and anti-fraud verification, and NEVER for advertising tracking or marketing sharing.**

---

### 2. Third-Party SDK Integrations & Data Sharing

To facilitate secure transactions and usage diagnostics, we integrate trusted third-party SDKs. The SDK directory, data types collected, and processing rules are detailed below:

| SDK Name | Provider | Purpose | Scenario | Collection / Sharing Method | Data Scope | Privacy Policy / Official Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Alipay Client SDK**<br>*(Official Domestic Distribution)* | Ant Group Co., Ltd. | Secure payment processing, Alipay authorization (restore/redeem), and anti-fraud payment risk control | On app initialization of payment environment after Policy acceptance (when not Pro), and when purchasing, restoring purchases, or redeeming codes | Collected locally by SDK and transmitted encrypted to Ant Group payment/risk-control servers | <b><u>OAID (Open Anonymous Device Identifier)</u></b>, <b><u>Android_ID</u></b>, <b><u>Sensor Information</u></b> (sensor list and motion/environment sensor readings), device model, OS parameters, network state, <b><u>Wi-Fi state (BSSID/SSID)</u></b>, <b><u>MAC address</u></b>, <b><u>specific payment app installation state</u></b> (availability of certain fields depends on OS version and permissions) | [Alipay Privacy Policy](https://opendocs.alipay.com/open/54/01g6qm) |
| **Google Play Billing**<br>*(Google Play Distribution)* | Google LLC | Global in-app purchases, order verification, and license restoration | When purchasing or syncing Google Play entitlement status | Collected locally by SDK and transmitted encrypted to Google Play servers | <b><u>Purchase Token</u></b>, <b><u>Order ID</u></b>, <b><u>anonymized Google account identifier</u></b> | [Google Privacy Policy](https://policies.google.com/privacy) |
| **Firebase Analytics** | Google LLC | Analyzing screen views, feature and capture configuration usage durations, first-capture funnel, Pro tier distribution, import/share counts, and runtime compatibility | On app launch and foreground usage after user accepts this Policy (disabled before acceptance or after withdrawal) | Collected locally by SDK and transmitted encrypted to Google LLC servers | <b><u>Android_ID</u></b>, <b><u>app instance ID</u></b>, device model, OS release, app package name and version, de-identified in-app event counts (excluding audio data, custom EQ parameters, and third-party package names) | [Firebase Privacy Policy](https://firebase.google.com/support/privacy) |

Apart from the indispensable SDKs listed above for payment and analytics and the developer's order verification backend, **we do not sell, share, transfer, or publicly disclose personal data to any unrelated external parties.**

---

### 3. Data Storage, Cross-Border Transfer & Security Measures

1. **Storage Location & Cross-Border Transfer**: Order verification tokens collected for domestic operations are stored on the corresponding verification infrastructure. Because we use Firebase Analytics provided by Google LLC for app telemetry, **de-identified in-app event counts, basic device model, OS version, and <b><u>Android_ID</u></b> / <b><u>app instance identifiers</u></b> may be transmitted over HTTPS/TLS encryption to Google LLC servers located outside Mainland China** (Google advertising identifier collection is disabled). If you decline or withdraw consent, such collection and transmission cease immediately.
2. **Retention Period**: We retain information only for the minimum duration strictly necessary to fulfill the service objectives (e.g., active <b><u>purchase tokens / order records</u></b> are maintained throughout the service lifecycle).
3. **Security Protection**: We implement industry-standard protective safeguards, including Android app sandbox isolation and mandatory HTTPS/TLS cryptographic protocols for all remote network transmissions, ensuring protection against unauthorized interception or data breach.

---

### 4. Your Rights (Access, Withdrawal, Deletion, and Revocation)

1. **Review & Consent Withdrawal**: After entering the Application, you may still view the full Terms of Service and Privacy Policy at any time from the bottom of the main screen, or tap **"Withdraw consent"** to revoke your agreement immediately. Upon withdrawal, analytics collection and active processing services stop and the Application returns to the consent prompt.
2. **Permission Revocation**: You may revoke permissions (`RECORD_AUDIO`, notifications, etc.) at any time via Android "Settings > Apps > Permissions". Revoking permissions disables dependent DSP features without impacting unaffected operations.
3. **Data Erasure**: Because the Application maintains no server-side user accounts, all EQ configurations, impulse response files, and custom presets reside exclusively in local device storage. You can permanently erase all local application state by selecting "Clear Storage / Clear Cache" in Android system settings or by uninstalling the Application.
4. **Inquiries & Order Assistance**: If you have questions concerning purchase binding or require assistance regarding order records, please contact us via our official email. We will process and respond to verified inquiries within 15 business days.

---

### 5. Protection of Minors

1. We place immense priority on safeguarding minors. This Application is designed for users with full civil capacity. Minors should review this policy under the supervision of a legal guardian.
2. Minors are strictly prohibited from executing in-app purchases or Pro upgrades without prior explicit authorization from their legal guardians.

---

### 6. Changes to this Privacy Policy

We may update this Privacy Policy periodically to reflect legal or technical changes. Material modifications will be notified via in-app prompts or version release notes. Continued use of our Application following an update signifies your acceptance of the revised terms.

---

### 7. Governing Language

This Privacy Policy is executed in Chinese and translated into English for convenience. In the event of any discrepancies or ambiguities between the Chinese version and any translated edition, the **Chinese version shall prevail**.

---

### 8. Contact Us

If you have questions, feedback, or complaints regarding this Privacy Policy or personal data practices, please reach out via:

* **Email:** yokodev.pro@gmail.com  
* **Response Window:** We review and reply within 15 business days upon identity verification.
