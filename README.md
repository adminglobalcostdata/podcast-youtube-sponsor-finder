# Podcast & YouTube Sponsor Finder - Ads, Codes

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/podcast-youtube-sponsor-finder) ![Pricing](https://img.shields.io/badge/pricing-pay%20per%20result-green) ![AI](https://img.shields.io/badge/AI-LLM%20powered-purple)

Give podcasts (RSS, Apple Podcasts link or name) or YouTube channels: get every sponsor they read, with links, promo codes, number of episodes and first and last seen dates. For sponsorship sales, ad buyers and brand monitoring. Pay per show.

**Run it on Apify (no install, no API key to manage):** [Podcast & YouTube Sponsor Finder - Ads, Codes](https://apify.com/phonic_lily/podcast-youtube-sponsor-finder)

## Example input
```json
{
  "podcasts": [
    "https://feeds.megaphone.fm/hubermanlab",
    "The Tim Ferriss Show"
  ],
  "youtubeChannels": [
    "https://www.youtube.com/@mkbhd"
  ]
}
```

## Example output (real run, shortened)
```json
{
  "input": "https://feeds.megaphone.fm/hubermanlab",
  "show": "Huberman Lab",
  "platform": "podcast",
  "source": "https://feeds.megaphone.fm/hubermanlab",
  "episodes_scanned": 30,
  "period_from": "2026-08-17",
  "period_to": "2026-11-26",
  "episodes_with_sponsors": 30,
  "sponsor_reads_per_episode": 3.83,
  "sponsors_count": 13,
  "sponsors": [
    {
      "brand": "AG1",
      "category": "nutrition",
      "episodes": 30,
      "share_of_episodes_percent": 100,
      "first_seen": "2026-08-17",
      "last_seen": "2026-11-26",
      "links": [
        "https://drinkag1.com/huberman"
      ],
      "offers": [],
      "latest_episode": {
        "title": "Essentials: How to Learn Better & Create Your Best Future | Tim Ferriss",
        "date": "2026-11-26",
        "url": "https://www.hubermanlab.com/episode/essentials-how-to-learn-better-and-create-your-best-future-tim-ferriss"
      }
    },
    {
      "brand": "Eight Sleep",
      "category": "sleep tech",
      "episodes": 17,
      "share_of_episodes_percent": 56.7,
      "first_seen": "2026-08-24",
      "last_seen": "2026-11-19",
      "links": [
        "https://eightsleep.com/huberman"
      ],
      "offers": [],
      "latest_episode": {
        "title": "Essentials: Nicotine's Effects on the Brain & Body & How to Quit Smoking or Vaping",
        "date": "2026-11-19",
        "url": "https://www.hubermanlab.com/episode/essentials-nicotines-effects-on-the-brain-and-body-and-how-to-quit-smoking-or-vaping"
      }
    },
    {
      "brand": "LMNT",
      "category": "hydration",
      "episodes": 15,
      "share_of_episodes_percent": 50,
      "first_seen": "2026-08-17",
      "last_seen": "2026-11-26",
      "links": [
        "https://drinklmnt.com/huberman"
      ],
      "offers": [],
      "latest_episode": {
        "title": "Essentials: How to Learn Better & Create Your Best Future | Tim Ferriss",
        "date": "2026-11-26",
        "url": "https://www.hubermanlab.com/episode/essentials-how-to-learn-better-and-create-your-best-future-tim-ferriss"
      }
    },
    {
      "brand": "Function",
      "category": "health products",
      "episodes": 12,
      "share_of_episodes_percent": 40,
      "first_seen": "2026-08-17",
      "last_seen": "2026-11-23",
      "links": [
        "https://functionhealth.com/huberman"
      ],
      "offers": [],
      "latest_episode": {
        "title": "Access the Power of Now to Experience Life More Fully | Eckhart Tolle",
        "date": "2026-11-23",
        "url": "https://www.hubermanlab.com/episode/access-the-power-of-now-to-experience-life-more-fully-eckhart-tolle"
      }
    }
  ],
  "ai_model": "openai/gpt-4.1-mini",
  "ai_tokens": 15232,
  "analyzed_at": "2026-11-26T15:57:55.205Z"
}
```
Full items: [`example-output.json`](example-output.json).

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/podcast-youtube-sponsor-finder').call(run_input={"podcasts": ["https://feeds.megaphone.fm/hubermanlab", "The Tim Ferriss Show"], "youtubeChannels": ["https://www.youtube.com/@mkbhd"]})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~podcast-youtube-sponsor-finder/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d @example-input.json
```
It also works as a tool for AI agents through the Apify MCP server: `https://mcp.apify.com?tools=phonic_lily/podcast-youtube-sponsor-finder`.

## Use this tool when…

- you **sell podcast or YouTube sponsorships** and want the list of brands already buying ads on shows like yours, with how often they come back;
- you **buy ads** and want to see which shows your competitors sponsor, since when, and with which offer or promo code;
- you do **brand monitoring** or market research on creator advertising.

## What it does

Give podcasts (an **RSS feed link**, an **Apple Podcasts link** or just the **name**) and/or **YouTube channels** (link, @handle or channel id). The Actor reads the notes of the latest episodes, or the descriptions of the latest videos, and returns per show:

- every **sponsor**: brand, category, **links**, **offers and promo codes**;
- for each sponsor, the **number of episodes** and the share of episodes it appears in, the **first and last date seen**, and its latest episode;
- how many episodes carry ads and how many sponsors are read per episode.

Counts and dates are computed from the episodes themselves, not guessed by the AI. Before the AI reads anything, each episode note is cut down to the lines around sponsor cues ("sponsored by", "use code", "% off", "go to brand.com/show"…), so the show's own links, guests and topics are left out.

## Quick start

```json
{
  "podcasts": ["https://feeds.megaphone.fm/hubermanlab", "The Tim Ferriss Show"],
  "youtubeChannels": ["https://www.youtube.com/@mkbhd"],
  "maxEpisodes": 50
}
```

## Output (one item per show)

| field | meaning |
|---|---|
| `show`, `platform`, `source` | the podcast or channel and its feed |
| `episodes_scanned`, `period_from`, `period_to` | what was read |
| `episodes_with_sponsors`, `sponsor_reads_per_episode`, `sponsors_count` | how much advertising the show carries |
| `sponsors[]` | `brand`, `category`, `episodes`, `share_of_episodes_percent`, `first_seen`, `last_seen`, `links[]`, `offers[]`, `latest_episode` |

## Honest scope

- Sponsors are read from **episode notes and video descriptions**. A sponsor that is only spoken in the audio or shown on screen, and not written in the notes, is not found.
- YouTube's public channel feed gives the **15 latest videos** of a channel. Podcasts give up to 300 episodes.
- Some channels send all sponsors to one page (for example a "partners" link); the Actor then lists that link, not each brand behind it.
- A show whose feed cannot be read is skipped and **not billed**.

## Pricing

Pay per show analysed. The AI call runs through Apify's OpenRouter integration and is billed to your Apify account at OpenRouter rates (a show of 50 episodes uses a few thousand tokens).

## More AI research Actors

- [EU Tender Bid/No-Bid Qualifier](https://apify.com/phonic_lily/tender-bid-qualifier): scores EU public tenders (TED) against your company profile: go, no-go or check.
- [Privacy Policy & Terms Change Explainer](https://apify.com/phonic_lily/policy-change-explainer): explains what changed in a privacy policy or terms page since an earlier version.
- [Datasheet to Specs](https://apify.com/phonic_lily/datasheet-to-specs): turns any product PDF datasheet into structured JSON specifications.
- [Company Tech Stack & Hiring Signals](https://apify.com/phonic_lily/job-posting-tech-signals): reads a company's open jobs and returns its tech stack, teams hiring and buying signals.

## Data sources
- **Podcast RSS feeds**: The show's own public RSS feed (episode notes)
- **Apple Podcasts**: https://itunes.apple.com/search and /lookup (public, to find the RSS feed of a show)
- **YouTube**: https://www.youtube.com/feeds/videos.xml?channel_id={id} (public channel feed, 15 latest videos)

## Feedback
Found a wrong result or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/podcast-youtube-sponsor-finder.html](https://adminglobalcostdata.github.io/datasets/podcast-youtube-sponsor-finder.html).

Same theme:
- [EU Tender Bid Qualifier: Go/No-Go on TED Tenders](https://github.com/adminglobalcostdata/tender-bid-qualifier)
- [Privacy Policy & Terms Change Explainer (AI)](https://github.com/adminglobalcostdata/policy-change-explainer)
- [PDF Datasheet to Specs JSON: Any Manufacturer (AI)](https://github.com/adminglobalcostdata/datasheet-to-specs)
- [Company Tech Stack & Hiring Signals from Job Posts](https://github.com/adminglobalcostdata/job-posting-tech-signals)
