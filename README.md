<div align="center">

<img src="docs/brand/logo.svg" alt="tuner-public-extension logo" width="84" />

# tuner-public-extension

**Ready-to-import public live TV, science, sports, music, and regional broadcast packs for Tuner—requiring zero backend resolver or account credentials.**

[![Schema: v1](https://img.shields.io/badge/schema-v1-10B981?style=flat-square)](#available-category-packs)
[![Packs: 5 Categories](https://img.shields.io/badge/packs-5%20categories-38BDF8?style=flat-square)](#available-category-packs)
[![Streams: 33 Live Feeds](https://img.shields.io/badge/streams-33%20verified%20HLS-F59E0B?style=flat-square)](#category-breakdown)
[![Resolver: Direct (None)](https://img.shields.io/badge/resolver-direct%20HLS-0F172A?style=flat-square)](#how-it-works)
[![Release: v1.1.1](https://img.shields.io/badge/release-v1.1.1-A3E635?style=flat-square)](https://github.com/yusriltakeuchi/tuner-public-extension/releases/tag/v1.1.1)

[Quick Start](#quick-start) · [Category Packs](#available-category-packs) · [Channel Breakdown](#category-breakdown) · [How It Works](#how-it-works) · [FAQ](#faq)

</div>

---

Every JSON file in this repository uses `"resolver": { "type": "none" }` and imports directly into **Tuner's Home screen** (`static_streams`) with zero external backend server, API key, or login required.

---

## Quick Start

1. Pick one or more category JSON packs below.
2. Open **Tuner** → **Profile** → **Extension Repositories** → **Add Repository**.
3. Paste the **Raw JSON URL** for your chosen file (replace `yusriltakeuchi/tuner-public-extension` if forked):

```text
https://raw.githubusercontent.com/yusriltakeuchi/tuner-public-extension/refs/heads/main/world-live-tv.json
```

4. Tap **Sync** — all channels inside that pack immediately appear under your **Home** live stream library grouped cleanly by category.

---

<a id="available-category-packs"></a>
## Available Category Packs (5 JSON Files)

| File | Pack Name | Focus & Categories | Channels | Raw GitHub URL *(copy to Tuner)* |
|---|---|---|---|---|
| [`world-live-tv.json`](world-live-tv.json) | **World Live TV Channels** | International News, Finance, Culture & Global Events | **8** | `https://raw.githubusercontent.com/.../world-live-tv.json` |
| [`indonesia-tv.json`](indonesia-tv.json) | **Indonesia Live TV & News** | National TV, Indonesian News, Business, Entertainment & Lifestyle | **7** | `https://raw.githubusercontent.com/.../indonesia-tv.json` |
| [`science-and-education.json`](science-and-education.json) | **Science, Space & Documentary TV** | Space & Astronomy, Tech News, Science, Nature & Education | **6** | `https://raw.githubusercontent.com/.../science-and-education.json` |
| [`sports-and-action.json`](sports-and-action.json) | **Sports, Motorsport & Action TV** | Football, Motorsport, Action Sports & Combat Sports | **6** | `https://raw.githubusercontent.com/.../sports-and-action.json` |
| [`music-and-lounge.json`](music-and-lounge.json) | **Music, Lounge & Video Radio TV** | Pop, Hip-Hop/Rap, Electronic/Dance, K-Pop & Visual Radio | **6** | `https://raw.githubusercontent.com/.../music-and-lounge.json` |

---

<a id="category-breakdown"></a>
## Category Breakdown

### 1. [`world-live-tv.json`](world-live-tv.json) — International News & Broadcasts
Covers global 24/7 free-to-air news desks, markets, and international cultural channels:
- **World News:** DW English, NHK World-Japan, CNA Asia, France 24 English, CBS News
- **Business & Finance:** Bloomberg TV
- **Culture & News:** Arirang TV
- **Sports & Culture:** Red Bull TV

### 2. [`indonesia-tv.json`](indonesia-tv.json) — Indonesia Free-to-Air TV & News
Curated public Indonesian national, news, finance, and entertainment feeds:
- **National TV:** TVRI Nasional, TVRI World
- **Indonesian News:** CNN Indonesia
- **Business & Finance:** CNBC Indonesia
- **General & Entertainment:** Trans TV, Trans7
- **Lifestyle & Culture:** Biznet Lifestyle

### 3. [`science-and-education.json`](science-and-education.json) — Science, Space & Documentaries
Science documentaries, nature exploration, history, and public education:
- **Space & Science:** Pluto TV Science
- **Science & History:** Smithsonian Channel Selects
- **Science & Documentary:** InWonder Science
- **Nature & Documentary:** Adventure Earth
- **Nature & Ecology:** Eko TV
- **Education:** ARD-alpha Education

### 4. [`sports-and-action.json`](sports-and-action.json) — Sports, Motorsport & Combat
Free ad-supported & public sports streams spanning global competitions:
- **Football:** FIFA+
- **Action & Extreme:** Red Bull TV, FUEL TV
- **Motorsport:** FloRacing
- **Combat Sports:** PFL MMA, Glory Kickboxing

### 5. [`music-and-lounge.json`](music-and-lounge.json) — Music TV & Visual Radio
Non-stop 24/7 music television across genres and live studio video feeds:
- **Pop & Adult Contemporary:** Deluxe Music
- **Pop & Chart Hits:** MTV Biggest Pop
- **Electronic & Dance:** m2o TV
- **K-Pop & Asian Pop:** KpopTV Play
- **Visual Radio & Hits:** Kiss Kiss TV, 7 RadioVisione

---

## How It Works

```text
extensions JSON (type: "none") ─▶ Tuner Backend verifies HTTPS + strips unsafe headers ─▶ Plays HLS (.m3u8) directly
```

- **Simple Mode Compatible:** Importing only packs from this repository keeps Tuner's clean 2-tab **Simple Mode** (*Home + Profile*) intact without enabling unused platform resolvers.
- **Rich Metadata (`v1.1.1`):** Each pack includes `version`, `icon_url`, `tags`, `behavior_hints`, and per-stream `description`, `country`, `language`, and `tags` so Tuner renders richer cards and searchable region/language labels.
- **Re-sync Safe:** Every entry carries a stable `id` (`tvri-nasional-hd`, `pluto-tv-science`, etc.) so tapping **Sync** updates stream URLs cleanly without duplicates.
- **Account Isolated:** Deleting a repository pack automatically removes its synced entries from your account while keeping your manually added streams safe.

---

## FAQ

<details>
<summary><strong>Can I import all 5 JSON files into the same Tuner account?</strong></summary>

Yes! Up to **10 extension repositories** can be active per account simultaneously, and every stream includes its own `category` label so Home stays organized cleanly.

</details>

<details>
<summary><strong>Why do streams open immediately without waiting for extraction?</strong></summary>

Every channel in this repo points straight to a public CDN `.m3u8` master playlist (`"stream_type": "hls"`), so Tuner skips external resolution and begins buffering immediately in the native player.

</details>

<details>
<summary><strong>What if a regional broadcaster blocks access outside certain countries?</strong></summary>

Broadcasters sometimes enforce CDN geo-restrictions or maintenance windows. Streams in this repository use HTTPS CDN endpoints verified reachable at publication time; re-sync anytime to pick up updated URLs.

</details>

---

## Verification

All JSON manifests use `schema_version: 1` and strictly HTTPS CDN endpoints verified prior to publication:

```bash
for f in *.json; do python3 -m json.tool "$f" > /dev/null && echo "Valid: $f"; done
```
