ZENITH
Guide and Installation

Zenith is a browser extension that gives you live coaching while you play on chess.com or lichess.org. The chess engine runs on your own device, so your games are never uploaded. A short license check with the Zenith server is the only network traffic. When it is your turn, Zenith shows the best move, strong alternatives and a live evaluation.

This guide covers desktop installation, activating a key and the settings. Android has its own guide in ANDROID.md.

---------------------------------------------------------------------------
Part 1 - Installing on Desktop (Chrome or Edge)
---------------------------------------------------------------------------

Step 1: Unzip the extension folder. If you only have the .zip file, right click it and choose Extract All.

Step 2: Open your browser and go to chrome://extensions (edge://extensions in Edge).

Step 3: Turn on "Developer mode" (top right corner of that page).

Step 4: Click "Load unpacked" and select the folder you unzipped in Step 1.

Step 5: Make sure Zenith is switched on.

---------------------------------------------------------------------------
Part 2 - Activating a Key
---------------------------------------------------------------------------

Zenith needs an active key to analyze. Open the settings (gear icon on the Zenith panel, or the toolbar icon) and look at the License box.

   Free key
   Tap "Get a free 24-hour key", finish the short task, copy the key from the last page and paste it into the License box. The 24 hours start when you activate it.

   Premium key
   Paste your key and tap Activate. You can add a password so you can move the key to a new browser yourself later. Without a password the key stays locked to the browser it was activated in.

   After a reinstall
   Use "Restore premium after a reinstall" and enter your key and password.

As soon as the key is accepted, Zenith starts analyzing by itself. You do not need to reload the page.

---------------------------------------------------------------------------
Part 3 - How to Use It
---------------------------------------------------------------------------

Step 1: Start a game on chess.com or lichess.org. Live games and the analysis board both work.

Step 2: Wait for your turn. Zenith then shows:
   - a green arrow for the best move,
   - red arrows for alternatives,
   - the evaluation in the small panel (a score or "mate in X"),
   - the best move in text.

Step 3: Your side is detected automatically from the board. You can force White or Black in the settings.

The panel has a coloured status line:
   green   Ready
   amber   working (Starting engine, Analyzing)
   red     a problem, shown as a short message

The gear icon in the top right corner of the panel opens the settings.

---------------------------------------------------------------------------
Part 4 - Settings
---------------------------------------------------------------------------

Each site keeps its own settings, so chess.com and lichess can differ. Open the settings while you are on the site you want to change.

   Your side
   Auto reads the board. You can force White or Black.

   Strength
   From 600 (Casual) up to 3000 (Legendary). Lower values make suggestions more human-like and occasionally less than best.

   Move lines
   How many lines to show: 1, 2 or 3.

   Threat highlights
   Marks the squares your opponent attacks.

   Blitz mode
   Faster engine and no thinking delay. Good for fast time controls.

---------------------------------------------------------------------------
Part 5 - Android
---------------------------------------------------------------------------

iOS does not allow third party browser extensions, so Android is the only mobile option. See ANDROID.md for Kiwi and Quetta.

---------------------------------------------------------------------------
Part 6 - Status Messages
---------------------------------------------------------------------------

   No active key          Activate a key (tap the message to open settings).
   Key expired            The key ran out. Activate a new one.
   Key revoked            The key was disabled. Contact support.
   Server unreachable     No connection to the Zenith server. Zenith retries by itself.
   Server busy            The server is overloaded. Wait a moment.
   System clock off       Your device time is wrong. Set it to automatic.
   Build not approved     This version is not enabled yet. Update the extension.
   Integrity check failed The extension files were changed. Reinstall Zenith.
   Engine not responding  The engine did not answer. Zenith retries, then reload the page.
   Extension updated      Reload the game page.
   No move for your side  Check that your side (Auto, White, Black) is correct.

If a problem stays, reload the game page once. Questions or bugs: message salzloskittelbanana on Discord.
