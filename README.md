# computer-management-updates
Update files for Computer Management (PC installer, update patch, phone APK). No source code here.

## PC 2.6.2
`pc/Computer-Management-Setup-2.6.2.exe` (SHA-256 `5a32b08632d1e7ef3df5c5ff83b914084f174935c3fc22f4e33293b2a309ecb9`), built on 2.6.1:
- Sign-in screen: only letters, numbers, Enter, Backspace and Num Lock work, plus Windows+L and the hidden Alt+A.
  Windows key, Ctrl, Shift, Esc, Tab, F-keys, volume/media keys and the like are blocked. Task Manager is off while it shows.
- Watchdog: reopens the app within seconds if it is closed; Windows restarts the watchdog every minute.
  Only for the Windows account it was installed for. When another Windows account is in use, the app is closed in
  the background and reopens when the account is back in use. An administrator's Exit pauses it until the app is opened again.
