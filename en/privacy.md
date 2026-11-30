---
lang: en
title: Privacy Policy
permalink: /en/privacy/
alt: /privacy/
description: What information the FlexTrip app stores, where it is stored, and who receives it.
---
# Privacy Policy

<!-- Draft: set the effective date (December XX, 2026) before submitting 1.2.0 for review. -->
<p class="meta">Effective date: December XX, 2026 (app 1.2.0) · Previous version: December 1, 2026</p>

Flex Trip Planner ("FlexTrip" or "the app"; Korean name 여행 계획 수립) stores your travel plans **on your device**. The developer does not offer accounts and does not run any server that receives or keeps your information. This policy explains what information the app handles and where it goes depending on the features you choose to use.

## 1. Information the developer collects
The developer does not collect your personal information. The app contains no analytics tools and no ads, and it does not track you. The only information the developer receives directly is the "Error reports" described below. Error reports are diagnostic information for fixing the app, designed not to contain anything that identifies you.

### Error reports
If the app hits an error or closes unexpectedly, it asks you "Send an error report?" and sends one only if you choose Send (the default setting is "Ask on error"). If you choose "Always send" in **Settings › Error reports**, reports are sent without asking. Before sending, "Show what will be sent" shows the exact report, and choosing "Don't send" deletes that report from your device. Error reports are not linked to any account or unique device identifier and are never used for advertising or tracking.

