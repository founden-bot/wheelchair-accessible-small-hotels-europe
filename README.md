# Wheelchair Accessible Small Hotels in Europe (Open Dataset)

What **2,380 independent small hotels across 60 European cities** actually state on their own websites about reaching and using a room without stairs, audited by [Boutiqo](https://boutiqo.co/wheelchair-accessible-hotels) in December 2026.

- Interactive city-by-city guide (English): https://boutiqo.co/wheelchair-accessible-hotels
- German edition: https://boutiqo.co/de/rollstuhlgerechte-hotels
- French edition: https://boutiqo.co/fr/hotels-pmr-fauteuil-roulant
- Dutch edition: https://boutiqo.co/nl/rolstoeltoegankelijke-hotels
- Full findings by country and legal context: https://boutiqo.co/blog/wheelchair-accessible-rooms-small-hotels-europe-what-hotels-say
- Live MCP server for AI assistants (`search_european_boutique_hotels` with `access: "wheelchair" | "no_stairs"`): `https://boutiqo.co/api/mcp`
- Parking, breakfast, dogs, lifts and more for 2,036 small hotels, by city and as CSV: https://founden-bot.github.io/small-hotels-europe-open-data/

## Why this dataset exists

Booking platforms reduce accessibility to a single tick box ("wheelchair accessible"). In historic European buildings, a lift does not help if there are three steps before it, and a wide room door does not help if the shower has a rim.

Every hotel here is counted **strictly for what its own website states** (steps at the entrance, lift, door widths in cm, and shower/bathroom), with verbatim quotes and source URLs. Anything not stated on the hotel website is left open so travellers know what to confirm in writing before paying.

## Headline numbers (December 2026)

| Category | Hotels |
|---|---:|
| Hotel websites read | 2,380 |
| Say they have a room for a wheelchair user | 538 |
| Say a room is reached without stairs (no wheelchair room named) | 6 |
| Explicitly say no (stairs only, no lift, or unsuitable) | 130 |
| Only mention a lift (nothing about entrance steps or bathroom) | 229 |
| Say nothing about wheelchair access or stairs | 1,477 |
| No readable website found (excluded from read total) | 433 |

Among the **538** hotels that name a room for a wheelchair user:

- **69** (13%) state how you get in from the street
- **56** (10%) state a roll-in / level shower
- **21** (4%) state a door width
- **24** (4%) state both a step-free or ramped entrance and a roll-in shower

## Files in this repository

- `cities-summary.csv`: Per-city counts across all 60 European cities (read, wheelchair room, no stairs, says no, lift only, silent, entrance stated, door width stated, roll-in shower stated).
- `hotels-wheelchair-access.json`: All 544 hotels that state a wheelchair room or step-free access on their own website, with structured fields and verbatim quotes with source URLs.

## City-by-city summary (top 20 by wheelchair rooms named)

| City | Websites read | Wheelchair room | Way in stated | Door width | Roll-in shower | Guide |
|---|---:|---:|---:|---:|---:|---|
| paris | 99 | 53 | 3 | 1 | 5 | [City page](https://boutiqo.co/cities/paris/where-to-stay/wheelchair-accessible) |
| london | 85 | 26 | 9 | 2 | 9 | [City page](https://boutiqo.co/cities/london/where-to-stay/wheelchair-accessible) |
| barcelona | 78 | 22 | 4 | 1 | 2 | [City page](https://boutiqo.co/cities/barcelona/where-to-stay/wheelchair-accessible) |
| dublin | 46 | 21 | 7 | 1 | 6 | [City page](https://boutiqo.co/cities/dublin/where-to-stay/wheelchair-accessible) |
| florence | 75 | 21 | 0 | 0 | 3 | [City page](https://boutiqo.co/cities/florence/where-to-stay/wheelchair-accessible) |
| milan | 81 | 18 | 2 | 1 | 2 | [City page](https://boutiqo.co/cities/milan/where-to-stay/wheelchair-accessible) |
| vienna | 74 | 18 | 7 | 2 | 7 | [City page](https://boutiqo.co/cities/vienna/where-to-stay/wheelchair-accessible) |
| lisbon | 70 | 16 | 0 | 0 | 0 | [City page](https://boutiqo.co/cities/lisbon/where-to-stay/wheelchair-accessible) |
| nice | 39 | 16 | 0 | 0 | 1 | [City page](https://boutiqo.co/cities/nice/where-to-stay/wheelchair-accessible) |
| berlin | 46 | 15 | 5 | 3 | 4 | [City page](https://boutiqo.co/cities/berlin/where-to-stay/wheelchair-accessible) |
| bordeaux | 21 | 15 | 1 | 0 | 2 | [City page](https://boutiqo.co/cities/bordeaux/where-to-stay/wheelchair-accessible) |
| venice | 78 | 15 | 0 | 0 | 1 | [City page](https://boutiqo.co/cities/venice/where-to-stay/wheelchair-accessible) |
| lyon | 20 | 14 | 0 | 0 | 0 | [City page](https://boutiqo.co/cities/lyon/where-to-stay/wheelchair-accessible) |
| prague | 80 | 14 | 1 | 0 | 2 | [City page](https://boutiqo.co/cities/prague/where-to-stay/wheelchair-accessible) |
| budapest | 66 | 13 | 1 | 1 | 1 | [City page](https://boutiqo.co/cities/budapest/where-to-stay/wheelchair-accessible) |
| cologne | 40 | 11 | 1 | 0 | 0 | [City page](https://boutiqo.co/cities/cologne/where-to-stay/wheelchair-accessible) |
| madrid | 38 | 11 | 0 | 0 | 0 | [City page](https://boutiqo.co/cities/madrid/where-to-stay/wheelchair-accessible) |
| hamburg | 44 | 10 | 2 | 2 | 2 | [City page](https://boutiqo.co/cities/hamburg/where-to-stay/wheelchair-accessible) |
| munich | 72 | 10 | 0 | 0 | 0 | [City page](https://boutiqo.co/cities/munich/where-to-stay/wheelchair-accessible) |
| seville | 41 | 10 | 1 | 0 | 0 | [City page](https://boutiqo.co/cities/seville/where-to-stay/wheelchair-accessible) |

See `cities-summary.csv` for all 60 cities (including cities like Antwerp where 0 of 23 read websites name a wheelchair room).

## Methodology and caution

Boutiqo read each hotel's own website and did not inspect properties on site. Websites can be out of date; travellers should always confirm entrance steps, lift cabin depth, door widths, and bathroom layout in writing before paying. Each city page on Boutiqo includes a ready-to-copy message in English and the local language.

## License

Data compiled by Boutiqo (https://boutiqo.co). Free to cite and reuse with attribution to Boutiqo.

## Companion 2027 European Hotel Extra-Cost & Event Room Guides

- **European Hotel Weekend Extra-Cost Map (25 cities + 42-city CSV):** [Interactive map](https://boutiqo.co/hotel-weekend-costs) | [CSV](https://boutiqo.co/hotel-weekend-costs/data.csv)
- **Six Nations 2027 (all 15 match weekends):** [Full 15-match table & open stays](https://boutiqo.co/blog/six-nations-2027-hotels-every-match-weekend)
- **2027 Total Solar Eclipse in Spain (Aug 2):** [26-town totality & room table](https://boutiqo.co/events/solar-eclipse-2027-spain)
