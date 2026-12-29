<p align="center">
  <img src="images/icon.png" width="88" alt="iPaAxis">
</p>
<h1 align="center">iPaAxis</h1>
<p align="center"><strong>为 iPhone 和 iPad 打造的应用管理工具</strong></p>
<p align="center">
  <a href="https://ipaaxis.com/">访问官网</a> ·
  <a href="https://ipaaxis.com/#progress">开发进度</a> ·
  <a href="https://github.com/czvs/iPaAxis/issues">反馈建议</a>
</p>

用 iPaAxis 查找 App Store 旧版本，订阅软件源，管理自己的 IPA。想知道某个功能从哪一版开始改变，可以搜索历次更新说明。准备重签时，也能先检查证书是否匹配、还有多久到期。

**开发中 · 暂未开放下载或内测。** 这里记录产品进展，客户端源码和测试包暂未公开。

<p align="center">
  <img src="images/store.png" width="30%" alt="商店，按地区搜索 App Store">
  <img src="images/sources.png" width="30%" alt="IPA 资源，管理已订阅的软件源">
  <img src="images/signing.png" width="30%" alt="签名，查看证书、安装通道与到期提醒">
</p>

<p align="center"><sub>开发版界面 · 商店来自模拟器，IPA 资源和签名来自 iPhone 实机。</sub></p>

## App Store 历史版本下载与旧版安装

**开发版已支持查询。** 选择商店地区，用应用名称、App ID 或商店链接搜索。打开「历史版本」，可以按关键词查更新说明。记录来自 Apple 公开页面，可能不完整。

**已购应用的旧版本下载和原生安装还在开发中。** 这条流程使用商店授权，无需自己提供签名证书。能否降级取决于旧版本是否仍可下载，以及它是否兼容当前设备。

## 软件源订阅与 IPA 管理

**开发版已支持。** 订阅你信任的软件源，按分类浏览应用，查看源里提供的历史版本和系统要求。需要授权的内容仍由来源方管理。

从「文件」导入自有 IPA 后，可以比较两份文件的版本号、构建号和扩展变化，或单独导出其中一个版本。应用库把 App Store 与 IPA 分开管理，查看本地文件无需登录 Apple 账号。

## IPA 签名安装与证书管理

**本地签名正在测试。** 使用自有 P12 签名证书和匹配的描述文件，先检查主应用与扩展，再生成一份签名副本，保留原包。签名副本已在 Mac 上通过验证，从 iPhone 导入证书到完成安装的全流程仍需真机验证。iPaAxis 不提供签名证书。

## Apple ID 自签与自动续签

**开发版已有到期提醒。** 可以查看证书和描述文件的有效期，提前安排重签。个人开发者账号签名和到期前自动续签仍在规划中，目前提醒不会替你续签。

## 隐私与反馈

本地文件管理和证书处理在设备上进行。搜索商店会访问 Apple，刷新订阅会访问你添加的软件源。

欢迎在 [Issues](https://github.com/czvs/iPaAxis/issues) 提出建议。这里的讨论对所有人可见，请勿上传账号信息、证书、私钥、描述文件、配对文件、设备标识或 IPA。截图请先遮住个人信息。
