# 1.0.0 (2026-12-09)


* refactor!: split the app into domain, application, infrastructure and presentation ([7f46689](https://github.com/alima-vfconsultancy/hackaton-claude/commit/7f466897f72b027aaacebd1abb74716231057018))


### Bug Fixes

* **allergies:** use ink text on the amber AI-check warning ([afa7623](https://github.com/alima-vfconsultancy/hackaton-claude/commit/afa7623a86993aa26656d12b8c050bb093347d6c))
* **allergy:** show the possible-risk card with ink text on amber fill ([3b46e64](https://github.com/alima-vfconsultancy/hackaton-claude/commit/3b46e64a5250ba38801306c92ab3e53d65b8588e))
* **calendar:** stop dot from shifting the grid and today/selected colors clashing ([dd50a06](https://github.com/alima-vfconsultancy/hackaton-claude/commit/dd50a06ad621d3e421eca8149785bec7990280c0))
* **deps:** regenerate package-lock.json broken by the main merge ([1a30e64](https://github.com/alima-vfconsultancy/hackaton-claude/commit/1a30e6488577a10b6c4cdeeaece034572d3fb06d))
* **deps:** repair package-lock.json broken by the main merge ([7f655b9](https://github.com/alima-vfconsultancy/hackaton-claude/commit/7f655b921d40a2f3bc0eb29767fcb418a94cc64c))
* harden backup validation and keep edit semantics after the refactor ([dc5023e](https://github.com/alima-vfconsultancy/hackaton-claude/commit/dc5023ec6c46d604dbc3f0cfb019d716ba65f538))
* **nav:** shorten bottom-nav labels so five fit at 360px ([7c008e2](https://github.com/alima-vfconsultancy/hackaton-claude/commit/7c008e24b28e240d7861277099cc0779f6baafc7))
* **pwa:** do not lock the installed app to portrait orientation ([69c4080](https://github.com/alima-vfconsultancy/hackaton-claude/commit/69c4080f8470de71eeb17d39cad0896022c95bc4))
* **reminders:** alert once per dose and update the counter right away ([c975089](https://github.com/alima-vfconsultancy/hackaton-claude/commit/c9750891b30568ea80933191ffb864e35913a751))
* **reminders:** tell the user when a notification button changed nothing ([bedfc30](https://github.com/alima-vfconsultancy/hackaton-claude/commit/bedfc30e28456cdeac44e4195d4dc5db9b18ae8b))
* **review:** leave unread required fields empty and highlighted ([d668116](https://github.com/alima-vfconsultancy/hackaton-claude/commit/d668116aaf982f8694c31d82aed688b8ac945fba))
* **review:** show validation and save errors where the user can see them ([451f0f9](https://github.com/alima-vfconsultancy/hackaton-claude/commit/451f0f93f292ce59908cfb00a59a3c7010aaae2e))
* update node version in release action ([ae551bb](https://github.com/alima-vfconsultancy/hackaton-claude/commit/ae551bbd4991b5da8869305ddfd47ea880bc23ea))
* use the brand amber for the snoozed dose status ([4cbbe52](https://github.com/alima-vfconsultancy/hackaton-claude/commit/4cbbe52cdfc8627badca1821c70f05b2dbcdcfff)), closes [#F2A23A](https://github.com/alima-vfconsultancy/hackaton-claude/issues/F2A23A)


### Features

* **allergies:** give allergies their own bottom-nav tab ([50cb38c](https://github.com/alima-vfconsultancy/hackaton-claude/commit/50cb38c514b8a799ab629d1f93035589bc277607))
* apply the Dose Certa visual identity ([7acfcaa](https://github.com/alima-vfconsultancy/hackaton-claude/commit/7acfcaaa56ade634d19ab716b909324d65925138))
* **calendar:** add AgendaService (getDayAgenda, getDatesWithDoses) ([72c681f](https://github.com/alima-vfconsultancy/hackaton-claude/commit/72c681fa3a7a594572d9946c2e6af83dd34a665a))
* **calendar:** add empty day agenda scaffold ([c45f71b](https://github.com/alima-vfconsultancy/hackaton-claude/commit/c45f71bf321b01023bbad55b57c177ea4bf7e897))
* **calendar:** add the Calendário tab (month grid + day agenda) ([87a4531](https://github.com/alima-vfconsultancy/hackaton-claude/commit/87a4531297cccceba51757c8d9924f30cf332669))
* **calendar:** expose AgendaService on the Application object ([c53a462](https://github.com/alima-vfconsultancy/hackaton-claude/commit/c53a462af9e1b7ef513163af378290729b58d8e5))
* **calendar:** include logged doses of existing medications in the day agenda ([7ec4ed6](https://github.com/alima-vfconsultancy/hackaton-claude/commit/7ec4ed601a07ab3f5e915a89682b94fe194fabf7))
* **calendar:** predict, de-duplicate and sort day agenda entries ([d774d0f](https://github.com/alima-vfconsultancy/hackaton-claude/commit/d774d0ff92dfe97adcd1645b7c99bf122a673839))
* **layout:** adapt screens to desktop widths ([894b0d2](https://github.com/alima-vfconsultancy/hackaton-claude/commit/894b0d2d472645cb36ec959910a528c19b174cc4))
* **layout:** add responsive app shell and side navigation ([627579d](https://github.com/alima-vfconsultancy/hackaton-claude/commit/627579d1643dd5e25e1ee861f832ad77c5879cf4))
* **ocr:** clean up prescription photos with adaptive filters and deskew ([30a3672](https://github.com/alima-vfconsultancy/hackaton-claude/commit/30a36720a7243c129ca63c14fc1a3ac96348d184))
* **ocr:** fix common OCR misreads before parsing the prescription ([018bff1](https://github.com/alima-vfconsultancy/hackaton-claude/commit/018bff1596ba8e204330cfe9a4aa5d137bf62af6))
* **ocr:** read image variants in several passes and merge lines by overlap ([968d6f1](https://github.com/alima-vfconsultancy/hackaton-claude/commit/968d6f1bae3d8cbf0ab6331c4da6e64c8f401ea6))
* register allergies and check prescriptions with AI ([6b9f0ea](https://github.com/alima-vfconsultancy/hackaton-claude/commit/6b9f0ea1a5380a86a3956da87083b24a7c48d703))
* register allergies and check prescriptions with AI ([bc54138](https://github.com/alima-vfconsultancy/hackaton-claude/commit/bc5413858ee8109a323530f3cce93f358c321b67))
* **reminders:** invite to turn on reminders on Hoje and show blocked permission ([b72a70a](https://github.com/alima-vfconsultancy/hackaton-claude/commit/b72a70a9f260443061fb1c360ea32064476c56b4))
* **reminders:** show the browser popup without a service worker, like WhatsApp Web ([02fbbdd](https://github.com/alima-vfconsultancy/hackaton-claude/commit/02fbbdd42c05491c0bd04eef67ca0d4eb3f23868))
* **reminders:** take or snooze a dose from the notification buttons ([5ec44af](https://github.com/alima-vfconsultancy/hackaton-claude/commit/5ec44aff0207b19b10cf95346a1bd7d22c123cc3))


### BREAKING CHANGES

* IndexedDB schema is now version 2 and prototype data is
discarded on upgrade; backup files use version 2 and v1 backups are
rejected.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
