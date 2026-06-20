[Florida Mqa Scraper](https://apify.com/parseforge/florida-mqa-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/wTxwbnRh8X878EoDysptDr1AzClsoPHSsuMaYGmWENw/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL2Jsb2IvYWQzNWNjYzEzZGRkMDY4YjlkNmNiYTMzZjMyMzk2MmUzOWFlZDViMi9iYW5uZXIuanBnP3Jhdz10cnVl.webp)

# 🩺 Florida MQA Health Care Provider License Scraper

> 🚀 🩺 **Search and verify Florida health care provider licenses.** Pull **1.4M+ FL health licensees** worth of data with **10 fields per record**. No API key, no manual data entry.

> 🕒 **Last updated:** 2026-05-05 · **📊 10 fields per record** · **🌍 Florida (US)** · **💵 from $0.005 per item (FREE tier)**

The **Florida MQA Health Care Provider License Scraper** Search and verify Florida Department of Health Medical Quality Assurance (MQA) health care provider licenses. Returns license number, profession, status, name, city, license original issue and expiration dates, address of record, and a direct verification URL per provider. The actor paginates automatically through every page of search results.

| 🎯 Target Audience | 💡 Primary Use Cases |
| --- | --- |
| Sales teams, compliance officers, researchers, journalists, real-estate analysts, healthcare ops | Healthcare credentialing, Healthcare lead generation, Workforce analytics, Compliance & risk |

---

## 📋 What the Florida MQA Health Care Provider License Scraper does

Highlights of every record returned:

- 🆔 **License identity.** license number, profession, name.
- ✅ **Status & dates.** license status, original issue date, expiration date.
- 📍 **Location.** city + address of record.
- 🔗 **Verification URL.** direct link to the official FL DOH license-verification page.
- 🔁 **Auto pagination.** walks every page of results until maxItems is reached.

> 💡 **Why it matters:** verified, structured data delivered in seconds beats hand-curated spreadsheets that go stale within days. Run this Actor on a schedule and your downstream pipeline always has fresh records.

---

## 🎬 Full Demo

*🚧 Coming soon: a 3-minute walkthrough showing how to go from sign-up to a downloaded Florida MQA Health Care Provider License Scraper dataset.*

---

## ⚙️ Input

| Input | Type | Default | Behavior |
| --- | --- | --- | --- |
| `lastName` | string | `"Smith"` | Provider last name (or partial). |
| `firstName` | string | `""` | First name (optional). |
| `city` | string | `""` | FL city (optional). |
| `fetchDetails` | boolean | `true` | Visit each verification page for additional date fields. |
| `maxItems` | integer | `10` | Records to return. Free: max 10. Paid: up to 1,000,000. |

**Example input:**

```
{
    "lastName": "Smith",
    "city": "Miami",
    "fetchDetails": true,
    "maxItems": 100
}
```

---

## 📊 Output

Each record contains **10 fields**. Download the dataset as CSV, Excel, JSON, or XML.

### 🧾 Top fields

- `licenseNumber`
- `name`
- `profession`
- `city`
- `licenseStatus`
- `originalIssueDate`
- `expirationDate`
- `verificationUrl`

---

## ✨ Why choose this Actor

- 🛠️ **No infrastructure** to maintain. The Apify cloud handles scheduling, retries, proxies, and storage.
- 🌍 **Verified source data.** Records come from authoritative public sources, not third-party aggregators.
- 🔁 **Repeatable runs.** Schedule monthly, weekly, or hourly to keep your pipeline always fresh.
- 📊 **Multiple export formats.** CSV, Excel, JSON, XML out of the box.
- 💵 **Pay only for what you use.** Pay-per-result-item pricing, free preview included.

---

## 💼 Business use cases

### 📋 Healthcare credentialing

Verify Florida-based providers against the official MQA registry as part of credentialing pipelines.

### 🤝 Healthcare lead generation

Build target lists of FL providers by profession, city, and active status for SaaS, supply, and pharma sales.

### 📊 Workforce analytics

Map FL health-workforce density by profession across counties and cities.

### 🔍 Compliance & risk

Cross-reference vendor and provider rosters against FL license status.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Filters | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ Florida MQA Health Care Provider License Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. [Create a free account](https://console.apify.com/sign-up?fpr=vmoqkp) on Apify (includes $5 in free credit).
2. Open the **Florida MQA Health Care Provider License Scraper** Actor page.
3. Fill out the input form and click **Start**.
4. Download your dataset in CSV, Excel, JSON, or XML.

---

## 🌟 Beyond business use cases

### 🎓 Research and academia

Health-services researchers can study FL provider distribution by ZIP, profession, or licensure age.

### 🎨 Personal and creative

Patients can verify any Florida-based provider's license status and history before booking.

### 🤝 Non-profit and civic

Patient-safety groups can monitor disciplinary patterns by profession or county.

### 🧪 Experimentation

Data scientists can use Florida MQA records as a clean entity-resolution benchmark for U.S. healthcare datasets.

---

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20%F0%9F%A9%BA%20Florida%20MQA%20Health%20Care%20Provider%20License%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20%F0%9F%A9%BA%20Florida%20MQA%20Health%20Care%20Provider%20License%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20%F0%9F%A9%BA%20Florida%20MQA%20Health%20Care%20Provider%20License%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20%F0%9F%A9%BA%20Florida%20MQA%20Health%20Care%20Provider%20License%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

---

## ❓ Frequently Asked Questions

### Where does the data come from?

From `mqa-internet.doh.state.fl.us`, the Florida Department of Health's official MQA Search Portal.

### Why is `fetchDetails` slower?

When enabled, the actor fetches the verification page for each licensee to capture the original issue and expiration dates. Disable for fast bulk listings without those extra fields.

### Can I search by license number?

The current input fields are name- and city-based. Use the verification URL to confirm a specific known license number.

### Are there national equivalents?

Each U.S. state maintains its own provider registry. This actor covers Florida only.

### How fresh is the data?

Records are scraped in real time. The Florida DOH updates the registry on every license action (issue, renewal, discipline).

---

## 🔌 Integrate with any app

Connect this Actor to your stack via the [Apify integrations](https://docs.apify.com/platform/integrations) catalog:

- 📊 **Make / Zapier / n8n**  -  trigger scrapes from any business workflow.
- 💬 **Slack / Discord**  -  get a notification when a run finishes.
- 📁 **Google Drive / Google Sheets**  -  push the dataset directly into a spreadsheet.
- 📨 **Gmail / Mailchimp / HubSpot**  -  automate outreach with the scraped leads.
- 🔌 **Apify CLI / SDK**  -  programmatic control from Python, Node.js, or any HTTP client.
- ⚡ **Webhooks**  -  POST run results to any endpoint when complete.

---

## 🔗 Recommended Actors

- 🔧 [**NPI/NPPES Healthcare Provider**](https://apify.com/parseforge/npi-nppes-scraper)
- 🔧 [**Healthgrades Scraper**](https://apify.com/parseforge/healthgrades-scraper)
- 🔧 [**CMS Nursing Home Ratings**](https://apify.com/parseforge/cms-nursing-home-ratings-scraper)
- 🔧 [**Vitals Scraper**](https://apify.com/parseforge/vitals-scraper)
- 🔧 [**ClinicalTrials.gov**](https://apify.com/parseforge/clinicaltrials-gov-scraper)

---

> **Disclaimer:** This Actor scrapes only publicly accessible data. We do not collect personal information beyond what is voluntarily published by the source. Do not use the data for unauthorized contact, spam, or any purpose violating applicable laws or the source site's Terms of Service. Respect [GDPR](https://gdpr.eu/), [CCPA](https://oag.ca.gov/privacy/ccpa), and applicable consumer-protection laws. ParseForge is not affiliated with any source site.

---

**🆘 Need Help?** [**Open our contact form**](https://tally.so/r/BzdKgA) to request a new scraper, propose a custom data project, or report an issue.