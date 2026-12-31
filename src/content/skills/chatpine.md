---
name: chatpine
title: ChatPine Website Support
description: Build a support knowledge base from selected documentation, test answers and verify a website chat widget.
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

## Use case

A shop is changing its return policy. Extract facts from the selected pages, exclude private data and review the proposed changes. Test one documented question and an exception that should go to a human. Check the widget on the intended domain.

## Example

> Draft answers from my returns guide. Show a diff and propose two test questions before updating the site.

## Notes

Local validation requires Node.js 18+ on macOS or Linux. Hosted operations require a provider account and browser OAuth. Review the requested scopes and any quota use. Approve publication and site changes separately.

From the installed skill directory, check a local sample. Expect valid and local to both be true.

```sh
PINE_NO_ACCOUNT=1 node scripts/chatpine.mjs validate --file examples/returns.json
```

## Related workflows

[customer-support-chatpine](https://github.com/qiayanai/chatpine-workflows/tree/main/skills/customer-support-chatpine), [faq-chatbot](https://github.com/qiayanai/chatpine-workflows/tree/main/skills/faq-chatbot), [live-chat-widget](https://github.com/qiayanai/chatpine-workflows/tree/main/skills/live-chat-widget)
