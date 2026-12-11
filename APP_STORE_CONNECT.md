# Veto: App Store Connect submission fixes

These are prepared recommendations, not changes already made in App Store Connect.

| Screenshot error | Where to fix | Proposed entry/action |
| --- | --- | --- |
| Privacy Policy URL missing | App Privacy > Privacy Policy | Use the verified live privacy.html page after publication. |
| Primary category missing | General > App Information > Category | Utilities is the suggested primary category for an everyday decision tool. Entertainment is a possible secondary category. Choose Games instead only if that best reflects how you present the app, then complete its applicable fields. |
| Content Rights Information missing | General > App Information > Content Rights | Based on current code, no external content feeds are accessed. If all bundled assets are yours or properly licensed and you do not show/access other third-party content, select the applicable no-third-party-content answer. Review all assets; this source audit is not proof of ownership. If third-party content is present, accurately declare it and verify the rights. |
| Admin must provide app privacy information | App Privacy > Get Started | An authorized account role must complete AND publish the privacy questionnaire. Current source supports a proposed “No, we do not collect data from this app” answer under Apple's developer/partner collection definition. Confirm the uploaded build matches the audited code and includes no additional SDKs or collection. Nearby transfer to players is described in the policy; do not claim no data ever leaves the device. |
| Price tier missing | Pricing and Availability > price schedule | If your intended release is free, select Free / 0.00 and save; otherwise choose your intended paid price. Do not assume it is configured automatically. |
| English (U.S.) Support URL missing | iOS App Version 1.0 > Product Page Information | Use the verified live support.html URL and save. |

## Suggested App Review notes

Veto is a decision-making utility with standalone games and Nearby Play. No app account or demo login is required. To test nearby multiplayer, install the same version on two compatible nearby devices, allow Local Network access, and keep both apps open. On the first device, open Nearby Play and host a lobby with a display name. On the second, enter a display name and the six-character code, then select the intended host if prompted. The host selects the game and starts the round. Nearby Play supports four devices including the host. The lobby code does not enable internet multiplayer. Leaving or backgrounding the host app ends the session.

## Verify before submitting

- Both public URLs are live, correct, and accessible without login.
- The support email is real, monitored, and authorized for public display.
- The uploaded build has the same privacy behavior as main commit a39e3d7834b5109bee6f9e3d59476d707bff8934.
- Add an accessible privacy-policy link inside the app if not already present; the audited main source did not contain a policy URL. This package does not modify Swift code.
- App Privacy answers are published, not only drafted.
- Other fields such as age rating, build selection, export compliance, and screenshots are complete if Apple requests them.

## Official references

- https://developer.apple.com/app-store/app-privacy-details/
- https://developer.apple.com/help/app-store-connect/reference/app-information/app-and-compliance-information/
- https://developer.apple.com/help/app-store-connect/manage-app-pricing/set-a-price/
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