- **What is sent**: app version and build number, operating system and version, device type (for example iPhone, iPad, or an Android device's manufacturer and model), the error's name, message, and location (function names and line numbers in the app's code), the kind of screen where it happened (for example trip details), and when it happened.
- **What is never sent**: trip or place names, addresses, coordinates, notes, photos, search text, email addresses or phone numbers, device name, advertising identifiers, or cloud account information. Because error messages can contain such text, the app removes quoted text, links, email addresses, coordinate-like numbers, and long numbers before sending.
- **Recipient**: The report is stored as an issue in the developer's private GitHub repository (operated by GitHub, Inc.), visible only to the developer. GitHub's [Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) applies. As with any internet connection, GitHub's servers may receive your device's IP address, but the IP address is not part of the report and the developer never receives or sees it.
- **Purpose and retention**: Reports are used only to find and fix errors. Reports are deleted once the cause is fixed, and in any case within one year of receipt.

### Support development (tips)
Every feature of the app is free and there are no ads. In **Settings › Support Development** you can optionally leave a tip ($1, $2 or $5, a one-time in-app purchase each time) to support development. A tip unlocks nothing. Payment is handled by the Apple App Store or Google Play, the developer never receives your payment information, and the app keeps no record of your tips.

## 2. Information stored on your device
The following information you enter or choose is stored only in the app's storage on your device:

- Trips: title, dates, number of travelers, start and end places, daily plans and visit order, transport modes, costs and currencies, notes
- Places: name, coordinates, address, type, time zone, notes
- Photos you attach to places
- Visit notes: text notes you add to a visit, and voice recordings with their transcripts (recorded on iPhone or Apple Watch)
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
| Sharing trip plans with the developer's travel apps (iOS) | Trip name and dates; each visit's place name, address, coordinates, place type and planned times, and visit notes (text, transcripts and voice recording files) | A shared app-group folder on the same device and the private database of your iCloud account (Apple CloudKit). Only the developer's Trip Route (TripRoute) and Trip Photo (TripPhoto) apps read it; it is never sent to the developer's servers |
| External directions (including CarPlay) | Names and coordinates of the start and destination, transport mode | The map or navigation app you choose (Naver Map, KakaoMap, TMAP, Google Maps, Apple Maps) |
| Sharing files | The files you choose | The app you choose in the share sheet |
| Error reports (section 1) | The error report | The developer's private GitHub repository (GitHub, Inc.) |
| Travel product links (see "Affiliate links" below) | The search conditions in the link you tap (for example city and dates) | The affiliate platform Travelpayouts (Travelspark Limited) and the selling site |
| AI agent connection (MCP, if turned on; see section 5) | The information in section 2 that the AI agent you chose requests, such as trips, places, schedules, transport, costs and checklists, and export or backup files it requests | The gateway whose address you enter (operated by you) and the AI agent connected to it (a third-party service you choose). It is never sent to the developer's servers |
| Receiving a place shared from another map app | If the shared link is a short link (maps.app.goo.gl, naver.me, kko.to, and so on), the link address, to find the place's location | The link server of the map company that made the link (Google, NAVER, Kakao, Apple) |

When you receive a place shared from another map app, its name, address, and location are stored on your device only when you save it in the place form. The app sends only the link address to the short-link server and reads only the original map address that the server returns.

### Affiliate links
Some links to selling sites, such as in finding stays and flights, finding tickets and tours, and checklist suggestions, are affiliate links. When you tap one, your device's browser goes to the selling site through Travelpayouts, and if you book there, the selling site pays the developer a small commission (the price is the same). The link contains only fixed values for the developer's affiliate account and the link's location in the app (for example, finding stays) and the search conditions you are looking for (city, dates, and so on); it never contains values that identify you or your device. After you leave the app, the privacy policies of Travelpayouts and the selling site apply. Turning off **Settings › Show travel product suggestions** hides affiliate links.

This information is shared only when you use the feature, and the recipient's privacy policy applies. Apart from error reports, the developer does not receive or see this information.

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
- **Location** (iOS, optional): asked ("While Using the App") only when you tap **Use location** on the "Now on your trip" card during a trip. It is used only to show the place you are visiting or the leg you are traveling on in the app, widgets, the Lock Screen (Live Activity), and Apple Watch. Your location never leaves your device. The app reads location in the background only while the Lock Screen display is on, and stops when you turn it off. "Start from current location" in directions is handled by the directions app itself. "Add visit" on the CarPlay screen uses the same location only to pick your saved places nearby.
- **Microphone** (iOS and Apple Watch, optional): requested only when you tap **음성 기록** (Voice note) on a visit. Recordings are stored on your device and leave it only through iCloud sync you turn on and sharing with the developer's travel apps (section 3), i.e. to your own iCloud account and apps on the same device.
- **Speech recognition** (iOS, optional): used only to transcribe voice notes. Transcription runs entirely on your device (languages without on-device recognition are not transcribed); recordings are never sent to Apple's or the developer's servers.

## 7. Retention and deletion
- Data on your device stays until you delete it. Using **Settings › Storage › Reset data** or deleting the app removes it from your device.
- You can delete cloud backup files directly in your cloud account.
- You can delete the AI agent connection's app token and recent request log in **Settings › AI 에이전트 연결(MCP)** (section 5).

## 8. Sale and sharing with third parties
The developer does not sell your information or provide it to third parties. Error reports are only stored in the developer's GitHub repository and are not passed on to anyone else. The transfers in sections 3 and 5 happen only when you choose and turn on a feature and decide the recipient yourself; the developer does not receive or pass on that information.

## 9. Children
The app is not directed at children, and the developer does not collect information from children.

## 10. Changes to this policy
If this policy changes, the updated version will be posted on this page with a new effective date.

## 11. This website (flex-trip.net)
Sections 1–10 of this policy cover the app. This website includes a script (Drive) from the travel affiliate platform **Travelpayouts** (Travelspark Limited). The script places affiliate links to travel products on pages and, to count clicks and bookings made through those links, may use cookies and pass browser information (such as IP address, browser type, and pages visited) to Travelpayouts and its partner brands. If you book through such a link, the developer may receive a commission; the price you pay does not change. Travelpayouts' [Privacy Policy](https://support.travelpayouts.com/hc/en-us/articles/360004121052) applies. Blocking cookies or scripts in your browser disables this feature without affecting the rest of the website. The app does not use this script (for affiliate links in the app, see "Affiliate links" in section 3).

## 12. Contact
For privacy questions, email [flextrip-support@googlegroups.com](mailto:flextrip-support@googlegroups.com). For other questions, see the [Support page]({{ '/en/support/' | relative_url }}).
