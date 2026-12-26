---
lang: en
title: Privacy Policy
permalink: /en/privacy/
alt: /privacy/
description: What information the FlexTrip app stores, where it is stored, and who receives it.
---
# Privacy Policy

<p class="meta">Effective date: December 26, 2026 (app 1.3.0) · Previous version: December 9, 2026</p>

Flex Trip Planner ("FlexTrip" or "the app"; Korean name 여행 계획 수립) stores your travel plans **on your device**. You can use it without an account. The developer's server keeps your trip data only if you choose to create a **FlexTrip account** and use server storage or the web app (section 12). This policy explains what information the app handles and where it goes depending on the features you choose to use.

## 1. Information the developer collects
The app contains no analytics tools and no ads, and it does not track you. If you do not create a FlexTrip account, the only information the developer receives directly is the "Error reports" described below. If you create an account and use server storage or the web app, the developer receives and keeps the information in section 12. Error reports are diagnostic information for fixing the app, designed not to contain anything that identifies you.

### Error reports
If the app hits an error or closes unexpectedly, it asks you "Send an error report?" and sends one only if you choose Send (the default setting is "Ask on error"). If you choose "Always send" in **Settings › Error reports**, reports are sent without asking. Before sending, "Show what will be sent" shows the exact report, and choosing "Don't send" deletes that report from your device. Error reports are not linked to any account or unique device identifier and are never used for advertising or tracking.

