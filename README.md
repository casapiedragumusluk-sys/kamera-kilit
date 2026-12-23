# Kamera Kilidi

[Türkçe](README.tr.md) · **English**

**Camera Lock for Windows.** While you are away from your computer, it keeps watch through the webcam. If someone else
tries to use your PC, it takes their photo and a 10-second video and covers the screen with a lock screen that opens
only with your own app password. It does not use the Windows lock (Win+L); the lock screen is the app itself.

> The app is available in English and Turkish. On first launch it follows the Windows display language; you can change
> it under **Settings → Dil / Language**.

**[⬇ Download the installer (Windows)](https://github.com/casapiedragumusluk-sys/kamera-kilit/releases/latest)**. No Python needed.

The free version protects your PC with photos and the lock screen. Video, Telegram alerts, the alarm, automatic and
high security protection and several users come with the **[full version](#full-version)**.

## Screenshots

![Lock screen: UNAUTHORIZED ACCESS](docs/en/kilit-ekrani.png)
*When someone tries to use the computer: live view, the recorded photo and a lock screen that opens only with the password.*

![Camera tab: what protection sees](docs/en/kamera.png)
*What protection sees while it is on. Red box: unauthorized, green box: authorized user.*

![Security events tab](docs/en/yakalananlar.png)
*Security events: photo, date, reason, number of wrong passwords and a 10-second video.*

![Registered faces tab](docs/en/kayitli-yuzler.png)
*Registered faces: the 32 photos used for recognition, blurred until the password is entered.*

![Settings tab](docs/en/ayarlar.png)
*Settings: language, camera permission, high security mode, alarm, automatic protection and Telegram alerts.*

The people in the images are drawings.

## Features

- **Face recognition:** OpenCV YuNet (face detection) and SFace (face recognition). A guided enrollment learns your face
  from 8 angles.
- **Two rules:**
  - If an unrecognized face appears in several frames in a row, it locks.
  - If the physical keyboard or mouse is used while you are not visible to the camera, it locks. This works even if the
    camera is covered or the room is dark.
  - **High security mode** (full version, optional, in Settings): asks for the password on every
    keyboard/mouse use even when the camera sees you; this defeats spoofing with a photo.
- **Event recording:** a photo, a 10-second video, with sound if you allow the microphone (full version), and the "UNAUTHORIZED ACCESS" lock screen,
  which shows the live camera view and the recorded photo.
- **Lock screen:** opens only with the app password. Entering the password also turns protection off.
- **Task Manager:** disabled while protection is on (set up once with administrator permission, see below).
- **Notification area icon:**
  - Shows the protection status by color.
  - **Ctrl+Alt+K** turns protection on.
  - Turns protection on automatically when the computer is idle and you are not visible (full version).
  - Shows a protection summary when protection is turned off.
- **Alerts (full version):** optional alarm sound and Telegram notification (the photo and video are sent to your phone).
- **Tamper resistance:** The installer cannot be run over an installed copy. Uninstalling, adding faces or users,
  deleting registered face photos or security events, and changing the camera permission all require the app password.
  If the password file is deleted, only an authorized user recognized by the camera can set a new password. The face
  photo folder is locked (photos cannot be added or deleted from File Explorer), and the list of photos is kept in an
  integrity record protected by Windows' per-user encryption: a photo added or changed outside the app is not used for
  recognition. Security event records can be deleted only inside the app (with the password); protection can still add
  new records.
- **Multiple users (full version):** Someone else who may use the computer is added with **Registered faces → Add user**, with a name and their own 32 photos; protection treats them as authorized and does not
  lock. A registered face cannot be added twice (the new face is compared with the registered ones at the start, and
  enrollment stops if it matches). An added user is removed with **Delete user**, with the password.
- **Interface:** English or Turkish, dark theme. Tabs: **Camera** (live preview), **Registered faces**, **Security
  events**, **Settings**. An info card greets you on first launch (close it with ✕, reopen it with **ⓘ Info** at the
  top).
- **Automation:** keyboard/mouse input sent by programs (injected input) is not counted and also passes through the lock
  screen, so automation tools running on the computer keep working while it is locked.

## Installation

Requirements: Windows 10 / 11 (64-bit) and a webcam.

### Easy install (recommended)

1. Download `KameraKilidi_Kurulum_<version>.exe` from the
   [Releases](https://github.com/casapiedragumusluk-sys/kamera-kilit/releases/latest) page and run it.
   - If Edge says the file "isn't commonly downloaded", choose to keep it from the **⋯** menu next to the file.
   - If Windows says "Windows protected your PC", click **More info → Run anyway**.
   - Both warnings appear because the file is not digitally signed yet and has few downloads. The file's SHA-256
     checksum is shown on the release page on GitHub.
2. In the setup wizard (in English or Turkish, following the Windows language):
   - Accept the license.
   - Choose the install folder. The default is inside your own user folder; no administrator permission is needed.
   - Tick the options you want:
     - Create a desktop shortcut.
     - Start the notification area icon when the computer starts.
     - Disable Task Manager while protection is on (asks for administrator permission once).
3. When setup finishes, Kamera Kilidi opens:
   - Set your own **app password** (at least 6 characters). This password opens the lock screen and turns protection
     off; don't forget it.
   - Answer **Yes** to the camera permission question. The live view opens automatically on the Camera tab.
   - Register your face with **Registered faces → Renew face enrollment** and turn your head as the on-screen instructions say.

## Usage

1. When you leave, press **Turn on protection** or **Ctrl+Alt+K**. It counts down from 3; walk away
   within 10 seconds after it turns on.
2. If someone tries to use the computer while you are away, the event is recorded.
   - Records appear on the **Security events** tab.
   - If Telegram is connected, the photo and video also go to your phone.
3. When you come back, type your password on the lock screen or after pressing **Turn off protection**. A summary of what happened during protection appears.

Important notes:

- **Restart:** If the computer restarts or you sign out, protection starts off. In that case your Windows password
  protects you.
- **Darkness:** The camera cannot see faces in the dark; the keyboard/mouse rule still works.
- **Deleting face photos:** Each angle (straight, left, right, up, down, far, near, natural) needs at least 4 photos,
  32 in total. A deleted photo is immediately replaced by a new one from the same angle; the screen tells you which photo
  was deleted and how to look. If a photo is deleted from the folder by hand, **Complete missing angles** appears on the Registered faces tab, and until the missing photos are taken neither **Turn on protection** nor
  Ctrl+Alt+K turns protection on. Automatic protection still works (so you are never left unprotected while away).
- **Viewing photos:** Photos on the Registered faces tab are blurred. Press **Show photos** or
  click a photo and enter the password once to reveal all of them. They blur again when you leave the tab, minimize the
  window, turn protection on or leave the computer idle for 1 minute (**Hide photos** does it right
  away).
- **Manually added photo:** If the folder lock is somehow bypassed and a photo is added or changed, it appears on the
  tab as a red card marked **added manually, not used**; remove it with **Delete** (with the
  password). If the integrity record is damaged, no photo is used and **Renew face enrollment** is required.
  Limit: while your Windows session is open and protection is off, someone with computer skills can still tamper; your
  Windows password is the real lock.
- **Live preview:** opens automatically, without a password, while the Camera tab is open. The camera is released when
  you switch tabs, minimize the window or leave the computer idle for 1 minute. The permission is turned on and off on
  the Settings tab.
- **The camera is not shared:** While protection is on, the camera belongs to it. The preview in the interface shows the
  frames protection sees. To use the camera in another program, turn protection off.
- **Exit:** closes the app, the notification area icon and protection together; asks for the password if
  protection is on. While protection is off it is also in the right-click menu of the notification area icon.

## Updating

The app's top bar shows the version and whether it is up to date (e.g. **✓ Version 2.1.0 · up to date**). The
notification area icon also checks once a day and shows a Windows notification once when a new version is out.

When a new version is available, the button becomes **⬆ Update**:

1. Turn protection off, press **Update** and confirm.
2. The app downloads a small patch containing only the changed files from GitHub and checks it against the SHA-256
   checksum published by GitHub. If it does not match, nothing is installed.
3. The app closes, the changed files are replaced, and the app and the notification area icon reopen automatically. Your
   password, face photos, records and settings are kept.

If the installed files differ from what the patch expects (a very old version, a major library change or an "all users"
install), the full installer is downloaded and installed silently instead. Patches are used for updates after 1.2.3;
1.2.2 and earlier move to 1.2.3 with the full installer.

If you try to open the app while an update is being installed, it says that it is updating and does not open; it
opens by itself when the installation finishes. Version **1.0.0** does not have this feature: update once by hand from
there (download and run the new installer).

Since 1.2.0 the installer cannot be run by hand while the app is installed: it says "already installed"
and exits. Updates happen only through the app's **Update** button, which gives the installer a one-time permission.

## Settings

On the **Settings** tab:

- Language: **Türkçe** or **English** (top right). The app reopens in the new language; turn protection off
  first.
- Camera permission (for live preview, face recognition and protection). Changing it after the first launch requires
  the app password.
- High security mode (full version): while protection is on, the lock screen asks for the password on every keyboard/mouse use, even if
  the camera sees you. While your face is on camera no alarm sounds and no photo is taken ("PROTECTION ON" is
  shown); if a wrong password is entered, the event is recorded (photo, video, alarm, notification). Changing it
  requires the password; if protection is on, it takes effect the next time protection is turned on.
- Alarm sound (on/off, test; full version).
- After how many idle minutes protection turns on automatically (full version).
- Telegram notifications (full version). In Telegram, create a bot with @BotFather and paste its token. Send `/start` to the bot and
  press **Connect**.

## Files and privacy

Photos, records and settings never leave the computer. The app goes online for only two things: it checks GitHub for a
new version (no personal information is sent), and if you connect Telegram, security alerts go to your bot. Full privacy
policy: [PRIVACY.md](PRIVACY.md).

Personal data is kept in `%LOCALAPPDATA%\KameraKilidi`.

| File / folder | Contents |
|---|---|
| `sahip\` | Face photos of authorized users (recognition uses these). Encrypted with Windows' per-user encryption (DPAPI): opening the folder shows no image, and another Windows account or someone reading the removed disk cannot open them |
| `yabancilar\` | Photos and videos of security events |
| `sifre.json` | Only the PBKDF2 hash of the app password (the password itself is not stored) |
| `ayarlar.json` | Settings (including the language), the license code and the Telegram bot token |
| `kilit.log`, `olaylar.jsonl` | Protection logs |

### If you forget your password

Open the app, press **I forgot my password** on the password screen and look at the camera. A face
alone is not enough (it could be spoofed with a photo): if Telegram is connected, you type the 6-digit code sent to your
phone (valid for 10 minutes, 3 attempts); otherwise it asks for a liveness test in random order ("look up, look down,
turn to one side / the other side"). A flat photo cannot make these moves even when tilted, and at every step the face
must still be yours. Then you set a new password. The password file (`sifre.json`) is locked: it cannot be deleted or
changed from File Explorer. If it is somehow deleted, uninstalling also requires face verification.

## Limitations

- **Photo spoofing:** Face recognition is two-dimensional; while protection is on, a photo of you held up to the camera
  may be taken for an authorized user. **High security mode** closes this gap (password on every input). For the same
  reason, password reset and uninstalling without the password file ask for a Telegram code or a liveness test in
  addition to the face.
- **Ctrl+Alt+Del menu:** While the lock screen is open, "Sign out" and "Restart" are still available. The computer
  cannot be used, but unsaved work may be lost.
- **Not a replacement for the Windows password:** This is an extra layer. Your Windows account should have a password.
  While your Windows session is open and protection is off, someone could delete the program or data folders by hand;
  only the Windows password prevents that.

## Uninstalling

Windows **Settings → Apps → Kamera Kilidi → Uninstall**. The uninstaller first asks for the app
password (it cancels after 3 wrong attempts). It then closes the program, removes the Task Manager tasks if you
installed them, and asks whether your personal data should be deleted too.

## Full version

| | Free | Full version |
|---|:-:|:-:|
| Face recognition, keyboard/mouse rule, lock screen | ✓ | ✓ |
| Photo of the person and security events | ✓ | ✓ |
| 10-second video with sound | | ✓ |
| Telegram alerts (photo and video to your phone) | | ✓ |
| Alarm sound | | ✓ |
| Automatic protection when the computer is idle | | ✓ |
| High security mode | | ✓ |
| Several authorized users | | ✓ |

**Buy:** the purchase link will be published here soon.

After payment, your license code is e-mailed to you automatically. In the app, press **★ Get full version** at the top
right, paste the code and press **Activate**. The license is issued in your name and shown in the app as "Licensed to";
it is checked offline and works on your own computers. Do not share it.

## Contact and thanks

For questions, suggestions or bug reports, open a new issue under [Issues](https://github.com/casapiedragumusluk-sys/kamera-kilit/issues) (in English
or Turkish); the developer is notified.

## License

Kamera Kilidi is proprietary software: © 2026 casapiedragumusluk-sys, all rights reserved. Its use is governed by the
[license agreement](LICENSE); copying, modifying and redistributing it are not allowed. Versions up to and including
1.4.0 were published under the MIT License. Open source components and models it includes, with their licenses:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
