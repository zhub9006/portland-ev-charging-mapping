# Portland EV Charging Station Data & Sustainable Commute Analysis

Open-source green transportation mapping: EV charging stations, bike/walk commute analysis, and sustainable transit data for the Portland ↔ Beaverton corridor.

## 📍 Location

| Detail | Value |
|---|---|
| **Home (EV Charging Area)** | Downtown Portland, OR (45.5159, -122.6822) |
| **Workplace** | Beaverton, OR (45.4872, -122.8038) |
| **Distance** | ~12.8 km (8 miles) |
| **Primary Route** | Sunset Highway (US-26) / Beaverton-Tigard Freeway |
| **Alternative Modes** | EV, Bike, Bus/Transit |

## ⚡ EV Charging Stations

### Near Downtown Portland (within 5 km — 27 stations)

| Station | Operator | Connector | Power | Access | Distance |
|---------|----------|-----------|-------|--------|----------|
| Tesla Supercharger | Tesla | NACS | 250 kW DC Fast | Customers | ~317 m |
| Multi-Protocol | Unknown | J-1772 + CCS + CHAdeMO | DC Fast+ | Public | ~644 m |
| Blink | Blink | J-1772 | 7.2 kW (L2) | Public | ~565 m |
| Blink | Blink | J-1772 | L2 | Public | ~624 m |
| Blink | Blink | J-1772 | L2 | Public | ~735 m |
| ChargePoint | ChargePoint | J-1772 | L2 | Public | ~682 m |
| Blink (SE Powell) | Blink | J-1772 | L2 | Public | ~1,600 m |
| EVgo | EVgo | CCS + CHAdeMO | 480V DC Fast | Public (24/7) | ~2.25 km |
| Electronify America | EA | CCS + CHAdeMO | 150/50 kW DC Fast | Public (24/7) | ~4.53 km |
| Tesla Supercharger (NE Weidler) | Tesla | NACS | 250 kW DC Fast | Public (24/7) | ~4.1 km |
| Tesla Supercharger (SW Beaverton Hwy) | Tesla | NACS | 325 kW DC Fast | Public (24/7) | ~4.56 km |

## 🚲 Commute Mode Analysis

| Mode | Duration | Feasibility | CO₂ per Commute | Notes |
|------|----------|-------------|-----------------|-------|
| **EV** | 15-20 min | ✅ Practical | ~0.6 kg | Daily charge at home or work sufficient (~4 kWh) |
| **Transit** | 35-50 min | ✅ Practical | ~0.9 kg | Blue Line Metro + local bus/short walk |
| **Bike** | 25-40 min | ⚠️ Borderline | 0 kg | Sunset Hwy is a barrier; needs protected bike lanes |
| **Walk** | 2.5-3 hrs | ❌ Unfeasible | 0 kg | Highway corridor with no pedestrian infrastructure |
| **Gas Car** | 15-20 min | — | ~2.6 kg | Baseline comparison |

## 🛤️ EV Route

SW Broadway → SW Madison → Sunset Highway (US-26 West) → Beaverton-Tigard Freeway → SW Beaverton Hillsdale Highway → SW Farmington Road → SW Hall Blvd → Beaverton workplace

## 💡 Sustainability Recommendations

1. **New EV commuters:** Daily charging is trivial with existing L2 infrastructure at both endpoints
2. **Multi-EV households:** DC Fast stations on both sides mean any EV brand can complete the commute
3. **Bike/walk advocates:** Sunset Highway is the real barrier. Supporting protected bike lanes and the SW Corridor Greenway would make cycling a real option
4. **Policymakers:** Adding DC Fast chargers at transit terminals would support EV-transit hybrid commuting

## 📄 Data Files

| File | Description |
|---|---|
| `stations-portland.json` | Structured JSON data (6 key stations) |
| `stations-portland-detailed.csv` | Detailed CSV export with all fields |
| `stations-corridor.geojson` | GeoJSON for GIS mapping tools |
| `commute-analysis.md` | Full sustainability analysis |

## 🔌 OCM-Compatible Data Format

```json
{
  "CountryCode": "US",
  "DataProviders": [{"ID": 1, "Title": "OpenStreetMap"}],
  "UsageTypes": [{"ID": 5, "Title": "Public"}],
  "StatusTypes": [{"ID": 50, "Title": "Operational"}],
  "PowerTypes": [
    {"ID": 10, "Title": "AC (J-1772) / Level 2"},
    {"ID": 20, "Title": "DC Fast"},
    {"ID": 30, "Title": "Tesla (NACS)"}
  ]
}
```

## 📜 License

Data is contributed under Open Database License (ODbL). Please attribute OSM contributors if redistributing.

## 🔗 Related Projects

- [Open Charge Map](https://openchargemap.org) — Global EV charging station registry
- [EVMap](https://github.com/ev-map/EVMap) — Android EV charging station finder (268⭐)
- [Open Charge Map app](https://github.com/openchargemap/ocm-app) — OCM web & mobile app
