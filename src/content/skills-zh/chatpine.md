---
name: chatpine
title: ChatPine 网站智能客服
description: 从指定的帮助文档整理客服知识库，测试问答和转人工，并验证网站挂件是否加载。
author: qiayanai
source: community
githubUrl: https://github.com/qiayanai/chatpine
docsUrl: https://chatpine.com/skills/
category: development
tags: [customer-support, live-chat, knowledge-base]
roles: [developer, pm, marketer]
featured: false
popular: false
isOfficial: false
installCommand: npx skills add qiayanai/chatpine --skill chatpine -a qoder
date: 2026-12-31
---

## 使用场景

商店调整了退货规则。从指定页面提取事实，排除隐私信息并审核改动。用一个有明确答案的问题和一个需要人工处理的例外测试，再到指定域名核对挂件。

## 示例

> 根据退货说明起草客服问答。更新网站前先展示改动和两道测试问题。

## 使用说明

本地校验需要 macOS 或 Linux 和 Node.js 18 以上版本。云端操作需要产品账号和浏览器授权。请核对权限和额度消耗，分别确认发布和网站变更。

进入安装后的技能目录，校验本地示例。返回的 valid 和 local 都应为 true。

```sh
PINE_NO_ACCOUNT=1 node scripts/chatpine.mjs validate --file examples/returns.json
```

## 相关场景

[customer-support-chatpine](https://github.com/qiayanai/chatpine-workflows/tree/main/skills/customer-support-chatpine), [faq-chatbot](https://github.com/qiayanai/chatpine-workflows/tree/main/skills/faq-chatbot), [live-chat-widget](https://github.com/qiayanai/chatpine-workflows/tree/main/skills/live-chat-widget)
