---
layout: default
title: "Linden Wellness — Privacy Policy"
---

# Linden Wellness — Privacy Policy

*Last updated: May 14, 2026*

Linden Wellness ("Linden") is a wellness-awareness app that helps families stay connected with an elderly loved one through passive Wi-Fi sensing. This page describes what data Linden collects, how it's used, and how to contact us.

---

## TestFlight / beta builds (current)

The TestFlight build of Linden is a **demonstration**. It does not connect to any backend, does not collect personal information, and does not transmit any data off your device. All shown activity is generated locally with mock data.

The only authentication path in the demo, "Sign in with Apple," is short-circuited to a local-only demo identity. No Apple ID information is sent to us.

---

## Production app (future releases)

When the production version of Linden ships, it will collect the following:

- **Account identifier.** A pseudonymous user ID from Sign in with Apple. We never receive your real email unless you choose to share it.
- **Derived presence events** from your Linden sensor (e.g., "active," "quiet," timestamps). Raw Wi-Fi Channel State Information is processed *locally on the sensor* and is never transmitted off your home network.
- **Device health telemetry** (sensor uptime, last heartbeat) for the family to know the device is working.
- **Crash reports and basic interaction logs** to improve reliability.

We do **not** collect:

- Audio or video
- Camera or microphone data
- Location
- Contacts, photos, or files
- Raw Wi-Fi signal data

---

## How we use your data

- To show you the current status of your loved one's home in the Linden iOS app.
- To send alerts when activity patterns deviate from the learned baseline (e.g., extended idle period during waking hours).
- To improve the reliability and accuracy of the service.

We do not use your data for advertising. We do not sell your data. We do not share your data with insurers, healthcare providers, or any third party for their marketing purposes.

---

## Third-party services

The production app uses these processors strictly under our control and direction:

- **Apple — Sign in with Apple.** Authentication only.
- **Apple — Push Notification Service.** To deliver alerts to your phone.
- **Google Cloud (Firestore, Cloud Run, Pub/Sub).** Data storage and event processing.

We have no advertising partners.

---

## Data retention

- **Derived presence events:** retained for 90 days, then automatically deleted.
- **Baseline-learning summaries:** retained as long as your device is active so the app can detect routine deviations.
- **Account data:** retained as long as your account exists. Deleted within 30 days of account closure.

You may request deletion at any time by emailing the address below.

---

## Your rights

Wherever you live, you can:

- Request a copy of the data we hold about you.
- Ask us to correct or delete data.
- Withdraw consent and stop using the service at any time.

Residents of the EU/UK have rights under GDPR; California residents have rights under the CCPA. Email us to exercise any of these.

---

## Children

Linden is not directed at children under 13 and we do not knowingly collect data from anyone under that age.

---

## Not a medical device

Linden is a consumer wellness product. It is **not a medical device**, does not diagnose any condition, and is not a substitute for professional medical care or emergency services. **In an emergency, call 911 (US) or your local emergency number.**

---

## Changes to this policy

If we make material changes to this policy, we will update the "Last updated" date above and notify active users in the app before the changes take effect.

---

## Contact

Questions, requests, or concerns? Email **nmb@siquora.com**.
