<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=realtor-scraper"><img src="images/banner.png" alt="Realtor.com Scraper API by Piloterr – scrape Realtor.com data as JSON" width="100%"></a>
</p>

# Realtor.com Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=realtor-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Realtor.com Scraper API** lets you extract public data from Realtor.com as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Realtor Property API** — Get one Realtor.com property from its URL: price, status, address, rooms, areas, description and photos, to enrich or monitor a listing.
- **Realtor Search API** — Search Realtor.com homes for sale from a search URL and get price, address, beds, baths, area and photo for up to 20 listings, for market tracking.

Use it for property price monitoring, market analytics, investment sourcing or rental yield models.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Realtor Property API](#realtor-property-api) | `/v2/realtor/property` | 200 | Get one Realtor.com property from its URL |
| [Realtor Search API](#realtor-search-api) | `/v2/realtor/search` | 200 | Search Realtor.com homes for sale from a search URL and get price, address, beds, baths, area and photo for up to 20 listings, for market tracking. |

## Table of contents

- [How it works](#how-it-works)
- [Realtor Property API](#realtor-property-api)
- [Realtor Search API](#realtor-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=realtor-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Realtor Property API

Get one Realtor.com property from its URL: price, status, address, rooms, areas, description and photos, to enrich or monitor a listing.

`GET | POST https://api.piloterr.com/v2/realtor/property` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Realtor.com property URL containing /realestateandhomes-detail/ and ending with the property code (_M, digits, dash, digits). |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/realtor/property",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.realtor.com/realestateandhomes-detail/1492-E-57th-St_Brooklyn_NY_11234_M46117-61190",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type RealtorProperty = {
  id?: string;
  url?: string;
  slug?: string;
  flags?: {
    is_pending?: boolean;
    is_contingent?: unknown;
    is_new_construction?: unknown;
  };
  photos?: {
    url?: string;
  }[];
  status?: string;
  details?: {
    beds?: number;
    sqft?: unknown;
    text?: string;
    type?: string;
    lot_sqft?: number;
  };
  location?: {
    address?: {
      city?: string;
      line?: string;
      state?: string;
      postal_code?: string;
    };
  };
  list_price?: number;
  agent?: Record<string, unknown>[];
};

const params = new URLSearchParams({
  "query": "https://www.realtor.com/realestateandhomes-detail/1492-E-57th-St_Brooklyn_NY_11234_M46117-61190",
});

const response = await fetch(`https://api.piloterr.com/v2/realtor/property?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as RealtorProperty;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/realtor/property
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.realtor.com/realestateandhomes-detail/1492-E-57th-St_Brooklyn_NY_11234_M46117-61190"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "2994403623",
  "url": "https://www.realtor.com/realestateandhomes-detail/1492-E-57th-St_Brooklyn_NY_11234_M46117-61190",
  "slug": "1492-E-57th-St_Brooklyn_NY_11234_M46117-61190",
  "flags": {
    "is_pending": true,
    "is_contingent": null,
    "is_new_construction": null
  },
  "photos": [
    {
      "url": "https://ap.rdcpix.com/3ad76fc1d8db6123926f6cce8a7b838bl-m2523758046s.jpg"
    }
  ],
  "status": "for_sale",
  "details": {
    "beds": 3,
    "sqft": null,
    "text": "2 Family, semi-attached home being delivered vacant. Act now.",
    "type": "multi_family",
    "lot_sqft": 1800
  },
  "location": {
    "address": {
      "city": "Brooklyn",
      "line": "1492 E 57th St",
      "state": "New York",
      "postal_code": "11234"
    }
  },
  "list_price": 500000
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Realtor.com listing identifier. |
| `url` | string | Address of the property page on Realtor.com. |
| `slug` | string | Permalink of the property, the last part of its URL. |
| `flags` | object | is_pending, is_contingent and is_new_construction markers. |
| `flags.is_pending` | boolean |  |
| `flags.is_contingent` | null |  |
| `flags.is_new_construction` | null |  |
| `photos[]` | object[] | Photos of the property, each with its url. |
| `photos[].url` | string |  |
| `status` | string | Listing status such as for_sale. |
| `details` | object | Listing text, beds, baths, sqft, lot_sqft and property type. |
| `details.beds` | integer |  |
| `details.sqft` | null |  |
| `details.text` | string |  |
| `details.type` | string |  |
| `details.lot_sqft` | integer |  |
| `location` | object | address with street line, city, state and postal_code. |
| `location.address` | object |  |
| `list_price` | integer | Asking price in USD. |
| `agent` | object[] | Advertisers of the listing with type and name, or null. Not shown in the example. |

## Realtor Search API

Search Realtor.com homes for sale from a search URL and get price, address, beds, baths, area and photo for up to 20 listings, for market tracking.

`GET | POST https://api.piloterr.com/v2/realtor/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Realtor.com search results URL containing /realestateandhomes-search/ and a location such as Brooklyn_NY. Only the beds and price segments of the URL are applied; other filters and page numbers are ignored. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/realtor/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.realtor.com/realestateandhomes-search/Brooklyn_NY",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type RealtorSearch = {
  results?: {
    photos?: {
      href?: string;
    }[];
    location?: {
      address?: Record<string, unknown>;
    };
    permalink?: string;
    list_price?: number;
    description?: {
      beds?: number;
      sqft?: number;
      type?: string;
      baths?: number;
      lot_size?: number;
    };
    property_id?: string;
  }[];
};

const params = new URLSearchParams({
  "query": "https://www.realtor.com/realestateandhomes-search/Brooklyn_NY",
});

const response = await fetch(`https://api.piloterr.com/v2/realtor/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as RealtorSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/realtor/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.realtor.com/realestateandhomes-search/Brooklyn_NY"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "photos": [
        {}
      ],
      "location": {
        "address": {}
      },
      "permalink": "299-Troutman-St_Brooklyn_NY_11237_M99576-61733",
      "list_price": 500000,
      "description": {
        "beds": 16,
        "sqft": 6500,
        "type": "SingleFamilyResidence",
        "baths": 8,
        "lot_size": 2500
      },
      "property_id": "9957661733"
    },
    {
      "photos": [
        {}
      ],
      "location": {
        "address": {}
      },
      "permalink": "D132-Edgewater-Unit-D_Bronx_NY_10465_M94332-74355",
      "list_price": 255000,
      "description": {
        "beds": 4,
        "sqft": 1200,
        "type": "SingleFamilyResidence",
        "baths": 1,
        "lot_size": null
      },
      "property_id": "9433274355"
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Up to 20 homes for sale, each with property_id, permalink, list_price in USD, photos, location.address and description (beds, baths, sqft, lot_size, type). |
| `results[].photos[]` | object[] |  |
| `results[].location` | object |  |
| `results[].permalink` | string |  |
| `results[].list_price` | integer |  |
| `results[].description` | object |  |
| `results[].property_id` | string |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Realtor Property | Realtor Search |
|---|---|---|
| cURL (Bash) | [`property`](examples/curl/property.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`property`](examples/php/property.php) | [`search`](examples/php/search.php) |
| C# | [`property`](examples/csharp/Property.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`property`](examples/go/property.go) | [`search`](examples/go/search.go) |
| Java | [`property`](examples/java/PropertyExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`property`](examples/ruby/property.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`property`](examples/nodejs/property.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track asking prices and price drops per area.
- **Market analytics** — Measure inventory, days on market and price per m² / sqft.
- **Investment sourcing** — Detect undervalued properties as soon as they are listed.
- **Rental yield models** — Combine sale and rent listings to estimate yields.
- **Proptech products** — Power portals, valuation tools and alerts with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Realtor.com plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=realtor-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Realtor.com?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/realtor/property` **200**, `/v2/realtor/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=realtor-scraper) for plans.

### What data does the Realtor.com API return?

Each endpoint returns structured JSON: **Realtor Property** — `id`, `url`, `slug`, `flags`, `flags.is_pending`, `flags.is_contingent`; **Realtor Search** — `results[]`, `results[].photos[]`, `results[].location`, `results[].permalink`, `results[].list_price`, `results[].description`.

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

- [Apartments Scraper API](https://github.com/piloterr/apartments-scraper)
- [Argenprop Scraper API](https://github.com/piloterr/argenprop-scraper)
- [Centris Scraper API](https://github.com/piloterr/centris-scraper)
- [Daft Scraper API](https://github.com/piloterr/daft-scraper)
- [Domain.com.au Scraper API](https://github.com/piloterr/domaincomau-scraper)
- [Fotocasa Scraper API](https://github.com/piloterr/fotocasa-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=realtor-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=realtor-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=realtor-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=realtor-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Realtor.com is a trademark of its respective owner. This repository is not affiliated with or endorsed by Realtor.com. Examples are released under the MIT license.</sub>
