# Growing Christians Website — Claude Context

Static download / help site for the Growing Christians apps (iPhone: `../GrowingChristians`,
Android: `../GrowingChristians-Android`). Same pattern as `../bookit_website`: plain HTML + one
shared `style.css`, no build step, no JavaScript. Intended for GitHub Pages as repo
**GrowingChristians-Website** → https://azbarks.github.io/GrowingChristians-Website

**Permission granted 2026-11-27:** Growing Christians Ministries (who own the talks and the name)
allowed Bruce to distribute the apps. The site can go public. Keep the "independent listener's app"
disclaimer on every page. The iPhone app's About links to `help.html` and `privacy.html` — don't rename them.

## Pages
- `index.html` — hero (Talks tab screenshot), feature cards, **Download** (`#download`):
  Android = `downloads/GrowingChristians_android_vN.apk` (version in the name, currently v17); iPhone = App Store
  (https://apps.apple.com/us/app/growing-christians-talks/id6840097954, live since 2026-11-30).
- `help.html` — the full guide, sidebar sections. Keep in step with both apps' behavior.
- `privacy.html` — no data collected; only network = growingchristians.org / media.growingchristians.org
  (audio stream/download + page lookup) + Reading's RSS feeds and post pictures (images.squarespace-cdn.com). Update if the apps add any network call or permission.
- `style.css` — green palette from the app (`--accent #2E7D4A`, icon bg `#00382B`), Bitter + Source Sans 3, light + dark.
- `images/` — icon/favicon/apple-touch-icon from the iOS AppIcon; `shot-*.png` iPhone simulator screenshots.

## Updating the Android download
The file name includes the version, so each update changes three things:
1. `git mv` the old `downloads/GrowingChristians_android_vOLD.apk` to the new name, then copy the new one over it:
   `cp ../GrowingChristians-Android/dist/GrowingChristians_android_vN.apk downloads/`
2. the download button in `index.html`
3. the file name in `help.html` (`#install-android`)
It is debug-signed. Updates install over it only while signed with the same key (this Mac's
`~/.android/debug.keystore`) — before a wide release, switch to a proper release key (and then
everyone reinstalls once).

## Keep accurate
- iPhone needs iOS 17+ (app target IPHONEOS_DEPLOYMENT_TARGET = 17.0) — keep help.html in step if it changes. Android 8+.
- Behaviors described: listen counted only at end of playback; Mark as Heard (date); remove a date
  (swipe on iPhone, × on Android); iPhone book swipes (right = Heard It, left = Play); speed 0.75–2×;
  ⟲15 / 30⟳; downloads (talk row, book menu, Manage Downloads, auto-remove default ON, iPhone pauses
  downloads in background); Start Over keeps history; backup merges, works iPhone ⇄ Android;
  history only on the phone (Android auto-backup is off since versionCode 5).
- Courses (Hermeneutics, Christian Decision Making; per-course Start Over; not in History/progress) and Reading
  (Growing Daily + Devotions, live from the site's RSS; read marks not in backup) — Android v17 now, iPhone in the next
  App Store update (index + help say so; drop those notes once the iPhone update is live).
