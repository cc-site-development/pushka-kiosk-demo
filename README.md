# Pushka Demo (Android kiosk wrapper)

Created by **Menachem Spielman** for Colel Chabad.

A fullscreen, offline Android app that shows `app/src/main/assets/index.html`
(the interactive Pushka demo). It requests no permissions and makes no network calls.

This project has NOT been compiled or run on a device yet.

## Get the APK
Every push to `main` runs the "Build APK" GitHub Action. When it finishes, the APK is attached
to a new entry under Releases (`pushka-kiosk-demo.apk`) and to the workflow run's artifacts.
Copy it to the display and install it (allow "install unknown apps" for the file manager you use).

Each build is signed with that run's debug key, so to install a newer build over an older one,
uninstall the old one first.

To build locally instead: open the folder in Android Studio and choose Build > Build APK(s).

## Kiosk behaviour
- Portrait, fullscreen, system bars hidden, screen kept on, Back disabled.
- On the display, press Home once and choose "Pushka Demo" > "Always": the Home button then returns to the demo.
- On resume the app asks Android to pin the screen. Accept the prompt once.
  To leave: hold Back + Overview (or use the display's admin menu).

## Changing the demo
Settings are at the top of the script in `index.html`: goal amount, button amounts,
idle reset time (60 s), sound on/off, pop-up messages, and the Segulos & Prayers texts.
