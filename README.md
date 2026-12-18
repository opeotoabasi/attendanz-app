# Attendanz app downloads

**Attendanz** takes university lecture attendance with phones only: no card readers, no beacons, no paper. Each check-in proves the student's phone was in the lecture room (a code that changes every 15 seconds) and that the enrolled student was holding it (fingerprint or face unlock, signed by a key in the phone's hardware).

This repository holds only the Android app file, so the download link keeps working. The source code is in a separate private repository.

## Install

1. On an Android phone (Android 8 or newer), open **https://api.attendanz.com.ng/download** and tap **Download for Android**. Or download the file directly: [attendanz.apk](https://github.com/opeotoabasi/attendanz-app/releases/latest/download/attendanz.apk).
2. Open the downloaded file. If your phone asks, allow installing from this source. The app is not from the Play Store, so you may see a warning. That is expected for a pilot build.
3. Sign in with your school email (a one-time code is sent to it).

**No school email?** Tap **Try the demo class** for a private class with made-up classmates and a Student / Class rep switch. **See how it works** is a short tour that needs no account.

## What it does

- A class rep taps **Start attendance**. Students' phones find the class over Bluetooth (with sound and QR as fallbacks) and ask for a fingerprint. Names appear live on the rep's phone.
- Works offline: a check-in is saved and sent later.
- A rep can mark a student present by hand, with a reason.
- Registers export as CSV and printed PDF.
- Free for three months, then ₦300 for 6 months or ₦500 a year through Novac (currently in test mode). Class reps are free.

## Honest status

Android only. Payments run in Novac's test mode. The Bluetooth check-in has not yet been field-tested in a real lecture hall between two phones. The app is a pilot build.

Each release replaces the file named `attendanz.apk` on the [latest release](https://github.com/opeotoabasi/attendanz-app/releases/latest).
