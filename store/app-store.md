# Snack Monster: App Store listing

Paste these into App Store Connect → the app → the 1.0 version (and App Information for name, subtitle, category, privacy URL).
Character counts are checked against Apple's limits. The repo folder is `snackmerge`, but the store name is Snack Monster.

## App Information

**Name** (27/30)
```
Snack Monster: Merge & Feed
```

**Subtitle** (30/30)
```
Cute fruit drop & combo puzzle
```

**Primary category:** Games → Puzzle · **Secondary category:** Games → Casual

**Privacy Policy URL:** https://play.mellovibes.io/privacy

**Content rights:** Contains third-party content, with the rights to use it: the Kenney Food Kit 3D models (CC0), the Lilita One font (SIL Open Font License) and ads through AdMob. The monster is built in the game's code, and the music and sounds are synthesized in the game's code.

## Version 1.0

**Promotional text** (154/170, can be changed any time without a new build)
```
Merge snacks in the jar and feed the hungry monster the one it craves, before it gets grumpy! Play the Daily Jar: the same snacks for everyone, every day.
```

**Description** (1,482/4,000)
```
Drop snacks into the jar. Two of the same snack merge into the next one up the ladder: cherries become strawberries, strawberries become lemons... all the way up to a giant watermelon.

But you are not alone. A hungry monster leans over the jar, craving one snack at a time. Merge the snack it wants and its tongue snatches it right out of the jar for big points and room to breathe. Keep it waiting too long and it gets GRUMPY and stomps the jar!

HOW IT PLAYS
• Drag to aim, let go to drop
• Match two of a kind to merge them into something bigger
• Feed the monster its craving for bonus points
• Chain merges for combos, and merge two watermelons for the JACKPOT
• Keep snacks below the red line, or it's game over

SPECIAL SNACKS AND POWERS
• HOT PEPPER blows up small snacks nearby
• SPRINKLE CUPCAKE merges with anything it touches
• SHAKE the jar or POP a snack to rescue a messy game

KEEP COMING BACK
• DAILY JAR: the same snacks for everyone each day. Beat your daily best
• Discover all 11 snacks on the ladder
• The monster grows with every meal, and its cravings get fancier
• Share your score with friends

MADE FOR PHONES
• Plays offline, no account needed
• Optional videos give you an extra SHAKE, POP or CONTINUE, or buy NO ADS once to get every bonus without a video (restore it any time from the title screen)
• Pauses itself when you leave the app
• Sound and vibration each have their own switch on the title screen

Feed the monster. Don't let it get grumpy!
```

**Keywords** (99/100, comma-separated, no spaces; words already in the name and subtitle are indexed anyway)
```
watermelon,food,match,casual,physics,jar,daily,offline,kawaii,cherry,pizza,donut,stack,sweets,brain
```

**Support URL:** https://play.mellovibes.io (any page where players can reach you works)

**Copyright:** `2026 Mello Vibes Games`

**What's New in This Version** (first release, Apple shows this from 1.0.1 on):
```
Welcome to Snack Monster! Merge snacks, feed the monster and play a new Daily Jar every day.
```

## Screenshot captions (for the framed store images)
1. Merge two snacks into a bigger one
2. Feed the hungry monster
3. Don't let it get grumpy!
4. Discover every snack

Rendered with `tools/store_shots.swift` (usage in its header) on the title screen's peach `#FFE9D6`, captions in the logo's grape `#8A5CF6` with the highlight in berry `#FF5E7E`. The sources in `store/screenshots/` are the Google Play images, which already carry a caption and a rim, so only the gameplay inside the rim (x 133–946, y 423–1874 of the 1080×1920 image) was framed. Fresh iPhone captures from the simulator build (`IosBuild.Export -simulator`) would be sharper.

## App Review information
**Sign-in required:** No

**Notes for the reviewer** (3,478/3,500 incl. line breaks; paste the same text as the reply if App Review sends a Guideline 2.1 information request, with the recording attached):

**Before you paste it:** replace the CONFIRM: line in item 1 with the build you recorded, and make sure that build has this game's real AdMob IDs in `Ads.cs` (it still has Google's test IDs, so `IosBuild.Export` refuses a review build without `-testAds`).

