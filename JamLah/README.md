# JamLah Privacy Policy

Updated 29 December 2026

JamLah helps you compare traffic at the Woodlands Causeway and Tuas Second Link. This policy covers the iOS app and explains what happens when you check traffic, view a map or turn on alerts.

## 1. Information you provide

You can check crossing times without creating an account or providing a name, email address, phone number or payment details. The checkpoint images come from public traffic cameras. Viewing them does not use your phone’s camera.

### Optional crossing reports

On the Map, **Record & share** starts location updates for one crossing without signing in. GPS recording starts within 3 km of either end of the Causeway or Second Link. Updates continue in the background and with the screen locked. Use **Cancel** or **Stop recording** to stop them. Tracking ends automatically at the opposite checkpoint, on leaving the area after recording starts or after six hours.

The GPS trail, individual timestamps, distance and slow-traffic estimate stay in memory on your phone. Starting another trip or terminating the app clears them. At the start of recording, every minute and at the finish, JamLah sends the crossing, direction when known, crossing duration rounded to minutes, completion status and a fresh random code for this trip. The code lets the server update the same report. Reports omit names, email addresses, account and device IDs, coordinates and exact GPS timestamps.

Unfinished reports expire after three minutes without updates. Completed reports expire after an hour. Only completed reports contribute to the median displayed by route and direction. When a single report is available the median equals that report. Stopping a trip prevents future updates. Network services can see your IP address and request times, and OpenFreeMap receives requests for the map areas you view.

## 2. Traffic, maps and exchange rates

When JamLah opens or returns from the background, it contacts Cloudflare to estimate the country from your public IP address. Cloudflare receives your IP address and standard connection information. JamLah reads the country code to suggest a travel direction without requesting GPS access. It saves the selected direction on your device and discards the lookup response. You can change the direction on Home. Roaming and VPNs may affect the suggestion.

JamLah requests traffic estimates, forecasts and exchange rates from its servers. The app also retrieves camera listings and images from [data.gov.sg](https://data.gov.sg/) and displays Google Maps. These requests share connection information, including your IP address and request time, with the services that receive them. A direction or simulated location you select in the app is a manual choice, not a GPS reading.

### Google Maps and directions

The Home screen loads Google Maps in embedded web views. Maps can load before you tap them. Google receives requests for the selected checkpoint routes and may process your IP address, device and browser information, cookies, approximate location and interactions with the map. JamLah’s route service may also request estimates from Google Maps for fixed checkpoint endpoints. These endpoints do not represent your device’s GPS position.

Google handles this information as described in the [Google Privacy Policy](https://policies.google.com/privacy). See the [JamLah Terms of Use](TERMS.md), [Google Terms of Service](https://policies.google.com/terms) and [Google Maps Additional Terms](https://www.google.com/help/terms_maps/).

## 3. Notifications

Notifications are optional. When you enable them, Apple Push Notification service and Firebase Cloud Messaging process device and app identifiers and registration tokens to deliver traffic alerts and announcements. Turning notifications off in JamLah asks Firebase to unsubscribe the app from announcements and delete its messaging token. You can also block alerts in iOS Settings.

## 4. Advertising and third-party services

JamLah uses Google Mobile Ads (AdMob). Google may process IP addresses, approximate location, device identifiers, ad interactions and diagnostic information to deliver and measure ads, prevent fraud and troubleshoot problems. Google Maps may receive map interactions and technical information. See [Google’s Privacy Policy](https://policies.google.com/privacy) and [Firebase privacy information](https://firebase.google.com/support/privacy). You can review app permissions in iOS Settings under Privacy & Security.

From iOS build 8, JamLah checks Google’s consent status before requesting a banner. Where a consent form is required, you can review your choices in JamLah under **Settings → Ad privacy choices** when available. You can use the traffic features without agreeing to tracking.

If you allow tracking, AdMob may use the advertising identifier to link activity across apps and websites for personalized advertising and measurement. If you decline the iOS prompt, JamLah requests non-personalized ads. Ads may still use limited information such as your IP address for approximate location, delivery and fraud prevention. Change your choice under **iOS Settings → Privacy & Security → Tracking**. Read [how Google uses information from partner apps](https://policies.google.com/technologies/partner-sites).

## 5. Storage and retention

JamLah saves preferences such as language and appearance locally. Deleting the app removes its local settings. The traffic dashboard counts requests by hour and endpoint without storing IP addresses or device identifiers in those counts. Server and hosting logs may separately contain connection information for operations and troubleshooting. Retention varies by service. Deleting the app does not delete provider logs or support emails.

## 6. Support and privacy requests

When you email us, we receive your email address and any details you include. We use this information to respond and follow up on your request. To ask about retention, access, correction or deletion, email [yeoufuh@gmail.com](mailto:yeoufuh@gmail.com) with the subject “JamLah privacy”. Please do not include passwords or notification tokens.

## 7. Children’s privacy

If you believe a child has shared personal information with JamLah, contact us so we can investigate and address the request.

## 8. Updates

Changes will appear on this page with a revised effective date.

[JamLah support](SUPPORT.md)
