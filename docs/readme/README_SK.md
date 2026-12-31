<p align="center">
<img src="https://nuvio.tv/assets/nuvio-app-logo-wordmark.webp" alt="Nuvio" width="460">
</p>

<h1 align="center">
🇸🇰 Nuvio pre iOS / iPadOS — Slovenský návod
</h1>

<p align="center">
<a href="../../README.md">← Späť na hlavnú stránku</a>
</p>

<p align="center">
<img src="https://img.shields.io/badge/VERSION-1.1.0-2188ff?style=for-the-badge" alt="Version"> <img src="https://img.shields.io/badge/MINIMUM%20OS-iOS%20%2F%20iPadOS%2016.1%2B-555555?style=for-the-badge" alt="Minimum OS"> <img src="https://img.shields.io/badge/DEVICES-iPhone%20%26%20iPad-2ea44f?style=for-the-badge" alt="Devices"><br>
<img src="https://img.shields.io/badge/DISTRIBUTION-FULL-6f42c1?style=for-the-badge" alt="Distribution"> <img src="https://img.shields.io/badge/SIGNING-UNSIGNED%20IPA-e67e22?style=for-the-badge" alt="Signing"> <img src="https://img.shields.io/badge/UPDATES-AUTOMATIC-00a4ef?style=for-the-badge" alt="Updates"><br>
<img src="https://img.shields.io/badge/IPA%20SOURCE-OFFICIAL%20NUVIO-2ea44f?style=for-the-badge" alt="IPA source">
</p>

> [!IMPORTANT]
> Toto je **neoficiálny komunitný distribučný kanál pre SideStore**.
> Nejde o oficiálny distribučný kanál spoločnosti NuvioMedia.

<h2 align="center">📦 Pôvod IPA</h2>

<p align="center">
<strong>OFFICIAL NUVIO</strong><br><br>
Táto verzia používa oficiálnu FULL IPA aplikácie Nuvio. Originálna IPA sa stiahne z príslušného vydania NuvioMedia, overí sa a bez zmeny sa zrkadlí pre distribúciu cez SideStore.
</p>

<h2 align="center">📱 Aktuálna verzia</h2>

<p align="center">
<strong>Nuvio 1.1.0</strong><br>
Build 172<br>
iOS / iPadOS 16.1+<br>
iPhone & iPad<br>
FULL · Nepodpísaná IPA
</p>

<p align="center">
<a href="https://github.com/GrgoPitic/NuvioMobile/releases/tag/ios-1.1.0"><img src="https://img.shields.io/badge/GitHub_Release-VIEW_LATEST-2ea44f?style=for-the-badge&logo=github" alt="View latest release"></a> <a href="https://github.com/GrgoPitic/NuvioMobile/releases/download/ios-1.1.0/Nuvio-1.1.0.ipa"><img src="https://img.shields.io/badge/IPA-DOWNLOAD_LATEST-2188ff?style=for-the-badge&logo=apple" alt="Download IPA"></a>
</p>

<h2 align="center">🔗 Automatické aktualizácie cez SideStore</h2>

<p align="center">
V SideStore otvor <strong>Sources → Add Source</strong>
a vlož:
</p>

```text
https://raw.githubusercontent.com/GrgoPitic/NuvioMobile/cmp-rewrite/sidestore/source.json
```

<p align="center">
<a href="https://raw.githubusercontent.com/GrgoPitic/NuvioMobile/cmp-rewrite/sidestore/source.json"><img src="https://img.shields.io/badge/SideStore-source.json-6f42c1?style=for-the-badge&logo=apple" alt="SideStore source"></a>
</p>

<h2 align="center">✨ Čo je nové vo verzii 1.1.0</h2>

# Nuvio 1.1.0

Thank you to everyone who has contributed to the project, tested the betas, and supported us along the way.

