# Book Buddy Privacy Policy

**Effective December 1, 2026**

Book Buddy ("the app") is made by Pomona App Studio LLC ("we", "us"). This policy explains what information the app uses, why, and who it is shared with. We don't sell your information, we don't show ads, and we don't track you across other companies' apps or websites.

## No sign-up required

Book Buddy doesn't ask for your name, email address or a password. When you first open the app it creates an anonymous account with Google Firebase, identified only by a random ID. That ID is what keeps your bookshelf yours.

## Information the app uses

**Your bookshelf.** The books you save (title, author, description, cover and store links), their reading status (Want to Read, Reading, Read), your ratings and when you saved or finished them. These are stored in Google Firebase (Cloud Firestore) under your anonymous ID so your shelf is there each time you open the app.

**Discover and AI recommendations.** When you ask Discover for recommendations, tap a "Surprise me" prompt, or open Today's find, the app sends your request to our server (Google Cloud Functions for Firebase), which asks OpenAI to suggest books.
- What you type, or the prompt you tap, is sent to OpenAI.
- **Your bookshelf is shared with OpenAI only if you allow it.** The first time you open Discover, the app asks whether it may use your shelf to personalize picks. If you choose "Use my shelf", the titles, authors, reading status and ratings of up to 15 of your most recently saved books are sent to OpenAI with your request. If you choose "Not now", your shelf is never sent: recommendations use only what you type, and Today's find is a general pick of the day. You can change this anytime with the "Personalize with my shelf" switch on Discover.
- Requests to OpenAI don't include your name or contact details. OpenAI processes them under its API data policies (https://openai.com/policies/api-data-usage-policies), which state that API data isn't used to train its models by default.
- To keep the service fast and affordable, our server stores recommendation results for up to 30 days, stores each day's Today's find under your anonymous ID, and counts how many requests each ID makes per day to prevent abuse.

**Barcode scanning.** The app uses your camera only while the scanner is open, to read a book's barcode on your device. No photos or video are saved or sent anywhere. The ISBN number from the barcode is sent to Open Library (https://openlibrary.org), a free book catalog run by the Internet Archive, to look up the book.

**Book covers and details.** Covers and book details come from Open Library and from the bestseller data we publish. When the app loads a cover or looks up a book, Open Library receives an ordinary web request (which includes your IP address), as with any website.

**Feedback you send.** If you use "Send feedback", we store your message with your anonymous ID, the app version, your device model and iOS version so we can follow up on problems.

**App usage and crash reports.** We use Google Firebase Analytics and Firebase Crashlytics, and may use Mixpanel, to understand how the app is used (for example, which screens are opened and which features are tapped) and to fix crashes. This includes your anonymous ID, device and app information, and crash logs. It isn't used for advertising.

**Device check.** To protect our server from abuse, the app uses Firebase App Check with Apple's DeviceCheck to confirm requests come from a genuine copy of the app. This doesn't identify you.

## Links to stores and libraries

Book pages link to Amazon, Bookshop.org and library search. Amazon links include our Amazon Associates tag, so we may earn a commission on qualifying purchases at no extra cost to you. Those sites have their own privacy policies.

## Who we share information with

Only the service providers above, to run the features you use:
- Google Firebase (Authentication, Cloud Firestore, Cloud Functions, Analytics, Crashlytics, App Check): https://firebase.google.com/support/privacy
- OpenAI (book recommendations): https://openai.com/policies/privacy-policy
- Open Library / Internet Archive (book lookups and covers): https://archive.org/about/terms.php
- Mixpanel (product analytics, if enabled): https://mixpanel.com/legal/privacy-policy

We may also disclose information if the law requires it.

## Keeping and deleting your information

Your bookshelf stays until you remove books from it in the app. To delete everything linked to your anonymous ID (your shelf, feedback, daily picks and request counts), email us at the address below and include the app version; we'll delete it within 30 days. Deleting the app removes the anonymous ID from your device, after which your old shelf can no longer be reached from the app.

## Children

Book Buddy isn't directed at children under 13, and we don't knowingly collect personal information from them. If you believe a child has sent us personal information, contact us and we'll delete it.

## Security

Information is sent over encrypted connections (HTTPS) and stored with Google Firebase. No system is perfectly secure, but we take reasonable steps to protect your information.

## Changes

If we change this policy we'll update this page and its effective date. Significant changes will also be noted in the app's release notes.

## Contact

Pomona App Studio LLC — doniberger@gmail.com
