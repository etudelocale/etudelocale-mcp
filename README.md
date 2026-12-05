# Étude Locale MCP server

Public, free and read only MCP server with data on local shops in metropolitan France. It gives AI assistants such as ChatGPT, Claude and Vibe by Mistral the catchment area of an address, a side by side comparison of several addresses, the number of businesses in a city, the sale prices of businesses and the list of covered trades, from French public data (Insee, IGN, BODACC).

- Server URL `https://etudelocale.fr/mcp`, Streamable HTTP, no authentication, no account
- Official MCP Registry entry `fr.etudelocale/etudelocale`
- Listed in the [Claude connectors directory](https://claude.ai/directory/connectors/etude-locale)
- Documentation in French on [etudelocale.fr/assistants-ia](https://etudelocale.fr/assistants-ia/)

## Add it to your assistant

### Claude

Étude Locale is listed in the [Claude connectors directory](https://claude.ai/directory/connectors/etude-locale). It can also be added by hand as a custom connector with the URL `https://etudelocale.fr/mcp`.

With Claude Code

```
claude mcp add --transport http etudelocale https://etudelocale.fr/mcp
```

### ChatGPT

1. Open the Plugins page, then Add.
2. Choose to add a custom MCP server.
3. Name it Étude Locale, paste `https://etudelocale.fr/mcp` and choose no authentication.
4. In a conversation, pick Étude Locale from the + menu, then ask your question.

### Vibe by Mistral

Open the Connectors page, add a connector and choose the Custom MCP Connector tab. Give it a name without spaces, such as `etudelocale`, and paste the server URL. Vibe detects that no authentication is needed.

### Visual Studio Code and other MCP clients

```json
{
  "servers": {
    "etudelocale": {
      "type": "http",
      "url": "https://etudelocale.fr/mcp"
    }
  }
}
```

For clients that use the `mcpServers` format

```json
{
  "mcpServers": {
    "etudelocale": {
      "type": "streamable-http",
      "url": "https://etudelocale.fr/mcp"
    }
  }
}
```

## Tools

| Tool | What it returns | Arguments |
|---|---|---|
| `apercu_adresse` | Areas reachable in 5, 10 or 15 minutes on foot (street by street on the IGN network) and by car (IGN isochrone service), competing businesses of the chosen trade (Insee Sirene), residents, households and median standard of living (Insee 200 m grid), openings and closures over twelve months, comparison with the municipality and a link to the map | `adresse` (number, street and municipality or postcode), `metier`, `minutes` (5, 10 or 15, default 10) |
| `comparer_adresses` | The same figures for two to four addresses side by side, with residents per competitor and a ranking of competition on foot, plus a link to each map | `adresses` (2 to 4 addresses), `metier`, `minutes` (5, 10 or 15, default 10) |
| `chiffres_ville` | For the 100 largest cities, active businesses of a trade, density per 10,000 residents compared with similar cities and with France, openings and closures, age of businesses and rank | `metier`, `ville` |
| `prix_fonds_de_commerce` | Median sale price, quartiles, number of sales and price brackets of businesses over five years from the BODACC, by department and for France, with sales by court appointed liquidators shown apart | `metier`, `departement` (optional) |
| `carte_isochrone` | Areas reachable from an address in 1 to 60 minutes on foot (street by street, IGN BD TOPO), by bike (OpenStreetMap ways, slopes included), by public transport (official timetables, a Tuesday outside school holidays) and by car (IGN isochrone service), with residents, households, standard of living, area and farthest point of each, plus a link to the same map on etudelocale.fr. No trade, no competitors | `adresse`, `modes` (`pied`, `velo`, `transports`, `voiture`, default `pied`), `minutes` (1 to 60, up to four, default 10), `sens` (`depart` or `arrivee`, optional), `heure` (public transport departure, optional) |
| `activites_couvertes` | The covered trades with their identifier, scope (NAF code) and number of active businesses in France, and the trade that matches an everyday word such as pizzeria or barber | `recherche` (optional) |

All tools are read only, answer in French and cite their sources and dates.

Trades (`metier`) are `boulangerie`, `restaurant`, `restauration-rapide`, `salon-de-coiffure`, `institut-de-beaute`, `bar`, `garage-automobile`, `epicerie`, `salle-de-sport` and `boucherie`.

## Example prompts

- I want to open a bakery at 12 rue Saint-Aubin in Angers. What does the 10 minute catchment area look like?
- How many hair salons are there in Lyon?
- What is the usual sale price of a restaurant business in the Rhône?
- For a bakery, is 12 rue Saint-Aubin in Angers or 20 rue de la République in Lyon the less crowded spot?
- Which trade covers a pizzeria?
- How many people live within 20 minutes by bike of 12 rue Saint-Aubin in Angers?

## Data sources

- Insee, Base Sirene and the geolocation of Sirene establishments
- Insee, Filosofi gridded data in 200 metre squares
- IGN, BD TOPO road network (walking areas, street by street) and BD ALTI elevation (bike slopes)
- IGN Géoplateforme, isochrone and geocoding services
- OpenStreetMap ways open to bicycles, © OpenStreetMap contributors (ODbL)
- Public transport timetables published by the networks on transport.data.gouv.fr
- BODACC, published sales of businesses

These public datasets are published under the Licence Ouverte 2.0 (Etalab), except OpenStreetMap data (ODbL) and some timetables (ODbL or Licence Mobilités).

## Limits

- Metropolitan France only.
- City figures cover the 100 largest cities. Elsewhere, use the catchment area of an address.
- Competitors are counted, never named, and no contact details are returned.
- When an address is ambiguous or outside metropolitan France, the server lists the possible addresses or declines instead of guessing.
- Address lookups and isochrone maps are limited per IP address and per day.

## Privacy

Each call is recorded for thirteen months (tool, client, trade, municipality, success and duration), without IP address or user data. See the [privacy policy](https://etudelocale.fr/confidentialite/).

## Support

contact@etudelocale.fr or [etudelocale.fr/contact](https://etudelocale.fr/contact/)

## En français

Étude Locale propose un serveur MCP public et gratuit, à l'adresse https://etudelocale.fr/mcp. Il donne aux assistants conversationnels la zone de chalandise d'une adresse, la comparaison de plusieurs adresses, le nombre de commerces d'une ville, le prix des fonds de commerce et la liste des activités couvertes, d'après les données publiques de l'Insee, de l'IGN et du BODACC. Le mode d'emploi détaillé se trouve sur [etudelocale.fr/assistants-ia](https://etudelocale.fr/assistants-ia/).

---

This repository documents the public server. The server runs on etudelocale.fr and its source code is not published.
