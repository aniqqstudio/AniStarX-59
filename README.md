# AniStarX

**Watch Anime in Hindi Dub, English & Japanese**

Fork of [AniDash](https://github.com/anshdeepofficial1/AniDash) rebranded for AniQQ Studio.

## What changed in this fork

- App display name → **AniStarX**
- Deep links scheme → `anistarx://`
- AdMob App ID added: `ca-app-pub-3789848201437175~5442456290`
- `google_mobile_ads` dependency added
- Publisher set to AniQQ Studio

## Hindi Dub support

AniDash already has Hindi source support.  
To get more Hindi Dub sources, add this extension repo inside the app:

```
https://raw.githubusercontent.com/msrofficial/anime-repo/repo/index.min.json
```

**How to add:**
1. Open AniStarX
2. Go to Settings → Extensions / Browse → Extension Repositories
3. Paste the URL above and add it
4. Install **AnimeDubHindi** and other Hindi extensions

## AdMob IDs

- App ID: `ca-app-pub-3789848201437175~5442456290`
- Banner: `ca-app-pub-3789848201437175/8040487446`
- Interstitial: `ca-app-pub-3789848201437175/2624721262`

## Build

This is a full Flutter project. To build APK you need Flutter SDK:

```bash
flutter pub get
flutter build apk --release
```

Or use the existing GitHub Actions from the original project if present.

## Original project

All credit for the core app goes to [anshdeepofficial1/AniDash](https://github.com/anshdeepofficial1/AniDash).

## License

Apache License 2.0 (same as upstream)
