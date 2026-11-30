---
lang: en
title: Support
permalink: /en/support/
alt: /support/
description: Help for FlexTrip and how to report issues.
---
# Support

## Guides
- [Connect an AI agent (MCP)]({{ '/en/ai-agent/' | relative_url }}): connect an AI agent such as Claude Code through your own gateway, install the gateway, troubleshoot
- [Blog]({{ '/en/blog/' | relative_url }}): examples of planning different kinds of trips

## Contact
Email: [flextrip-support@googlegroups.com](mailto:flextrip-support@googlegroups.com)

For anything you'd rather not post publicly, such as privacy or account questions, please email us. Emails are not made public.

## Report a problem or suggest a feature
Choose a form on [GitHub Issues](https://github.com/{{ site.repository }}/issues/new/choose).

- **Bug report**: Tell us what you did, what you expected, and what actually happened. Including the app version, device model, and OS version helps us find the cause.
- **Feature request**: Describe the situation and what you needed.

Issues are public. Please do not include personal information such as trip details, addresses, email addresses, or photos.

## Frequently asked questions

### Is it really free? Are there ads or paid features?
Every feature is free and there are no ads. In **Settings › Support Development** you can optionally leave a tip ($1, $2 or $5), but a tip unlocks nothing and is not a subscription. Tips are processed by the App Store, and refunds follow Apple's refund process.

### Can I use it with Trip Route and Trip Photo?
The developer's Trip Route (TripRoute) and Trip Photo (TripPhoto) iPhone apps read the trip plans you make here and use the planned places when recording a route or grouping photos. Plans are shared directly on the same device and through iCloud (same Apple ID) on other devices. There is nothing to set up in this app.

### Where is my data stored?
Only on your device. There is no sign-up and no developer server. See the [Privacy Policy]({{ '/en/privacy/' | relative_url }}) for details.

### Can I move my trips to a new device?
Back up to Google Drive, Dropbox, or iCloud in **Settings › Backup**, then connect the same account on your new device and restore. You can also save a backup file yourself and import it later.

### Google shows an "unverified app" warning when connecting.
This notice can appear until Google's app verification is complete. The app requests only the `drive.file` scope, which allows access only to files the app created.

### My map app doesn't appear in the directions list.
Only installed apps are shown. Naver Map, KakaoMap, and TMAP are available only for routes within Korea. If no map app is installed, directions open in Google Maps in your browser.

### Can I use it with an AI agent such as Claude Code?
Yes, from version 1.2.0, in **Settings › AI agent connection (MCP)**. It goes through a gateway (mcp-gateway) that you run yourself. The connection is off by default, read-only by default when turned on, and active only while the app is on screen. See [Connect an AI agent]({{ '/en/ai-agent/' | relative_url }}) for setup.

### Does disconnecting a cloud account delete my backups?
No. Disconnecting removes only the sign-in information on your device. Backup files in your cloud account remain, and you can delete them yourself.