- **What is sent**: app version and build number, operating system and version, device type (for example iPhone, iPad, or an Android device's manufacturer and model), the error's name, message, and location (function names and line numbers in the app's code), the kind of screen where it happened (for example trip details), and when it happened.
- **What is never sent**: trip or place names, addresses, coordinates, notes, photos, search text, email addresses or phone numbers, device name, advertising identifiers, or cloud account information. Because error messages can contain such text, the app removes quoted text, links, email addresses, coordinate-like numbers, and long numbers before sending.
- **Recipient**: The report is stored as an issue in the developer's private GitHub repository (operated by GitHub, Inc.), visible only to the developer. GitHub's [Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) applies. As with any internet connection, GitHub's servers may receive your device's IP address, but the IP address is not part of the report and the developer never receives or sees it.
- **Purpose and retention**: Reports are used only to find and fix errors. Reports are deleted once the cause is fixed, and in any case within one year of receipt.

### FlexTrip web subscription
In **Settings › FlexTrip 웹 구독** (FlexTrip web subscription) you can buy a subscription for the web app and server storage. Payment is handled by the Apple App Store or Google Play, and the developer never receives your payment method. The information used to link a subscription to your account is listed in section 12.

## 2. Information stored on your device
The following information you enter or choose is stored in the app's storage on your device. It leaves your device only when you use the features in sections 3, 5 and 12:

- Trips: title, dates, number of travelers, start and end places, daily plans and visit order, transport modes, costs and currencies, notes
- Places: name, coordinates, address, type, time zone, notes
- Photos you attach to places
- Visit notes: text notes you add to a visit, and voice recordings with their transcripts (recorded on iPhone, Apple Watch, or Android devices)
- App settings (theme, default currency, error report setting, and so on)
- Error reports not yet sent (up to 5, deleted after 7 days)
- Diagnostic log: numbers such as screen positions and scroll heights, plus state names (the most recent 3,000 lines). It contains no trip or place content and leaves your device only when you share it yourself from **Settings › Send diagnostic log**.
- AI agent connection (MCP) settings: whether it is on, the gateway address, whether it is read-only, and the recent request log (tool name, time, success or error, and duration of the last 50 requests). The app token is kept only in the device's secure storage (iOS Keychain, Android Keystore) (see section 5).

## 3. Information shared when you use certain features

| Feature | Information shared | Recipient |
| --- | --- | --- |
| Place search, dropping a pin, and fetching an address (iOS) | Search text, visible map area, coordinates of the pin or place | Apple (Maps, MapKit) |
| Showing the Apple Maps place card (iOS 18 or later) | The place's Apple Maps identifier | Apple (Maps) |
| Place search, dropping a pin, and fetching an address (Android) | Search text, coordinates of the pin or place | The device's location services (Google) |
| Map display (Android) | Visible map area | Google Maps SDK |
| Cloud backup, restore, and export | Backup files (the trip and place data in section 2) and exported files | The Google Drive, Dropbox, or iCloud account you connect |
| iCloud sync across devices (iOS, if turned on) | The trip and place data in section 2 | The private database of your iCloud account (Apple CloudKit) |
| FlexTrip server storage (if chosen; section 12) | The trip and place data in section 2, photos, voice recordings, account information | The developer's server (flex-trip.net) |
| Sharing trip plans with the developer's travel apps (iOS) | Trip name and dates; each visit's place name, address, coordinates, place type and planned times, and visit notes (text, transcripts and voice recording files) | A shared app-group folder on the same device and the private database of your iCloud account (Apple CloudKit). Only the developer's Trip Route (TripRoute) and Trip Photo (TripPhoto) apps read it. If you use FlexTrip server storage and connect those apps to the same account, they get the plans from the developer's server (section 12) |
| External directions (including CarPlay) | Names and coordinates of the start and destination, transport mode | The map or navigation app you choose (Naver Map, KakaoMap, TMAP, Google Maps, Apple Maps) |
| Sharing files | The files you choose | The app you choose in the share sheet |
| Error reports (section 1) | The error report | The developer's private GitHub repository (GitHub, Inc.) |
| Travel product links (see "Affiliate links" below) | The search conditions in the link you tap (for example city and dates) | The affiliate platform Travelpayouts (Travelspark Limited) and the selling site |
| AI agent connection (MCP, if turned on; see section 5) | The information in section 2 that the AI agent you chose requests, such as trips, places, schedules, transport, costs and checklists, and export or backup files it requests | The gateway whose address you enter (operated by you) and the AI agent connected to it (a third-party service you choose). It is never sent to the developer's servers |
| Receiving a place shared from another map app | If the shared link is a short link (maps.app.goo.gl, naver.me, kko.to, and so on), the link address, to find the place's location | The link server of the map company that made the link (Google, NAVER, Kakao, Apple) |

When you receive a place shared from another map app, its name, address, and location are stored on your device only when you save it in the place form. The app sends only the link address to the short-link server and reads only the original map address that the server returns.

### Affiliate links
Some links to selling sites, such as in finding stays and flights, finding tickets and tours, and checklist suggestions, are affiliate links. When you tap one, your device's browser goes to the selling site through Travelpayouts, and if you book there, the selling site pays the developer a small commission (the price is the same). The link contains only fixed values for the developer's affiliate account and the link's location in the app (for example, finding stays) and the search conditions you are looking for (city, dates, and so on); it never contains values that identify you or your device. After you leave the app, the privacy policies of Travelpayouts and the selling site apply. Turning off **Settings › Show travel product suggestions** hides affiliate links.

This information is shared only when you use the feature, and the recipient's privacy policy applies. Apart from error reports and the data you store on the server with a FlexTrip account (section 12), the developer does not receive this information.

## 4. Connecting cloud accounts
- **Google Drive**: The app requests only the `drive.file` scope. It can access only files the app created (backups and exports in the FlexTrip folder) and cannot see your other Drive files.
- **Dropbox**: The app can access only its own app folder (`Apps/FlexTrip`). Your account name and email are used only to show which account is connected.
- **iCloud** (iOS): Backups use the FlexTrip folder in your iCloud Drive. If you turn on sync across devices, trip and place data syncs to the private database of your iCloud account (CloudKit), which the developer cannot access. Turning it off in Settings stops syncing.
- Sign-in happens in your device's system browser; the app never receives your password. Access tokens are kept only in the device's secure storage (iOS Keychain, Android Keystore).
- When you disconnect an account in Settings, the app revokes the token and deletes it from the device. Backup files already uploaded remain in your cloud account, and you can delete them yourself.

FlexTrip's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google user data is used only to provide backup, restore, and export, and is never used for advertising or transferred to others.

## 5. AI agent connection (MCP)
**Settings › AI 에이전트 연결(MCP)** (AI agent connection) is an optional feature that lets an AI agent you choose (an MCP client such as Claude Code) read your trips and, if you allow it, change them. It is **off by default**, and when you turn it on it starts **read-only**.

- **When information leaves your device**: Only if you turn the feature on **and enter your own gateway address and app token**, and only while the app is on screen, does the app connect to that gateway. The connection closes when the app goes to the background or is closed. Release builds use only encrypted connections (`wss://`).
- **What is sent**: Only the results of the tools the agent calls. Depending on the request, they can include the information in section 2 — trips, places, schedules, transport, costs, discounts, checklists, visit notes (text, transcripts and voice files), photos and app settings — as well as export and backup files. If the agent uses a feature such as place search or "Back up now", information also goes to that feature's recipient as described in section 3 (for example Apple Maps or the cloud account you connected).
- **Recipients**: The **gateway** whose address you enter and the **AI agent** connected to it. The gateway is a relay server run by you (or someone you trust with it), and depending on its settings it may log request and response content (for example, the public mcp-gateway logs request and response bodies by default; body logging can be turned off per server, and the log retention period is set for the whole gateway). The AI agent and its AI model are third-party services you choose, and their own privacy policies and terms apply. The developer does not provide gateways to users and does not receive or store any information exchanged through this feature.
- **Files**: Files for import, backup restore or photo attachment, and export or backup files, are not put into the agent's conversation. The app and the agent upload and download them directly through **one-time addresses** created by your gateway, which expire after a short time. The app does not store these addresses and deletes uploaded files once it has processed them.
- **App token**: The app token you paste is stored only in the device's secure storage (iOS Keychain, Android Keystore), and only its prefix (mgw_app_) and last 4 characters are shown on screen; the rest is masked. It is sent only when connecting to that gateway and is never included in backups, sync, exports, error reports or the diagnostic log. The app never handles the agent's API key.
- **Recent request log**: For the last 50 requests, the app keeps only the tool name, time, success or error, and duration, **on your device**. It never records request or result content; the log is not backed up or synced and never leaves your device. You can clear it with **비우기** (Clear) on the same screen.
- **Permission to make changes**: If you turn off read-only (after a confirmation dialog), the agent can create, edit and delete trip data without asking each time. Every change is recorded in the app's undo history and can be undone.
- **Turning it off and deleting**: At any time you can turn the connection off on the same screen or delete the app token with **지우기** (Delete), which also turns the connection off, and you can revoke the token in your gateway's admin screen. If you delete and reinstall the app, any leftover token is deleted. Information already sent to a gateway or agent is deleted according to the policy of whoever runs it (you or that service).

## 6. Device permissions
- **Photo library and camera** (optional): requested only when you attach a photo to a place.
- **Location** (optional): asked ("While Using the App") only when you tap **Use location** on the "Now on your trip" card during a trip. It is used only to show the place you are visiting or the leg you are traveling on in the app, widgets, the Lock Screen (iOS Live Activity), the ongoing notification (Android), and Apple Watch. Your location never leaves your device. On iOS, the app reads location in the background only while the Lock Screen display is on, and stops when you turn it off. On Android, the app reads location only while you are using it. "Start from current location" in directions is handled by the directions app itself. "Add visit" on the CarPlay screen uses the same location only to pick your saved places nearby.
- **Microphone** (optional): requested only when you tap **음성 기록** (Voice note) on a visit. Recordings are stored on your device and leave it only through iCloud sync you turn on, sharing with the developer's travel apps (section 3), FlexTrip server storage if you choose it (section 12), and the AI agent connection if you turn it on (section 5).
- **Speech recognition** (optional): used only to transcribe voice notes. Transcription runs entirely on your device (languages without on-device recognition are not transcribed); recordings are never sent to Apple, Google, or the developer's servers for transcription.
- **Notifications** (optional): used only to show pass sale-start reminders and trip progress on your device. The app sends no advertising notifications.

## 7. Retention and deletion
- Data on your device stays until you delete it. Using **Settings › Storage › Reset data** or deleting the app removes it from your device.
- You can delete cloud backup files directly in your cloud account.
- Retention of data on the FlexTrip server and account deletion are described in section 12. Deleting the app does not delete your account or data on the server.
- You can delete the AI agent connection's app token and recent request log in **Settings › AI 에이전트 연결(MCP)** (section 5).

## 8. Sale and sharing with third parties
The developer does not sell your information or provide it to third parties. Error reports are only stored in the developer's GitHub repository and are not passed on to anyone else. Data in server storage is visible only to people you share it with and passes through the services needed to run the server (section 12). The transfers in sections 3 and 5 happen only when you choose and turn on a feature and decide the recipient yourself.

## 9. Children
The app is not directed at children, and the developer does not collect information from children.

## 10. Changes to this policy
If this policy changes, the updated version will be posted on this page with a new effective date.

## 11. This website (flex-trip.net)
This section covers the introduction, help and blog pages. For the web app you sign in to, see section 12. These pages include a script (Drive) from the travel affiliate platform **Travelpayouts** (Travelspark Limited). The script places affiliate links to travel products on pages and, to count clicks and bookings made through those links, may use cookies and pass browser information (such as IP address, browser type, and pages visited) to Travelpayouts and its partner brands. If you book through such a link, the developer may receive a commission; the price you pay does not change. Travelpayouts' [Privacy Policy](https://support.travelpayouts.com/hc/en-us/articles/360004121052) applies. Blocking cookies or scripts in your browser disables this feature without affecting the rest of the website. The app does not use this script (for affiliate links in the app, see "Affiliate links" in section 3).

## 12. FlexTrip account, server storage and web app
This section applies only if you **create a FlexTrip account** and sign in to the web app (flex-trip.net), or choose "FlexTrip 서버" (FlexTrip Server) in the app under **Settings › 클라우드 계정 (Cloud accounts) › 저장소 (Storage)**. If you keep storage on "This device only" or "iCloud", your trip and place data does not go to the developer's server.

### Information stored on the server

| Category | Items | Purpose |
| --- | --- | --- |
| Account | Email address, user ID, display name (optional), an irreversible hash of your password, sign-up time | Signing in, finding people to share with |
| Sign-ins and connections | Browser type, sign-in and last-used times, connected apps and device names, and for AI agents the tool name, time and success of each call | Keeping you signed in, showing and disconnecting devices |
| Trip data | The trips, places, transport, costs, checklists and notes in section 2, place photos, visit notes (text, transcripts and voice recordings), and change history | Syncing your devices and the web, restoring earlier states |
| Sharing | Trips shared, people shared with, expiry dates, members of shared spaces and who made each change | View-only sharing, planning together |
| Routes (if uploaded from TripRoute) | Coordinates and times along the route, distance, visited intervals, names, coordinates and times of unplanned stops, record title | Looking back on past trips on the web |
| Trip photos (if uploaded from TripPhoto) | Reduced photos with metadata removed (long edge up to 2048 pixels) and thumbnails (up to 512 pixels), time, time zone and location taken, caption, place name and linked planned visit, favorite and "leave out of slideshow" marks. The album name is used as the trip title when a new trip is created. Original photos and audio are not uploaded | Looking back on past trips on the web |
| Subscription | The store's transaction numbers, product, purchase and expiry times, status (auto-renewal, refund), whether it is a test or real purchase, and a random value linking the purchase to your account | Checking web access |
| Web error reports (if sent) | Error name and content, browser type | Fixing errors |

- **We do not receive payment details.** Subscriptions are paid through the Apple App Store or Google Play, and payment methods such as card numbers never reach the developer. The developer's server exchanges transaction numbers and similar data with the store's servers to check that a subscription is valid.
- This information is not used for advertising or tracking.
- The current location the FlexTrip app uses for "Now on your trip" is not sent to the server in this case either (section 6). Routes are stored only when you upload them from TripRoute.
- Connection information is kept in the device's secure storage (iOS Keychain) so that TripRoute and TripPhoto on the same iPhone can use your sign-in.

### What other people can see
- **View-only sharing**: The users you choose, or anyone who has a link you create, can view the trip until it expires. People with the link do not need to sign in, so send it only to people you trust. You can stop sharing at any time.
- **Shared spaces**: Members can view and edit the trips, places, photos and visit notes in the space, and can see each other's user ID, display name and what is being edited.

- **AI agents (web)**: An AI agent you allow to connect can read or change your trip data on the server within the scope you allow. You can disconnect it in the web app's settings, and that service's policy applies to information sent to it.

### Where data is processed and related services
The developer runs the server directly in the Republic of Korea. These services are also involved:
- **Cloudflare, Inc.** relays and protects traffic to the website and server. Your IP address and the traffic pass through Cloudflare.
- **Maps and place search (web)**: The web app uses Google Maps for maps and place search. The map area, search text and your IP address go from your browser to Google, whose [Privacy Policy](https://policies.google.com/privacy) applies. When the server itself looks up a place or an address, it sends only the search text or coordinates, without account information, to Photon (komoot) and Nominatim (OpenStreetMap).
- **Apple App Store and Google Play**: checking subscriptions.

The server keeps access logs (IP address, requested address, time) for troubleshooting and security.

### Cookies and browser storage
The web app uses the cookies needed to keep you signed in and stores a copy of your trip data in your browser. The affiliate script described in section 11 is not included in the web app's screens.

### Retention and deletion
- Trip data and uploaded routes and photos are kept until you delete them or delete your account. Data already stored is not deleted immediately when a subscription ends.
- Sync change history and AI agent activity records are deleted after 30 days. View-only links stop working when they expire.
- Processing records of subscription notices from the store (transaction number, notice type) are deleted after 180 days and remain until then even if you delete your account.
- **Deleting your account**: In the app under **Settings › 클라우드 계정 (Cloud accounts)** or the [web app under Settings › Account]({{ '/settings/account' | relative_url }}), choose **계정 삭제** (Delete account) and enter your password. Your account, trip data, uploaded routes and photos, shares and shared spaces you created, and subscription records are deleted from the server immediately. You do not need a subscription to do this.
- What you wrote in another person's shared space stays in that space; only your name as the author is removed.
- The server is backed up daily and backups are kept for 14 days. Deleted information can remain in backups for up to 14 days.
- If the developer has administered your account, for example by granting access, the record of that action (user ID, email address, action) can remain after the account is deleted. Contact us below if you want it removed.
- **Deleting your account does not cancel your subscription.** Cancel it separately in the App Store or Google Play subscription settings.
- **Getting a copy**: You can download your trip data as a backup file on the web, even after your subscription ends. If photos and audio total more than 150 MB, they are left out.

## 13. Contact
For privacy questions, email [flextrip-support@googlegroups.com](mailto:flextrip-support@googlegroups.com). For other questions, see the [Support page]({{ '/en/support/' | relative_url }}).
