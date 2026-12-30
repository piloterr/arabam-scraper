<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=arabam-scraper"><img src="images/banner.png" alt="Arabam Scraper API by Piloterr – scrape Arabam data as JSON" width="100%"></a>
</p>

# Arabam Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=arabam-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Arabam Scraper API** lets you extract public data from Arabam as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Arabam Ad API** — Read one used car ad from Arabam, a Turkish marketplace, by URL: price, year, mileage, fuel, photos and seller text.
- **Arabam Search API** — Search used cars on Arabam, a Turkish car marketplace, by keyword or listing URL: price, year, mileage and city.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Arabam Ad API](#arabam-ad-api) | `/v2/arabam/ad` | 200 | Read one used car ad from Arabam, a Turkish marketplace, by URL |
| [Arabam Search API](#arabam-search-api) | `/v2/arabam/search` | 200 | Search used cars on Arabam, a Turkish car marketplace, by keyword or listing URL |

## Table of contents

- [How it works](#how-it-works)
- [Arabam Ad API](#arabam-ad-api)
- [Arabam Search API](#arabam-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=arabam-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Arabam Ad API

Read one used car ad from Arabam, a Turkish marketplace, by URL: price, year, mileage, fuel, photos and seller text.

`GET | POST https://api.piloterr.com/v2/arabam/ad` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL or path of a used car ad on arabam.com. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/arabam/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.arabam.com/ilan/sahibinden-satilik-fiat-egea-1-3-multijet-easy/sahibinden-fiat-egea-1-3-multijet-easy-manuel-2017-model/46387847",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ArabamAd = {
  id?: string;
  url?: string;
  fuel?: string;
  make?: string;
  name?: string;
  year?: number;
  color?: string;
  image?: string;
  model?: string;
  price?: number;
  images?: string[];
  version?: string;
  currency?: string;
  location?: string;
  power_hp?: number;
  body_type?: string;
  mileage_km?: number;
  description?: string;
  transmission?: string;
  power_display?: string;
  price_display?: string;
  mileage_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.arabam.com/ilan/sahibinden-satilik-fiat-egea-1-3-multijet-easy/sahibinden-fiat-egea-1-3-multijet-easy-manuel-2017-model/46387847",
});

const response = await fetch(`https://api.piloterr.com/v2/arabam/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ArabamAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/arabam/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.arabam.com/ilan/sahibinden-satilik-fiat-egea-1-3-multijet-easy/sahibinden-fiat-egea-1-3-multijet-easy-manuel-2017-model/46387847"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "46387847",
  "url": "https://www.arabam.com/ilan/sahibinden-satilik-fiat-egea-1-3-multijet-easy/sahibinden-fiat-egea-1-3-multijet-easy-manuel-2017-model/46387847",
  "fuel": "Dizel",
  "make": "Fiat",
  "name": "Sahibinden Fiat Egea 1.3 Multijet Easy 2017 Model İstanbul 230.000 km Beyaz",
  "year": 2017,
  "color": "Beyaz",
  "image": "https://arbstorage.mncdn.com/ilanfotograflari/2026/12/21/46387847/0b2be338-d494-4d7c-81bc-23fd43fca58a_image_for_silan_46387847_580x435.jpg",
  "model": "Egea",
  "price": 620000,
  "images": [
    "https://arbstorage.mncdn.com/ilanfotograflari/2026/12/21/46387847/0b2be338-d494-4d7c-81bc-23fd43fca58a_image_for_silan_46387847_580x435.jpg",
    "https://arbstorage.mncdn.com/ilanfotograflari/2026/12/21/46387847/5677efd5-da39-41d5-9a82-0435f5211756_image_for_silan_46387847_580x435.jpg"
  ],
  "version": "1.3 Multijet Easy",
  "currency": "TRY",
  "location": "Kartaltepe Mh. Küçükçekmece, İstanbul",
  "power_hp": 95,
  "body_type": "Sedan",
  "mileage_km": 230000,
  "description": "Model yükseltme nedeniyle satılıktır. Yakıtını koyup binilebilecek, yeni bakımlı ve ekstralı bir araçtır. • Yıl / Yakıt / Vites: 2017 – 1…",
  "transmission": "Düz",
  "power_display": "95 hp",
  "price_display": "620.000 TL",
  "mileage_display": "230.000 km"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Arabam ad number. |
| `url` | string | URL of the ad. |
| `fuel` | string | Fuel type, in Turkish. |
| `make` | string | Car make. |
| `name` | string | Title of the ad. |
| `year` | integer | Model year. |
| `color` | string | Paint colour, in Turkish. |
| `image` | string | First photo of the car. |
| `model` | string | Model range. |
| `price` | integer | Asking price as a number. |
| `images` | string[] | Photo URLs of the car. |
| `version` | string | Engine and trim version. |
| `currency` | string | Currency code of the price. |
| `location` | string | Neighbourhood, district and city of the car. |
| `power_hp` | integer | Engine power in horsepower. |
| `body_type` | string | Body style. |
| `mileage_km` | integer | Distance driven in kilometres. |
| `description` | string | Text written by the seller. |
| `transmission` | string | Gearbox type, in Turkish. |
| `power_display` | string | Engine power as written on the page. |
| `price_display` | string | Asking price as written on the page. |
| `mileage_display` | string | Mileage as written on the page. |

## Arabam Search API

Search used cars on Arabam, a Turkish car marketplace, by keyword or listing URL: price, year, mileage and city.

`GET | POST https://api.piloterr.com/v2/arabam/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or the URL of a listing page on arabam.com, up to 300 characters. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/arabam/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.arabam.com/ikinci-el/otomobil",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ArabamSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    year?: number;
    color?: string;
    image?: string;
    model?: string;
    price?: number;
    currency?: string;
    location?: string;
    mileage_km?: number;
    price_display?: string;
    mileage_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "https://www.arabam.com/ikinci-el/otomobil",
});

const response = await fetch(`https://api.piloterr.com/v2/arabam/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ArabamSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/arabam/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.arabam.com/ikinci-el/otomobil"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "46387847",
      "url": "https://www.arabam.com/ilan/sahibinden-satilik-fiat-egea-1-3-multijet-easy/sahibinden-fiat-egea-1-3-multijet-easy-manuel-2017-model/46387847",
      "name": "Sahibinden Fiat Egea 1.3 MultiJet Easy Manuel 2017 Model",
      "year": 2017,
      "color": "Beyaz",
      "image": "https://arbstorage.mncdn.com/ilanfotograflari/2026/12/21/46387847/0b2be338-d494-4d7c-81bc-23fd43fca58a_image_for_silan_46387847_240x180.jpg",
      "model": "Fiat Egea 1.3 Multijet Easy",
      "price": 620000,
      "currency": "TRY",
      "location": "İstanbul",
      "mileage_km": 230000,
      "price_display": "620.000 TL",
      "mileage_display": "230.000 km"
    }
  ],
  "pagination": {
    "next": "https://www.arabam.com/ikinci-el/otomobil?page=2",
    "page": 1,
    "per_page": 23,
    "total_pages": 50,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Car listings, each with id, name, url, price, currency, city, year, mileage, colour, model and image. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].year` | integer |  |
| `results[].color` | string |  |
| `results[].image` | string |  |
| `results[].model` | string |  |
| `results[].price` | integer |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].mileage_km` | integer |  |
| `results[].price_display` | string |  |
| `results[].mileage_display` | string |  |
| `pagination` | object | Paging data: page, per_page, total_results (null), total_pages and the next page URL. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | null |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Arabam plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=arabam-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Arabam?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/arabam/ad` **200**, `/v2/arabam/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=arabam-scraper) for plans.

### What data does the Arabam API return?

Each endpoint returns structured JSON: **Arabam Ad** — `id`, `url`, `fuel`, `make`, `name`, `year`; **Arabam Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].year`, `results[].color`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [Artsper Scraper API](https://github.com/piloterr/artsper-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=arabam-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=arabam-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=arabam-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=arabam-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Arabam is a trademark of its respective owner. This repository is not affiliated with or endorsed by Arabam. Examples are released under the MIT license.</sub>
