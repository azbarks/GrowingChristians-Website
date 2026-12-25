# Growing Christians Website — Claude Context

Static download / help site for the Growing Christians apps (iPhone: `../GrowingChristians-iPhone`,
Android: `../GrowingChristians-Android`). Same pattern as `../../../Misc/BookIt/BookIt-Website`: plain HTML + one
shared `style.css`, no build step, no JavaScript. Intended for GitHub Pages as repo
**GrowingChristians-Website** → https://azbarks.github.io/GrowingChristians-Website

**Permission granted 2026-11-27:** Growing Christians Ministries (who own the talks and the name)
allowed Bruce to distribute the apps. The site can go public. Keep the "independent listener's app"
disclaimer on every page. The iPhone app's About links to `help.html` and `privacy.html` — don't rename them.

## Pages
- `index.html` — hero (Talks tab screenshot), feature cards, **Download** (`#download`):
  Android = `downloads/GrowingChristians.apk` (fixed name = permanent direct link; version shown on the button, currently 18); iPhone = App Store
  (https://apps.apple.com/us/app/growing-christians-talks/id6840097954, live since 2026-11-30).
- `help.html` — the full guide, sidebar sections. Keep in step with both apps' behavior.
- `privacy.html` — no data collected; only network = growingchristians.org / media.growingchristians.org
  (audio stream/download + page lookup) + Reading's RSS feeds and post pictures (images.squarespace-cdn.com). Update if the apps add any network call or permission.
- `style.css` — green palette from the app (`--accent #2E7D4A`, icon bg `#00382B`), Bitter + Source Sans 3, light + dark.
- `images/` — icon/favicon/apple-touch-icon from the iOS AppIcon; `shot-*.png` iPhone simulator screenshots.

## Updating the Android download
The file name is fixed (since 2026-12-10) so the direct link
https://azbarks.github.io/GrowingChristians-Website/downloads/GrowingChristians.apk never changes — don't rename it.
Each update: `cp ../GrowingChristians-Android/dist/GrowingChristians_android_vN.apk downloads/GrowingChristians.apk`,
then change the version number on the download button in `index.html` (and the "version N" notes for new features).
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
  (Growing Daily + Devotions, live from the site's RSS; read marks not in backup) — Android v17 on (v20: all ~300 devotions), iPhone in the next
  App Store update (index + help say so; drop those notes once the iPhone update is live).
