ZENITH ON ANDROID
Setup Guide

iOS does not allow third party browser extensions, so Android is the only mobile option. Zenith is loaded as an unpacked extension, which needs a Chromium based Android browser that allows that. Kiwi is the tested path. Quetta is supported on a best effort basis, see Part 2.

---------------------------------------------------------------------------
Part 1 - Kiwi Browser
---------------------------------------------------------------------------

Step 1: Install Kiwi Browser from the Google Play Store.

Step 2: Put the Zenith extension on your phone. Copy the unzipped folder into Downloads, or copy the .zip and extract it on the phone.

Step 3: Open Kiwi and go to chrome://extensions.

Step 4: Turn on "Developer mode". Tap "Load" or "Load unpacked" and choose the Zenith folder (or the .zip).

Step 5: Open chess.com or lichess.org, start a game and activate your key from the gear icon on the Zenith panel.

---------------------------------------------------------------------------
Part 2 - Quetta Browser
---------------------------------------------------------------------------

Quetta is a Chromium based Android browser with extension support. Its official pages only describe installing from the Chrome Web Store and Edge Add-ons, and they say desktop style extensions may not fully work on mobile. Zenith is installed from a file, so it only works in Quetta if your version of Quetta lets you load an extension from a folder or .zip.

Step 1: Install Quetta from the Google Play Store.

Step 2: Copy the Zenith folder or .zip to your phone, as in Part 1.

Step 3: Open the Quetta extensions page (menu, Extensions, or the address chrome://extensions).

Step 4: If you see "Developer mode", turn it on and use "Load unpacked" (or "Load from .zip") to select Zenith.

Step 5: Open chess.com or lichess.org, start a game and activate your key from the gear icon.

If Quetta has no Developer mode or no load option, use Kiwi (Part 1). Quetta updates often, so the menu names can differ.

---------------------------------------------------------------------------
Part 3 - Things to Keep in Mind
---------------------------------------------------------------------------

   - Allow the browser to read your storage when it asks, so it can load the folder.
   - Use the gear icon on the Zenith panel to open the settings. It works even when the toolbar popup does not open on mobile.
   - Keep the game tab open and in the foreground. Android may close background tabs, and then the arrows stop.
   - If the engine does not start in the background, Zenith falls back to a built in engine inside the page. This is slower and uses more battery.
   - Your side is detected automatically. You can force White or Black in the settings.
   - If the panel shows "Extension updated" or "Engine not responding", reload the game page.

---------------------------------------------------------------------------
Part 4 - Known Limits
---------------------------------------------------------------------------

   - Only the chess.com and lichess.org web versions are supported.
   - The iOS app and iOS Safari cannot run extensions. There is no workaround.
   - Mobile support depends on the browser. A browser update can change how extensions are loaded.
