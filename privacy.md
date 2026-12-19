---
title: Privacy Policy
---

[← Hermes PA](./)

# Privacy Policy

*Effective 19 December 2026*

Hermes PA ("the app") is a self-hosted personal assistant used solely by its owner. This policy explains how the app handles Google user data.

## 1. Data the app accesses

With the owner's explicit consent through Google's sign-in screen, the app requests:

- **Gmail, read-only** (`gmail.readonly`): message headers, snippets and bodies, used to summarise unread mail and identify messages needing a reply. The app cannot send, delete or modify email.
- **Google Calendar** (`calendar`): events, used to show the owner's schedule in daily and weekly summaries, and to create an event only when the owner explicitly requests it.

## 2. How the data is used

Google user data is used only to provide the features above to the owner. It is not used for advertising, is not sold, and is not used to build profiles of anyone.

## 3. Where the data is stored

The app runs on the owner's own computer. OAuth tokens and any summaries the app writes are stored locally on that computer, in the owner's private notes. There is no app server or database operated by anyone else.

## 4. Sharing

Google user data is not shared with or transferred to third parties, with one exception required for the app to function: to produce a summary, relevant excerpts may be sent to the large-language-model provider the owner has configured, under that provider's API terms. Excerpts are sent only to generate a response for the owner and are not used by the app for any other purpose. Summaries are delivered only to the owner's own private messaging chat.

## 5. Limited Use

Hermes PA's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. The app does not use Google user data to develop, improve or train generalised AI or machine-learning models.

## 6. Retention and deletion

Mail content is read on demand and not kept, except for short summaries the owner chooses to keep in their own notes. The owner can revoke the app's access at any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions), after which the app can no longer access Google data, and can delete the locally stored token and notes.

## 7. Children

The app is not directed to children and is used only by its adult owner.

## 8. Changes

Changes to this policy will be published on this page with a new effective date.

## 9. Contact

[Open an issue on GitHub](https://github.com/alexgkt/hermes-pa/issues).
