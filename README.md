# Aurion ISP Android App (MVP source)

## Included
- Admin and Customer panels
- Demo customer list and package list
- Add customer (demo/local memory only)
- Mark bill as paid (demo/local memory only)
- Customer bill lookup
- Payment transaction ID submission (stored in local in-memory demo list)
- Complaint submission and admin review

## Build APK
1. Install Android Studio on a computer.
2. Open this folder as an existing Android Studio project.
3. Let Gradle sync. Internet is required to download Android Gradle Plugin.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the APK at app/build/outputs/apk/debug/app-debug.apk.

## Important limitations
This is a starter prototype, not a production ISP billing system. Data is currently held in app memory and resets when the app process restarts. There is no secure login, cloud database, real bKash verification, WhatsApp connection, billing-software API, or DN OLT integration yet. Do not use it to confirm real payments or store sensitive customer information. Never ask for a bKash PIN or OTP.
\n\nbKash Personal Number configured in demo app: 01982868187. Payment verification remains manual.\n
