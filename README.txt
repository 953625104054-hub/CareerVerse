CareerVerse - website + VR world
================================

FILES
  index.html  - website (careers, finder, compare, roadmap, progress, certificate)
  world.html  - VR world (works on screen, headset controllers, phone VR box)
  Keep both files in the SAME folder.

OPTIONAL (not needed, the app works without them)
  backgrounds/hospital.jpg, school.jpg, software.jpg, airport.jpg, court.jpg
      360-degree photos used as the sky. Without them the built-in scenery is used.
  sounds/hospital.mp3, school.mp3 ... (same names)
      background sound. Without them the built-in generated sounds are used.

HOW TO RUN ON A COMPUTER (screen mode)
  Just double-click index.html. Click a place -> VR button.
  Drag to look, W A S D to walk.

HOW TO USE WITH A VR HEADSET (Quest etc.)  <-- needs HTTPS
  1. Put this folder online with any free host:
       - Netlify Drop: go to app.netlify.com/drop and drag this folder in
       - or GitHub Pages / Vercel
  2. Open the https:// link in the headset browser.
  3. Open a place, press "VR headset (use controllers)".
  4. Controls:
       Trigger          = click
       Thumbstick       = walk
       A / B / X / Y    = open or close the menu
       Menu button      = also at the bottom of your view (point at it)
  5. In the menu: Quiz, Play game, Sounds, Badges, Compare, Career match,
     Certificate status, Visit another place, Language, Sound on/off.

TEST THE VR MENUS ON A COMPUTER (no headset)
  Open world.html?career=hospital&vr=1  - the 3D menu button appears at the bottom
  of the screen; click it with the mouse. Everything you see is what the headset shows.

NOTES
  - Opening the menu during the game ends the game.
  - Certificate download needs typing your name: take off the headset and
    use the screen (index.html -> Certificate).
  - Progress is saved in the browser (localStorage) per device.
