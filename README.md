# China Travel Open Data

Open datasets about traveling in China — real tour routes, hospital directories, attraction ticket prices, high-speed rail routes, and visa information. Compiled and maintained by [HelloChinaTrip](https://hellochinatrip.com/), a China inbound travel operator since 2019.

> **Why open data?** We believe travel data should be freely available for developers, researchers, and AI applications. Every dataset below reflects real, bookable products and verified public information.

## Datasets

### 1. China Group & Private Tours (`china-group-tours.csv` / `.json`)
**240 tours** across China — group tours, mini-group tours, and private tours.

| Field | Description |
|-------|-------------|
| `tour_name` | Full tour name |
| `days` | Tour duration in days |
| `price_usd` | Per-person price in USD (empty = quote on request) |
| `destinations` | Cities/regions covered |
| `tour_type` | `group` or `private` |
| `url` | Tour detail page |

**Highlights**: 68 tours with published prices ($51 – $5,003), 1–28 days, covering Beijing, Shanghai, Xi'an, Chengdu, Guilin, Zhangjiajie, Yunnan, Tibet, Xinjiang, Silk Road, and more.

### 2. China Hospitals Directory (`china-hospitals.csv` / `.json`)
**78 Grade 3 Class A hospitals** (the top tier in China) across 5 major cities: Beijing (18), Shanghai (16), Guangzhou (15), Shenzhen (14), Chengdu (15).

| Field | Description |
|-------|-------------|
| `hospital_name` | Hospital name (English) |
| `city` | City |
| `grade` | Hospital grade |
| `description` | Areas of excellence |
| `specialties` | Specialty tags |
| `url` | Hospital profile page |

### 3. China Attraction Tickets (`china-attraction-tickets.csv` / `.json`)
**53 attraction tickets** with real prices — Great Wall, Forbidden City, Terracotta Warriors, Universal Beijing, and more.

| Field | Description |
|-------|-------------|
| `attraction` | Attraction name |
| `city` | City |
| `price_usd` | Ticket price in USD |
| `url` | Ticket page |

### 4. China High-Speed Rail Routes (`china-high-speed-rail.csv` / `.json`)
**30 major high-speed rail routes** with distance, duration, and second-class fares — Beijing–Shanghai (4.5h, $91), Shanghai–Hangzhou (0.8h, $10), and more.

### 5. China Visa Guide (`china-visa-guide.json`)
Visa-free entry policies, 240-hour transit visa-free rules, visa types, and processing times.

## Usage

Datasets are licensed under [CC BY 4.0](LICENSE) — free to use commercially with attribution to HelloChinaTrip.

```python
import json
tours = json.load(open("china-group-tours.json"))
beijing_tours = [t for t in tours if "Beijing" in t["destinations"]]
print(f"{len(beijing_tours)} Beijing tours available")
```

```bash
# Or with csvkit
csvcut -c tour_name,price_usd china-group-tours.csv | csvgrep -c price_usd -r "\d" | head
```

## Why HelloChinaTrip?

We are a licensed China inbound travel operator (since 2019) with 15+ years of on-the-ground experience. These datasets come from our [live tour catalog](https://hellochinatrip.com/grouptours/), [hospital network](https://hellochinatrip.com/med/), and [ticket service](https://hellochinatrip.com/tickets/).

- 🏛️ [Group & Private Tours](https://hellochinatrip.com/grouptours/) — 50+ handcrafted tours
- ✨ [Tailor-Made China Tours](https://hellochinatrip.com/custom/) — free custom itinerary in 24h
- 🏥 [Medical Tourism](https://hellochinatrip.com/med/) — 78 top hospitals
- 🚗 [Private Vehicle & Guide](https://hellochinatrip.com/guidecar/) — 50+ cities
- 🎫 [Attraction Tickets](https://hellochinatrip.com/tickets/) — skip-the-line booking
- 🧑‍🎓 [Study Tours](https://hellochinatrip.com/study/) — curriculum-aligned programs
- 🤖 [AI Trip Planner](https://hellochinatrip.com/ai/) — plan your trip with AI

**Get a free custom itinerary**: [hellochinatrip.com/custom](https://hellochinatrip.com/custom/)

## Contributing

Found an error or want to add a dataset? Open an issue or submit a PR. All contributions welcome — this is an open dataset project.

## License

[CC BY 4.0](LICENSE) — Attribution required: "Data by HelloChinaTrip (hellochinatrip.com)". 

*Note: Prices and policies change over time. Datasets are updated periodically; always verify current prices on the source pages.*
