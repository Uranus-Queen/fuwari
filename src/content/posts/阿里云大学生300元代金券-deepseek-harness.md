---
title: 阿里云大学生300元代金券+DeepSeek Harness
published: 2026-12-28
tags:
  - AI
draft: false
---
# 阿里云百炼免费额度 + DeepSeek Harness 配置教程

> 大学生认证后可领阿里云百炼免费额度，接入 DeepSeek Harness 后即可免费使用 Qwen、DeepSeek、GLM 等多种模型。

---

## 第一步：完成阿里云大学生认证

打开认证页面，按提示完成学生身份认证：

👉 [阿里云大学生认证](https://university.aliyun.com/)

认证通过后，百炼平台会发放免费额度（新人约 100 万 tokens/模型，90 天有效），另有 300 元代金券。

---

## 第二步：获取 API Key

打开百炼密钥管理页面：

👉 [百炼 API Key 管理](https://bailian.console.aliyun.com/cn-beijing/flow-agent/settings/api-key)

### 2.1 创建密钥

点击右上角 **「创建 API-KEY」** 按钮：

![创建密钥](https://image.ikaros.page/Snipaste_2026-12-28_14-43-06.png)

### 2.2 填写信息

- **归属业务空间**：保持默认业务空间即可
- **描述**：随意填写，记住用途就行（例如 `deepseek-harness`）
- **权限**：保持「全部」

填完点击 **「确定」**：

![填写描述](https://image.ikaros.page/Snipaste_2026-12-28_14-48-48.png)

### 2.3 复制密钥和请求地址

创建成功后会弹出「API 快捷接入」对话框，需要复制两样东西：

1. **API Key**（密钥）—— 点击右侧「复制」按钮
2. **OpenAI 兼容地址**（Base URL）—— 在下方三个地址中选中间的「OpenAI 兼容地址」复制

![复制密钥和地址](https://image.ikaros.page/Snipaste_2026-12-28_14-51-21.png)

> ⚠️ **重要**：密钥只显示这一次，离开对话框后无法再查看。务必当场复制保存好；如果丢了，只能重新创建。密钥不要发给任何人，泄露后他人可以你的身份调用并产生费用。

---

## 第三步：下载 DeepSeek Harness

👉 [DeepSeek Harness 下载](https://www.deepseek.com/en/harness/)

下载对应系统的安装包，安装后打开。

---

## 第四步：在 Harness 中添加模型供应商

### 4.1 打开设置

点击左下角 **「… 更多」**，打开设置页面：

![打开设置](https://image.ikaros.page/20261228150538430.png)

### 4.2 创建自定义供应商

进入 **设置 → 模型 → 自定义模型 API**，点击创建提供商，按下表填写：

| 字段 | 填写内容 |
|---|---|
| Provider ID | `aliyun`（小写字母开头即可） |
| 显示名称 | `aliyun`（随意，方便自己识别） |
| API 地址 | 第二步复制的 **OpenAI 兼容地址** |
| API 协议 | 选择 **OpenAI Chat Completions** |
| API 密钥 | 第二步复制的 **API Key** |

填写完成后，点击右下角 **「获取可用模型」**，模型列表会自动拉取填充：

![填写供应商信息](https://image.ikaros.page/20261228150936446.png)

### 4.3 选择模型开始使用

回到主界面，点击输入框右下角的模型名称，弹出模型列表，任选一个即可开始对话。百炼平台上可用的模型很多，例如：

- `qwen3.8-max-0902`（通义千问旗舰）
- `deepseek-v4.1-flash`（DeepSeek 快速版）
- `glm-5.3` / `glm-5.4`（智谱 GLM）
- `kimi/kimi-k2.8-preview`（Kimi）
- `MiniMax/MiniMax-M4`（MiniMax）

![选择模型](https://image.ikaros.page/20261228151125726.png)

---

## 常见问题

**Q：免费额度用完了会扣钱吗？**
A：不用担心。单个模型的 100 万 tokens 免费额度用完后，后续调用扣的是账户里的 300 元代金券，不会直接扣现金。注意不要开启「用完即停」——开了之后免费额度一用完模型就无法调用，300 元代金券也用不上了。这个开关默认是关的，保持默认即可。

**Q：密钥丢了怎么办？**
A：回到 [百炼密钥页面](https://bailian.console.aliyun.com/cn-beijing/flow-agent/settings/api-key) 重新创建一个，旧的可以删掉。

**Q：获取不到模型列表？**
A：检查 API 地址是否填的是「OpenAI 兼容地址」（不是 API Host 或 DashScope 地址），协议是否选了 OpenAI Chat Completions，密钥是否复制完整。
