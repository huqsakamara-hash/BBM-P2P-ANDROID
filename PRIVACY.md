# Privacy Policy — BBM

**App:** BBM (package `com.bbm.p2p`)
**Developer:** Taurind14
**Last updated:** 30 November 2026

BBM is a peer-to-peer messenger in the spirit of the classic BlackBerry Messenger. It was designed so that your conversations belong to you: there is no account to sign up for, no phone number or email address is required, and our server never stores the content of your messages.

## 1. Your identity

When you first open BBM, the app generates a random **PIN** on your device. That PIN is your only identity. Your account can be recovered with a **12-word recovery phrase** that is generated and stored only on your device — it is never sent to our server, and we cannot recover it for you if you lose it.

## 2. What the server stores

Our server is a registry and a meeting point, nothing more. It stores only the metadata needed to connect users:

- Your PIN, display name, and status message
- Your public encryption key (used for end-to-end encryption)
- Your app version
- Pending contact invitations addressed to your PIN
- Whether you are currently online (presence), only while you are connected

**The server does not store messages, photos, videos, files, voice notes, or call content — not temporarily, not permanently.** Chat content travels directly between devices and exists only on the devices of the people in the conversation.

## 3. Messages, files, and calls

- One-to-one messages and files are exchanged **peer-to-peer** between devices using WebRTC data channels, protected by **end-to-end encryption** (X25519 key exchange with AES-256-GCM). Where supported, the sender's identity is also sealed, so the server cannot tell who sent a message.
- If a direct connection between two devices is not possible, the *encrypted* traffic passes through a relay (TURN) server. The relay can forward the traffic but cannot read it.
- Group chats and voice channels are relayed live through the server between the members who are online at that moment. This traffic is **not recorded and not stored**; when the session ends, nothing remains on the server.

## 4. Data stored on your device

Your chats, contacts, received media, and settings are stored locally on your device. You may export an **encrypted backup** (protected by your recovery phrase and a security password you choose) to a location of your choice; we have no access to that file or its contents.

Uninstalling the app removes all of its local data from your device.

## 5. Permissions

BBM requests only the permissions its features need:

- **Camera** — to take photos, scan QR codes for adding contacts, and make video calls
- **Microphone** — for voice notes and voice/video calls
- **Photos, media, and storage** — to send files and to save received photos and files to your device when you choose to
- **Notifications** — to notify you of new messages and calls
- **Location** — only at the moment you choose to share your location in a chat; BBM never tracks your location in the background
- **Network access** — to connect to other users

BBM does not use Google Play Services and contains no advertising SDKs.

## 6. No tracking, no ads, no data sales

BBM contains **no analytics, no trackers, no advertisements**, and we never sell, rent, or share user data with third parties. There is no advertising profile and no behavioural tracking of any kind.

Like any internet service, our servers and relays necessarily see the IP address of connected devices in order to route connections. IP addresses are used only for operating the connection, never for profiling or tracking.

## 7. Deleting your registration

Because the server only holds your registration metadata (PIN, display name, status, and public key), you can ask us to delete it at any time via the contact below. Deleting your registration removes your PIN from the registry; messages already delivered to other people's devices remain on their devices, as they are outside our control — exactly like a letter once delivered.

## 8. Children

BBM is not directed at children under the age of 13, and we do not knowingly collect information from them.

## 9. Changes to this policy

If this policy changes, the updated version will be published at this same address with a new "Last updated" date. Changes that affect how message content is handled will be announced in the app before they take effect.

## 10. Contact

Questions about this policy or requests to delete a registration:

- GitHub: https://github.com/huqsakamara-hash/bbm-p2p (open an issue)

BBM is free and open-source software, released under the GNU Affero General Public License v3.0 (AGPL-3.0). You can read exactly what the app and server do in the source code in this repository.
