[Gelbeseiten De Scraper](https://apify.com/fatihtahta/gelbeseiten-de-scraper?fpr=data)

# GelbeSeiten.de Scraper | German Business Leads on Demand

**Slug:** `gelbeseiten-de-scraper`

**Price:** See Apify Store listing for current pricing.

Turn any **GelbeSeiten.de** results page into a ready-to-use dataset of German businesses. Feed the actor a search URL—such as “Ärzte in Berlin” or “Autowerkstatt Hamburg”—and receive clean profiles with contacts, locations, and ratings that plug straight into your CRM, research stack, or analytics workflow.

---

## 💡 Why Scrape GelbeSeiten.de?

Germany’s flagship directory is packed with verified local listings. Scraping it unlocks:

- **Sales & Outreach** – Build laser-focused lead lists, complete with phone numbers, websites, and inquiry links.
- **Territory Planning** – Map coverage by city, district, or postal code to spot gaps and opportunities.
- **Competitive Benchmarking** – Track who dominates key categories, their ratings, and promotional badges.
- **Store & Partner Discovery** – Aggregate branch info or find service partners aligned with your brand.

---

## 🚀 Highlights

- **Rich business cards** – Names, categories, badges, descriptions, and profile URLs for every result.
- **Contact-ready details** – Phone numbers, call links, websites, and email inquiry pages when shown.
- **Location clarity** – Structured street addresses, postal codes, districts, map links, and distance hints.
- **Open-status snapshots** – Quick “open now” cues and schedule snippets directly from the listing card.
- **Review signals** – Average rating, total review count, and labels to prioritize prospects with social proof.
- **Full pagination** – Automatically follows the “Load more” flow until your `maxResults` limit is reached.

---

## 📊 Data You Receive

Each saved item can contain:

### Identity & Source

- `name`
- `detailUrl`
- `sourceUrl`
- `participantId`, `listingId`, `realId`, `classes[]`

### Categories & Messaging

- `primaryCategory`
- `categories[]`
- `badges[]`
- `description`

### Location & Directions

- `address.streetAddress`
- `address.postalCode`
- `address.city`
- `address.district`
- `address.locality`
- `address.distance`
- `address.mapUrl`

### Availability & Reputation

- `openingHours.status`
- `openingHours.details`
- `ratings.average`
- `ratings.total`
- `ratings.label`
- `ratings.totalLabel`

### Contact Touchpoints

- `contacts.phones[]`
- `contacts.phoneUrls[]`
- `contacts.phoneDetailPages[]`
- `contacts.emailUrl`
- `contacts.website`

### Media Preview

- `media.image`
- `media.srcset[]`
- `media.alt`

Export your dataset in JSON, CSV, Excel, or connect it directly to your workflows via the Apify API.

---

## 🧪 Example Input

```
{
  "targetUrl": "https://www.gelbeseiten.de/s/steuerberater/muenchen",
  "maxResults": 250
}
```

---

## 📦 Example Output Item

```
{
  "name": "Muster & Partner Steuerberatung",
  "primaryCategory": "Steuerberater",
  "detailUrl": "https://www.gelbeseiten.de/gsbiz/1234567890",
  "address": {
    "streetAddress": "Maximilianstraße 12",
    "postalCode": "80539",
    "city": "München",
    "distance": {
      "text": "0,5 km"
    },
    "mapUrl": "https://www.gelbeseiten.de/route/muster-partner"
  },
  "contacts": {
    "phones": ["089 123456"],
    "website": "https://www.muster-steuerberater.de"
  },
  "ratings": {
    "average": 4.7,
    "total": 23
  },
  "openingHours": {
    "status": "Jetzt geöffnet"
  },
  "sourceUrl": "https://www.gelbeseiten.de/s/steuerberater/muenchen"
}
```

---

## 📥 Input Fields

- `targetUrl` *(string, required)* – Any GelbeSeiten search or category URL (e.g., `https://www.gelbeseiten.de/s/friseur/berlin`).
- `maxResults` *(number, optional; default `50000`)* – Maximum listings to capture (1–1,000,000).

> Tip: Start with a smaller `maxResults` to validate your filter before scaling up.

---

## 🛠️ How to Run

1. Open **GelbeSeiten.de Scraper** in Apify and click **Try actor**.
2. Paste your target URL and adjust `maxResults` if needed.
3. Hit **Start** and let the run finish.
4. Download the dataset from **Storage → Dataset** or pull it through the Apify API.

---

## 💼 Ideal For

- Sales teams enriching outbound call lists.
- Agencies mapping service providers in German cities.
- Market analysts comparing local ratings and presence.
- Operations teams consolidating branch directories.

---

## ⚖️ Responsible Use

The actor collects publicly accessible business information from GelbeSeiten.de. Ensure your use complies with applicable laws (GDPR/CCPA, etc.), GelbeSeiten terms, and best practices for respectful outreach.

---

## ❓ Need Help?

Questions or custom data needs? Reach out through the actor’s **Issues** tab in Apify—support typically replies within one business day.

Viel Erfolg!