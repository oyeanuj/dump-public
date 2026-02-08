# Privacy Policy

**Effective Date:** February 8, 2026

**App Name:** Dump

---

## Overview

Dump ("the App") is a voice-first task management application. Your privacy is important to us. This policy explains what data the App collects, how it's used, and your rights.

**Summary:** Dump stores your tasks locally on your device and syncs them via your personal iCloud account. We do not collect, store, or sell your personal data on our servers.

---

## Information We Collect

### 1. Task Content

**What:** The text of tasks you create (via voice or keyboard), including titles, notes, due dates, and any subtasks.

**How it's used:**
- Stored locally on your device
- Synced to your personal iCloud account (if signed in)
- Sent to AI services for classification (see "Third-Party Services" below)

**Retention:** Task data remains on your device and iCloud until you delete it.

### 2. Voice Input

**What:** Audio from your microphone when you use voice input.

**How it's used:**
- Processed using ElevenLabs speech transcription services
- Converted to text immediately
- Audio is not stored by the App; only the resulting text is saved

### 3. Contact Suggestions (Optional)

**What:** Names, emails, and phone numbers from your Contacts when you enable suggestions for sharing.

**How it's used:**
- Used locally to suggest people to share lists with
- Not stored on our servers
- Access is optional and can be denied or revoked in Settings

### 4. Sharing Invitations

**What:** Email addresses or phone numbers you enter to invite collaborators.

**How it's used:**
- Sent to Apple/CloudKit to look up the recipient's iCloud account
- Used only to deliver the share invitation
- Not stored on our servers

### 5. Crash Reports

**What:** Technical information about app crashes

**How it's used:**
- Helps us identify and fix bugs
- Contains no task content or personal data
- Collected via Apple's standard crash reporting

---

## Third-Party Services

### Apple iCloud (CloudKit)

- **Purpose:** Sync tasks across your devices and enable list sharing
- **Data shared:** Task content, list names, sharing metadata
- **Storage:** Your personal iCloud account (private database)
- **Privacy:** Governed by [Apple's Privacy Policy](https://www.apple.com/privacy/)

### Third-Party AI Providers (AI Classification)

- **Purpose:** Intelligent task classification and organization
- **Data shared:** Task text (sent for processing)
- **Providers:** We may use third-party LLM providers (e.g., OpenRouter, Google Gemini)
- **Storage:** Providers may retain data according to their policies; we configure requests to minimize retention where possible
- **Privacy:** Governed by each provider's privacy policy (e.g., [OpenRouter's Privacy Policy](https://openrouter.ai/privacy), [Google's Privacy Policy](https://policies.google.com/privacy))
- **Fallback:** When offline, classification uses on-device heuristics (no data transmitted)

### ElevenLabs (Speech Transcription)

- **Purpose:** Convert voice input to text
- **Data shared:** Audio from your microphone when you use voice input
- **Storage:** Audio is not stored by the App; ElevenLabs may process and retain data according to its policies and your configured settings
- **Privacy:** Governed by [ElevenLabs' Privacy Policy](https://elevenlabs.io/privacy)

---

## Data Storage & Security

### Local Storage
- Tasks are stored in a local database on your device
- Protected by your device's security (passcode, Face ID, etc.)

### iCloud Sync
- Data syncs via Apple's CloudKit to your personal iCloud account
- Encrypted in transit and at rest by Apple
- Only accessible to you and people you explicitly share lists with

### We Do Not
- Store your data on our own servers
- Sell or share your data with advertisers
- Use your data for purposes other than app functionality
- Track you across apps or websites

---

## List Sharing

When you share a list with others:
- Shared users can see tasks in that list
- Sharing uses Apple's CloudKit sharing infrastructure
- You control who has access and can revoke access at any time
- Collaborators are identified by their iCloud account

---

## Your Rights

### Access & Export
- All your data is visible within the app
- You can view, edit, or delete any task at any time

### Deletion
- Delete individual tasks by swiping or using the delete action
- Delete all data by removing the app from your device
- iCloud data can be managed in Settings > [Your Name] > iCloud > Manage Storage

### Data Portability
- Your data is stored in your personal iCloud account
- You maintain ownership and control

---

## Children's Privacy

Dump does not knowingly collect data from children under 13. The App is rated 4+ and contains no age-restricted content.

---

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted here with an updated effective date. Continued use of the App after changes constitutes acceptance of the updated policy.

---

## Contact Us

If you have questions about this Privacy Policy or your data:

- **Email:** anujnijhawan@gmail.com
- **GitHub Issues:** [https://github.com/oyeanuj/dump-public/issues](https://github.com/oyeanuj/dump-public/issues)

---

## Summary Table

| Data Type | Collected | Stored Locally | Synced to iCloud | Sent to Third Parties |
|-----------|-----------|----------------|------------------|----------------------|
| Task text | Yes | Yes | Yes (if signed in) | Yes (AI classification) |
| Voice audio | Temporarily | No | No | Yes (ElevenLabs speech transcription) |
| Contacts (suggestions) | Optional | No | No | No |
| Share invites (email/phone) | Yes (if you invite) | No | No | Yes (Apple/CloudKit) |
| Crash reports | Yes | No | No | Yes (Apple) |
| Personal identifiers | Only if you enable contacts or invite | No | No | Yes (Apple/CloudKit) |

---

*Last updated: February 8, 2026*
