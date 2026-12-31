---
name: formpine
title: FormPine 在线表单与问卷
description: 创建报名表，先私下预览。确认后发布填报链接，获取二维码和响应式嵌入代码。
author: qiayanai
source: community
githubUrl: https://github.com/qiayanai/formpine
docsUrl: https://formpine.com/skills/
category: marketing
tags: [forms, surveys, waitlist, qr-code]
roles: [developer, pm, marketer]
featured: false
popular: false
isOfficial: false
installCommand: npx skills add qiayanai/formpine --skill formpine -a qoder
date: 2026-12-31
---

## 使用场景

活动负责人希望海报扫码和官网报名共用一份表单。先检查字段，确认发布后分别验证二维码和移动端嵌入效果。经授权提交一条测试报名，在收件箱核对结果。

## 示例

> 做一份工作坊报名表，场次必选，邮箱选填。先给我看预览，确认后再发布。

## 使用说明

本地校验需要 macOS 或 Linux 和 Node.js 18 以上版本。云端操作需要产品账号和浏览器授权。请核对权限和额度消耗，分别确认发布和网站变更。

进入安装后的技能目录，校验本地示例。返回的 valid 和 local 都应为 true。

```sh
PINE_NO_ACCOUNT=1 node scripts/formpine.mjs validate --file examples/event-registration.json
```

## 相关场景

[contact-form](https://github.com/qiayanai/formpine-workflows/tree/main/skills/contact-form), [survey-builder](https://github.com/qiayanai/formpine-workflows/tree/main/skills/survey-builder), [waitlist-form](https://github.com/qiayanai/formpine-workflows/tree/main/skills/waitlist-form)
