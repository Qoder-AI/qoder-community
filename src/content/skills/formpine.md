---
name: formpine
title: FormPine Forms and Surveys
description: Build a registration form, preview it privately, then publish a link, QR code and responsive embed after review.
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

## Use case

An event organizer needs one signup form for a printed poster and a mobile site. Review the fields before publication. After embedding, check the mobile layout and verify one approved test registration in the response inbox.

## Example

> Draft a workshop signup with a session picker and optional email. Show me the preview before publishing.

## Notes

Local validation requires Node.js 18+ on macOS or Linux. Hosted operations require a provider account and browser OAuth. Review the requested scopes and any quota use. Approve publication and site changes separately.

From the installed skill directory, check a local sample. Expect valid and local to both be true.

```sh
PINE_NO_ACCOUNT=1 node scripts/formpine.mjs validate --file examples/event-registration.json
```

## Related workflows

[contact-form](https://github.com/qiayanai/formpine-workflows/tree/main/skills/contact-form), [survey-builder](https://github.com/qiayanai/formpine-workflows/tree/main/skills/survey-builder), [waitlist-form](https://github.com/qiayanai/formpine-workflows/tree/main/skills/waitlist-form)