```
Hello, and thank you for reviewing Snack Monster.

1. Screen recording
CONFIRM: The attached recording was captured on an iPhone running the latest iOS with build 1.0.0 (__) from TestFlight. It starts with a first launch from the home screen and shows the tracking prompt, the title screen (sound and vibration switches, NO ADS, RESTORE, PRIVACY POLICY), a game with the monster, the pause menu and the game-over screen.

2. Purpose and target audience
Snack Monster is a casual, single-player puzzle game for a general audience (rated 4+). The player drops snacks into a jar; two of the same snack merge into a bigger one. A monster craves one snack at a time and eats it when the player makes it; if it waits too long it gets grumpy and shakes the jar. The value is a relaxing, short-session game that plays offline, with a Daily Jar that gives everyone the same snacks each day.

3. How to access the main features
No account, login or sample files are needed. Tap PLAY (or DAILY JAR) on the title screen. The first game coaches in place: drag to aim, let go to drop, merge two of a kind, then merge the snack in the monster's bubble. HOW TO PLAY on the title screen shows the rules.
- Remove Ads (non-consumable, product ID snackmonster.remove_ads): the NO ADS button on the title screen, next to VIBRATION. It shows the price and appears once the product has loaded. It is not in the pause menu, whose MENU button returns to the title screen.
- Restore Purchases: the RESTORE button in the bottom row of the title screen.
- Privacy policy: PRIVACY POLICY in the same row. It opens https://play.mellovibes.io/privacy.
- Pause menu: the II button, top left during play (RESUME, RESTART, MENU).
- Rewarded videos (optional, always started by a tap): each game has one free SHAKE and one free POP (buttons at the bottom); after that their badge reads AD and a tap offers a video for another. The game-over screen offers CONTINUE (AD) once per game. With Remove Ads these bonuses need no video.
- There is no daily reward and no notifications. DAILY JAR is a daily puzzle with a seeded snack order, not a reward.

4. External services
- Google AdMob (Google Mobile Ads SDK) with Google's User Messaging Platform consent form: optional rewarded video ads.
- Apple In-App Purchase (StoreKit) through Unity In-App Purchasing, a library inside the app: buying and restoring Remove Ads. No purchase server.
- Apple App Tracking Transparency: asks before ads may use the advertising identifier, after Google's consent form where that applies.
- The iOS share sheet for SHARE on the game-over screen.
The game runs on the device and stores progress locally. It has no accounts, server, analytics, AI services or user-generated content.

5. Regional differences
The app works the same everywhere. Google's consent form is shown where the law requires it (such as the EEA, the UK and Switzerland), and there an AD CHOICES button joins the title screen's bottom row. Apple sets the local price, and video availability depends on Google's ad inventory in each country.

6. Regulated industry and third-party material
The app is a game and is not in a regulated industry. Its third-party material is licensed for this use: the 3D food models are the Kenney Food Kit (kenney.nl, CC0 public domain) and the Lilita One font is under the SIL Open Font License. The monster is built in code, and the music and sound effects are synthesized in code (no audio files).

Thank you,
Mello Vibes Games
```

## Age rating answers (expect 4+)
Cartoon or fantasy violence: None · Realistic violence: None · Sexual content or nudity: None · Profanity or crude humor: None · Alcohol, tobacco or drugs: None · Mature or suggestive themes: None · Horror or fear themes: None · Simulated gambling: None · Contests: None · Unrestricted web access: No · Medical or treatment information: No · User-generated content / messaging: No · In-app purchases: Yes · Advertising: Yes (rewarded, player-initiated)

## App Privacy answers
Data collection: **Yes**. Every row comes from the privacy manifests of Google Mobile Ads 13.11.0 and Google's User Messaging Platform 3.1.0 (the pods in `ios/snackmonster/Podfile`): Device ID, Advertising data, Crash data and Other diagnostic data from Google Mobile Ads alone, and Coarse location, Product interaction and Performance data from both, with UMP adding App functionality. Unity IAP 5.4.4 (`com.unity.purchasing`), Unity Services Core and Unity's own framework declare no collected data, and Snack Monster has no RevenueCat package and no `csc.rsp`, so ORBIT DEPOT's **Purchases → Purchase history** row is left out. Check them against the manifests when an SDK is updated.

| Data type | Used for | Linked to user | Used for tracking |
|---|---|---|---|
| Identifiers → Device ID | Third-party advertising, Developer's advertising, Analytics | Yes | Yes |
| Location → Coarse location | Third-party advertising, Developer's advertising, Analytics, App functionality | Yes | No |
| Usage data → Advertising data | Third-party advertising, Developer's advertising, Analytics | Yes | No |
| Usage data → Product interaction | Third-party advertising, Developer's advertising, Analytics, App functionality | Yes | No |
| Diagnostics → Crash data | Analytics | No | No |
| Diagnostics → Performance data | Third-party advertising, Developer's advertising, Analytics, App functionality | No | No |
| Diagnostics → Other diagnostic data | Third-party advertising, Developer's advertising, Analytics | No | No |

## In-app purchase to attach to the version
`snackmonster.remove_ads` (`IosRemoveAdsProduct` in `unity/Assets/Scripts/Ads.cs`; unique across the Apple account; Google Play keeps `remove_ads`), non-consumable, $2.99, display name "Remove Ads", description "Get every reward instantly, no videos." Add it under the version's **In-App Purchases** section before submitting, with its review screenshot (the title screen's NO ADS button).

**Review notes for the purchase:**
```
Remove Ads is a one-time unlock: SHAKE, POP and CONTINUE bonuses are granted without a rewarded video. Buy it with the NO ADS button on the title screen and restore it with RESTORE in the title screen's bottom row.
```

## Required images
| Asset | Size | Count |
|---|---|---|
| iPhone with Dynamic Island (medium, 6.1"/6.3") screenshots | 1206 × 2622 | `store/app-store/iphone-6.3/` (4): the slot App Store Connect asks for |
| 6.9" iPhone screenshots (if a 6.9" slot is shown) | 1320 × 2868 | `store/app-store/iphone-6.9/` (4) |
| 13" iPad screenshots | 2064 × 2752 | not needed: version 1.0 is iPhone-only (iPads run it in iPhone mode) |
| App preview video, iPhone | 886 × 1920, 15–30 s | optional, not made yet |
| App icon | 1024 × 1024 | comes from the build (`unity/Assets/Android/icon.png`) |
