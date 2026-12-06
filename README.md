<div align="center">

<img src="assets/artist.jpg" alt="DANNYREESE70" width="180"/>

# DANNYREESE70

**Outlaw country rock & truck-driver songs · Sherman, Texas**

I write my lyrics and sing all the vocals. I also build the sites and tools around the music — a free live radio show for independent artists, an artist site, a jingle business, and a 21-site regional auction network — with help from my AI assistant.

I run my businesses with my Grok Bot assistant, Bo, which handles my websites, code, and day-to-day work alongside me.

[DANNYREESE70 LIVE](https://liveonairradiomusicreview.com) · [dannyreese70.com](https://www.dannyreese70.com) · [Jingles for Business](https://www.jinglesforbusiness.com)

[![DANNYREESE70 LIVE](https://img.shields.io/badge/LIVE_SHOW-liveonairradiomusicreview.com-ff3b30?style=flat-square)](https://liveonairradiomusicreview.com)
[![Artist site](https://img.shields.io/badge/MUSIC-dannyreese70.com-111111?style=flat-square)](https://www.dannyreese70.com)
[![Jingles](https://img.shields.io/badge/JINGLES-jinglesforbusiness.com-c9a227?style=flat-square)](https://www.jinglesforbusiness.com)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://github.com/dannyreese70)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://github.com/dannyreese70)
[![Cloudflare D1](https://img.shields.io/badge/Cloudflare-D1-F38020?style=flat-square)](https://github.com/dannyreese70)
[![Lyric Tap Timer](https://img.shields.io/badge/TRY-Lyric_Tap_Timer-2ea44f?style=flat-square)](https://dannyreese70.github.io/lyric-tap-timer/)

</div>

## What I've built

### DANNYREESE70 LIVE
**[liveonairradiomusicreview.com](https://liveonairradiomusicreview.com)** — a free live radio music-review show for independent artists.

Artists can submit songs at any time, including while the show is on the air. Each artist can send up to 10 songs a day at no charge. Every song in that day's queue is played in full (the show keeps going past midnight if it has to). Listeners vote 1 to 10 for as long as a song is playing — no account required — and the scores feed a live leaderboard. The live show runs every day from 4:00 PM to midnight CT, with a 24/7 radio stream around it.

Optional paid extras are there if someone wants them, but they are not required to get on the air: Cut the Line ($10), Super Cut the Line ($40), and one optional Extra Song ($5). The site also has a mobile vote page, live chat, artist coaching, show sponsorships, and optional tips for the hosts.

The public show-site code is in [dannyreese70-live-show](https://github.com/dannyreese70/dannyreese70-live-show).

## Open-source tools

MIT-licensed free tools I built for independent musicians:

- **[Lyric Tap Timer](https://github.com/dannyreese70/lyric-tap-timer)**: play a song in your browser and tap as each lyric line starts to make a timed .lrc lyrics file. Try it live: https://dannyreese70.github.io/lyric-tap-timer/
- **[lyric-line-video](https://github.com/dannyreese70/lyric-line-video)**: burns lyrics into a music video along the bottom of the screen, one line at a time, with ffmpeg (works with the .lrc files from the tap timer).
- **[song-release-check](https://github.com/dannyreese70/song-release-check)**: checks a song file's length, loudness and size before you upload it to a distributor or a show.

## Music site
**[www.dannyreese70.com](https://www.dannyreese70.com)** — my official artist website.

## Jingles for Business
**[www.jinglesforbusiness.com](https://www.jinglesforbusiness.com)** — custom jingles for radio, TV, podcasts, and local businesses, written and sung by me.

## Regional auction-site network
A 21-site network of online auction platforms, each on its own domain, covering Texas and southern Oklahoma.

| Site | URL |
| :--- | :--- |
| Abilene Bids | https://www.abilenebids.com |
| Amarillo Bids | https://www.amarillobids.com |
| Ardmore Bids | https://www.ardmorebids.com |
| Brazos Valley Bids | https://www.brazosvalleybids.com |
| Central Texas Bids | https://www.centraltexasbids.com |
| Coastal Bend Bids | https://www.coastalbendbids.com |
| Collin County Bids | https://www.collincountybids.com |
| Denton Bids | https://www.dentonbids.com |
| East Texas Bids | https://www.easttexasbids.com |
| Fort Worth Bids | https://www.fortworthbids.com |
| Lubbock Bids | https://www.lubbockbids.com |
| Oklahoma City Bids | https://www.oklahomacitybids.com |
| Permian Basin Bids | https://www.permianbasinbids.com |
| Red River Valley Bids | https://www.redriverbids.com |
| Rio Grande Valley Bids | https://www.riograndevalleybids.com |
| Rockwall Bids | https://www.rockwallbids.com |
| San Angelo Bids | https://www.sanangelobids.com |
| Texoma Bids | https://www.texomabids.com |
| T-Town Bids | https://www.ttownbids.com |
| Waco Bids | https://www.wacobids.com |
| Wichita Falls Bids | https://www.wichitafallsbids.com |

## Tech used

Checked against the running projects, not a wish list:

- **Cloudflare Workers** — auction sites, the jingle site, the show-domain / live-chat worker, and the show cron worker
- **Cloudflare Pages** and **Pages Functions** — artist site and the live-show app (submissions, voting, lineup, checkout)
- **Cloudflare D1** — show database and each auction site's database
- **Cloudflare KV** — show audio, photos, and video
- **Cloudflare Durable Objects** — live show chat, and the real-time hub on each auction site
- **Cron Triggers** — show clock, radio watchdog, and auction close-out (every minute)
- **Cloudflare Workers AI** — artist-coaching reports on the show
- **Cloudflare Email Sending** — auction-site mail
- **Square** — paid show extras (cut-the-line, coaching, tips, sponsorships)
- **Brevo** — show confirmation, reminder, and results email
- **Caster.fm** — 24/7 radio stream for the show
- **Python** — static-site generator for the artist site and show pages

## Links

[YouTube](https://www.youtube.com/@DannyReese70) · [X](https://x.com/DANNYREESE70) · [Instagram](https://www.instagram.com/dannyreese70/) · [Pinterest](https://www.pinterest.com/dannyreese70/)

[![YouTube](https://img.shields.io/badge/YouTube-@DannyReese70-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@DannyReese70)
[![X](https://img.shields.io/badge/X-@DANNYREESE70-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/DANNYREESE70)
[![Instagram](https://img.shields.io/badge/Instagram-dannyreese70-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/dannyreese70/)
[![Pinterest](https://img.shields.io/badge/Pinterest-dannyreese70-BD081C?style=flat-square&logo=pinterest&logoColor=white)](https://www.pinterest.com/dannyreese70/)
