# computer-management-updates
Update files for Computer Management (PC installer, update patch, phone APK). No source code here.

## PC 2.6.2
`pc/Computer-Management-Setup-2.6.2.exe` (SHA-256 `f8168a175507088799c1006e744706a1c6f8448fcc0527e9aa0610e38a381e45`), built on 2.6.1:
- Sign-in screen: only letters, numbers, Enter, Backspace and Num Lock work, plus Windows+L and the hidden Alt+A.
  Windows key, Ctrl, Shift, Esc, Tab, F-keys, volume/media keys and the like are blocked. Task Manager is off while it shows.
- Watchdog: reopens the app within seconds if it is closed; Windows restarts the watchdog every minute.
  Only for the Windows account it was installed for. When another Windows account is in use, the app is closed in
  the background and reopens when the account is back in use. An administrator's Exit pauses it until the app is opened again.
- Update signing: trusts the original update key and a new one (public key `buR3e1y8Bktwl4IMwCOT/pHD13Zxk9/fRhM6BvAPPh8=`).
