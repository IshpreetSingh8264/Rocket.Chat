---
'@rocket.chat/apps': patch
'@rocket.chat/apps-engine': patch
---

Include the interaction triggerId in the viewClosed payload, so an app can open or push a modal from executeViewClosedHandler.
