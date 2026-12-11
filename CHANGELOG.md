# Changelog

All notable changes to `hypersender-node` will be documented in this file.

## v1.1.0 - 2026-12-11

* `otp.requestCode` now sends `useNumber`, `useLetter` and `allCapital` by default (true, false and false), so you can leave them out. `name` is now required. Without these fields the API rejects the request with a 422 error.
* `otp.generateLink` now sends `expires` (1800) and a default text for any message you leave out, so `message: {}` is enough. `name` and both `callback` URLs are now required, and `chatId` is gone because the API doesn't use it: whoever sends the prefilled message gets verified.
* OTP responses are typed as `201`, matching the API.

**Full Changelog**: https://github.com/hypersender/hypersender-node/compare/v1.0.2...v1.1.0

## v1.0.2 - 2026-11-30

* The npm package page's Homepage link now points to https://hypersender.com, and the README links the site. The docs stay linked from the README.

**Full Changelog**: https://github.com/hypersender/hypersender-node/compare/v1.0.1...v1.0.2

## v1.0.1 - 2026-11-23

* The npm package page's Homepage link now points to the Node SDK docs: https://docs.hypersender.com/v2/packages-and-sdks/node/installation

**Full Changelog**: https://github.com/hypersender/hypersender-node/compare/v1.0.0...v1.0.1

## v1.0.0 - 2026-11-23

* First release: `Hypersender` facade for WhatsApp, SMS, OTP and Enterprise, configured from the same env vars as the Laravel package. 43 endpoints with typed requests, responses and errors.

**Full Changelog**: https://github.com/hypersender/hypersender-node/commits/v1.0.0