> [!NOTE]
> On Android, choose **Stable** in **Settings → About → Update channel** for fewer updates and a more stable build. Choose **Beta** for frequent updates, with possible breaking changes. If you were already on a beta build, you stay on **Beta** until you switch.
>
> On iOS, choose the [stable or beta source](https://github.com/NuvioMedia/NuvioMobile#get-nuvio-mobile) in AltStore or SideStore.

## What's new

### Episode calendar
- See when new episodes air for shows you watch or have in your library. Switch between Agenda and Month views, with layouts for tablets and phones in landscape (@tapframe)
- Calendar marks season premieres and hides shows marked On Hold or Dropped (@skoruppa)
- Episode release alerts now follow the schedule in Calendar (@tapframe)
- Continue Watching can show premieres of new series in your library, with shorter air dates on poster cards (@skoruppa, @Alr67)

### Library and tracking
- Organize your Nuvio library by Watching, Plan to Watch, On Hold, Completed, or Dropped. Statuses update as you watch and sync across devices (@tapframe)
- Filter by genre, year, and watched status. The library remembers the last list and content type you chose for each profile (@skoruppa)
- Manage lists from the poster menu and see which titles you've saved with the optional **In library** badge (@tapframe, @skoruppa)
- Track rewatches with Simkl PRO or VIP and pick up a rewatch from Continue Watching (@Judzim, @skoruppa)
- Set the watched threshold for Simkl and MDBList. End credits markers take priority when available (@Judzim, @skoruppa)
- Trakt now keeps a local copy of each profile's library, refreshes only changed lists, and has a **Sync now** button (@skoruppa)
- Support for Stremio tracking add-ons, with a prompt before sharing your playback and library activity (@skoruppa)

### Downloads
- Redesigned Downloads with transfer speeds, watched episode counts, and controls to pause or resume all downloads (@tapframe)
- Download torrent streams for offline playback. Files from the same torrent queue up and download one at a time (@skoruppa)
- Long-press a media server stream and choose **Download file** to save the original file from your server (@skoruppa)
- Fixed retries on iOS and stopped incomplete downloads from showing as finished (@DAnaeto)

### Plex and Silo
- Connect Plex Media Server or Silo to browse, search, and play your library on Android and iOS (@ysosrs123)
- Choose a Plex Home user or Silo profile, resume playback, and sync watched status with your server (@ysosrs123)
- Signing in to Jellyfin or Emby on one profile no longer signs you out of another (@skoruppa)

### Built-in Usenet
- Add your own NNTP providers and Newznab indexers under **Settings → Integrations → Usenet** (@kernexshadow)
- Choose how each indexer searches and labels results. Filter and sort by quality, size, and language (@kernexshadow)
- Automatic Usenet fallback can try another release and keep your place if a stream fails (@kernexshadow)
- Test providers and tune connection counts on Android (@kernexshadow)

## Player
- Turn on **Are you still watching?** to pause after two to six auto-played episodes (@kvnshroom)
- With **Prefer Binge Group** on, auto-play checks the current add-on first for the next episode. Source fallback now works between episodes too (@skoruppa)
- Night Mode in ExoPlayer on Android makes dialogue and quiet sounds easier to hear at low volume (@kernexshadow)
- Remember your player brightness between sessions. On iOS, Picture in Picture restores the screen's original brightness (@tapframe, @WhiteGiso)
- Memory-only cache for torrent streaming (@skoruppa)
- Play ClearKey streams from add-ons on Android and iOS (@WhiteGiso)
- Better detection of opening and ending chapters. Next episode sources start loading before you skip to a post-credits scene (@skoruppa)
- If a stream cuts out halfway through an episode, the player saves your place and leaves the episode unwatched (@kernexshadow, @DAnaeto)

## Subtitles
- Turn on **Sync subtitles to audio** to line up add-on subtitles with dialogue when AutoSync can't use an embedded track (@DavidVamaiotu, @skoruppa)
- Faster AutoSync with better timing across different cuts, recaps, and inserted scenes (@DavidVamaiotu, @tapframe)
- With AutoSync on, long-press the selected add-on subtitle to see timing adjustments, change the sync source, or turn sync off for that track (@skoruppa)
- Long-press the subtitles button to turn subtitles off or back on (@skoruppa)
- Adjust outline width, set a separate style for ASS/SSA subtitles, and use font sizes up to 60 sp on Android (@skoruppa, @Laskco, @Joe00011)
- Fixed missing or duplicate ASS subtitles (@kernexshadow, @DAnaeto)
- The player can select your preferred subtitle even when the add-on responds after playback starts (@DavidVamaiotu, @sergihrs, @skoruppa)

## Home, details, and streams
- New launch animation that matches your app icon, plus a Gold icon for supporters (@tapframe, @skoruppa)
- Drag to reorder add-ons and let Home catalogs follow your add-on order (@skoruppa)
- When you open Details from Next Up, the episode you tapped is already selected (@DAnaeto)
- Play trailers from direct add-on links and read descriptions on trailer cards (@skoruppa)
- Reorder external rating providers and see episode ratings in the order your add-on uses (@halibiram, @skoruppa)
- Use stream formatting templates for built-in Usenet and media server results (@kernexshadow)

## Performance and fixes
- Stream results appear before the app finishes matching badges (@kernexshadow)
- Fixed resume positions for Simkl and MDBList movies when the stream length differs from the listed runtime (@kernexshadow)
- Switching decoders keeps your selected subtitle. Loading ASS subtitles preserves your audio track and playback position (@DAnaeto)
- Fixed live DASH streams jumping back on iOS and a crash when switching episodes or leaving the player (@WhiteGiso, @Larson-Logan)
- Fixed landscape content overlapping the Dynamic Island on iPhone (@tapframe)
- Playback resumes if you return to the app before Picture in Picture starts (@ram130)
- Switching profiles now loads the correct debrid settings, cloud library, and plugins. Signing out clears saved debrid API keys (@DAnaeto, @tapframe)
- Fewer false “link expired” errors when a debrid provider changes a file name (@rjshrjndrn, @ofers)
- Fixed playback when a playlist link points directly to a video file (@joaotolovi, @skoruppa)
- Fixed missing episodes when the first add-on returns a show without an episode list (@mvanhorn)

## Changes to know about
- **Catalogs** and **Collections** moved to **Settings → Content & Discovery**.
- The **View Details** button on Home was removed. Tap the banner to open the title.
- The full Android and iOS builds attached here include built-in Usenet and torrent downloads. Turn on **P2P Streaming** to download torrents.

## Localization
- Added Slovenian, Ukrainian, Simplified Chinese, and Traditional Chinese (@klemenko1, @insabon, @JadeDouble, @raymondlo88, @tapframe)
- Fixed Hebrew translations failing to load on Android, clipped Arabic text, and right-to-left text in Search, Watch Party, and subtitles (@Yosi-Brown, @i7xre, @muzii9, @halibiram)
- Translated trailer categories, library filters, and more player controls (@maximesourdin, @WhiteGiso, @skoruppa)
- Updated French, Greek, Hebrew, Hungarian, Italian, Polish, Portuguese, Portuguese (Brazil), Russian, Slovak, Spanish, Turkish, Urdu, and Vietnamese translations (@SK-Gits, @nosvasedis, @haveAnIssue, @uHleaf, @emgeje, @WhiteGiso, @skoruppa, @affcosta7, @jhojhocraazy, @sloopsargyle, @mmsw91, @Mangel-CC, @IberianSoldierPC, @halibiram, @stuntsnakee, @muzii9, @blueocean2308)

<h2 align="center">ℹ️ Ako distribúcia funguje</h2>

- Vždy sa preferuje oficiálna FULL IPA.
- Oficiálna IPA sa pred publikovaním overí.
- Dáta oficiálnej IPA sa pri zrkadlení nemenia.
- Ak oficiálna IPA nie je použiteľná, aktivuje sa záložný build.
- Záložný build používa presný zodpovedajúci oficiálny zdroj Nuvio.
- SideStore URL zostáva v oboch prípadoch rovnaká.

<h2 align="center">🔎 Overenie</h2>

<details>
<summary><strong>Zobraziť technické údaje</strong></summary>

```text
Oficiálny tag:     1.1.0
IPA source:        Official Nuvio IPA
Source reference:  Official release asset
IPA SHA256:        b35154a1a771198f44cd2078173dabfb9595f086626e07dc25ea738958344e5f
```

</details>

<p align="center">
<a href="../../README.md">← Späť na hlavnú stránku</a>
</p>
