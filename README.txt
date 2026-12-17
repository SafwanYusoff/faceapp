ShadeFinder - iPhone web app (PWA)
==================================

What is in this folder
  index.html             the app
  manifest.webmanifest   app name, colours and icons for "Add to Home Screen"
  shades.json            6,806 foundation shades from 107 brands with hex colour codes
  sw.js                  lets the app open offline after the first visit
  icons/                 home screen icons

Why it has to be hosted
  iPhone cannot run this app from the Files app: Files only shows a preview,
  with no camera and no buttons. Safari must open it from an https:// web
  address. Hosting is free with either option below, and no Mac is needed.


OPTION A - Netlify Drop (easiest, needs a computer browser: Windows, Mac or Chromebook)
  1. Unzip ShadeFinder-PWA.zip.
  2. Go to https://app.netlify.com/drop
  3. Drag the unzipped "ShadeFinder" folder onto the page.
  4. Netlify gives you an address like https://something.netlify.app
     Create a free account when asked, or the site is deleted after an hour.
     You can rename the site in Site settings.


OPTION B - GitHub Pages (works from a computer, or from the iPhone in Safari)
  1. Create a free account at https://github.com and tap New repository.
     Name it, e.g. shadefinder, and set it to Public.
  2. Tap "uploading an existing file" and upload index.html,
     manifest.webmanifest, shades.json, sw.js and the icons folder (keep the folder name
     "icons"). Tap Commit changes.
  3. Go to Settings > Pages > Branch: main, folder: / (root) > Save.
  4. After 1-2 minutes the app is at https://YOUR-NAME.github.io/shadefinder/


Install on the iPhone
  1. Open the https address in Safari.
  2. Tap Share (square with arrow), then Add to Home Screen, then Add.
  3. Open ShadeFinder from the home screen. It runs full screen. The first
     time you use "Use live camera", allow camera access.
  Tip: "Take a selfie" always works. If live camera is refused, open
  Settings > Apps > Safari > Camera > Allow (or in Safari tap aA >
  Website Settings > Camera).


Updating the app later
  Upload the new index.html, and in sw.js change VERSION (e.g. to
  'shadefinder-v2') so installed phones load the new version.

Requirements
  iOS 15 or later (Safari, or Chrome/Edge on iPhone). Also works on Android.
  Saved results stay on that phone only.
