# Privacy Policy

**Effective date:** December 24, 2026

**App:** dump (iPhone)

---

## Summary

dump turns what you say or type into sorted tasks. To do that, and to keep your tasks backed up and in sync across your devices, dump stores your tasks and lists on its own servers, and sends what you capture to an AI model to sort it.

- We don't sell your data, show ads, or track you across other apps and websites.
- AI providers only receive what's needed to sort a capture, and the models don't train on it.
- You can delete your account and everything stored with it from inside the app, at any time.

---

## What dump collects, and why

### 1. Your account

When you first open dump, it creates an account with no name or email, so your tasks can be backed up from the start.

If you choose to sign in with **Apple**, **Google** or **email**, we also store:
- the email address that sign-in gives us (with Sign in with Apple this may be a private relay address), and
- an ID from Apple or Google that links the sign-in to your account.

We use these only to sign you in and to send sign-in emails and codes. We don't send marketing email.

### 2. Tasks and lists

**What:** the tasks you capture and edit (titles, notes, due dates, reminders, subtasks, whether they're done), your lists (name, emoji, due date, status), and repeating-task rules.

**Why:** to show them on your device, back them up, and keep them in sync on every device signed in to your account.

**Where:** on your device, and on our servers (Supabase, see "Service providers").

### 3. Voice

**What:** audio from the microphone, only while you're capturing by voice.

**Why:** to turn speech into text. Audio is streamed to ElevenLabs for transcription. If that isn't available, your iPhone transcribes it on the device with Apple's speech recognition.

dump doesn't keep the audio. Only the resulting text is saved, as a task.

### 4. AI sorting

**What:** the text of each capture, the current date and time, and the names of your lists, so the model can file tasks into them.

**Why:** to turn a capture into tasks, with a title, a list, a date and other details.

**How:** the text goes to our server, which sends it to an AI model through OpenRouter. The model currently used is Meta's Muse Ember. Our server decides the model, and may change it as better ones become available. When your phone is offline, dump can sort on the device with Apple's built-in model instead, and nothing leaves the phone.

Without a trial or subscription, captures aren't sorted at all, and nothing is sent to an AI model.

The models don't use your captures to train. OpenRouter and the model provider handle requests under their own privacy policies.

### 5. Subscriptions

**What:** whether you have a trial or subscription, which plan, and when it renews or ends.

**Why:** to unlock sorting for subscribers.

**How:** Apple processes all payments. We never see your payment details. RevenueCat, our subscription service, receives the purchase records from Apple, linked to your dump account ID, and tells our server your plan status.

### 6. Keeping the service safe

- **App Attest:** Apple's App Attest lets our server check that requests come from the real dump app. This involves a device key, not personal information.
- **Usage counts:** for each day, we count how many sorting and transcription requests your account made, and the AI model's token use and cost. These counts don't contain what you said. We use them to prevent abuse and to see what the service costs.
- **Error logs:** our servers keep short technical error logs to fix problems.

### 7. Crash reports

If you've allowed it in your iPhone settings, Apple shares crash reports with us. They contain technical information, not your tasks.

---

## Service providers

| Provider | What it does for dump | What it receives | Privacy policy |
| --- | --- | --- | --- |
| Supabase | Our servers and database: accounts, tasks, lists, sign-in emails | Account details, tasks, lists, plan status | [supabase.com/privacy](https://supabase.com/privacy) |
| OpenRouter, and the provider of the model it routes to | Sorts captures with the AI model | Capture text, date and time, list names | [openrouter.ai/privacy](https://openrouter.ai/privacy) |
| ElevenLabs | Speech-to-text | Voice audio while capturing | [elevenlabs.io/privacy](https://elevenlabs.io/privacy) |
| RevenueCat | Subscriptions | Purchase records, your dump account ID | [revenuecat.com/privacy](https://www.revenuecat.com/privacy) |
| Resend | Sends sign-in emails | Your email address, the sign-in code or link | [resend.com/legal/privacy-policy](https://resend.com/legal/privacy-policy) |
| Apple | Sign in with Apple, payments, App Attest, on-device speech and models, crash reports | As described above | [apple.com/privacy](https://www.apple.com/privacy/) |
| Google | Sign in with Google, if you choose it | The sign-in request | [policies.google.com/privacy](https://policies.google.com/privacy) |

---

## How long we keep data

- **Tasks and lists** are kept until you delete them, or delete your account. A deleted task is marked deleted, so the deletion reaches your other devices.
- **Your account** is kept until you delete it.
- **Usage counts** are kept for up to 12 months, and **error logs** for up to 30 days.

---

## Your choices and rights

- **See and edit:** everything dump stores about your tasks is visible and editable in the app.
- **Sign out:** Settings → Account → Sign out. You choose whether to keep this iPhone's tasks or remove them.
- **Delete your account:** Settings → Account → Delete account. This permanently deletes your account and every task and list stored with it on our servers. If you have a subscription, cancel it in your Apple Account settings, since Apple handles billing.
- **Microphone:** you can turn it off in iPhone Settings; typing still works.
- **Questions or requests:** contact us (below) to ask for a copy of your data, or for anything else about your privacy.

---

## Security

Data is encrypted in transit (HTTPS) and at rest on our servers. Each account can only read and change its own data. On your iPhone, your sign-in is kept in the Keychain.

---

## Children

dump isn't directed to children under 13, and we don't knowingly collect their data.

---

## Changes to this policy

When this policy changes, we'll post the new version here with a new effective date. If a change is significant, we'll also tell you in the app.

---

## Contact

- **Email:** anujnijhawan@gmail.com
- **GitHub issues:** [github.com/oyeanuj/dump-public/issues](https://github.com/oyeanuj/dump-public/issues)
