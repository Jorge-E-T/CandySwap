CANDY SWAP
==========

What's in this folder
- index.html     The whole game (works on the rabbit r1, phones and computers)
- install.html   Shows the QR code your rabbit r1 scans to install the game
- manifest.json  Lets phones and computers install the game as an app
- sw.js          Lets the game work offline after the first visit
- icons/         App icons for iPhone, Android and computers

1. Put it online
   Upload this whole folder, as is, to any web host that uses https,
   such as GitHub Pages or Netlify. Keep the icons folder next to index.html.

2. Install on the rabbit r1
   - Open  https://YOUR-SITE/install.html  on your computer or phone.
   - On the r1 (rabbitOS 2), swipe left from the main screen, tap "click to scan"
     and point it at the QR code. Confirm the install.
   - If the r1 doesn't accept the "Creation QR", switch to "Plain link QR" and scan again.

3. Install on a phone or computer
   - iPhone: open the site in Safari > Share > Add to Home Screen.
   - Android: open it in Chrome > menu > Install app (or Add to Home screen).
   - Computer: in Chrome or Edge, click the install icon in the address bar.

When you upload an update
- Change the version name on the first code line of sw.js
  (for example candyswap-v7 to candyswap-v8) so installed copies update.
- For the r1, raise the Version number on install.html by 1 and scan again.
