<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/hero-dark.webp">
  <img src="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/hero-light.webp" alt="marktplaats-mcp: een AI-assistent die tweedehands spullen op Marktplaats en 2dehands bekijkt" width="820">
</picture>

# MCP-server voor Marktplaats & 2dehands

**Laat je AI-assistent zoeken, opletten en bieden op Marktplaats.nl en 2dehands.be.**

Vind advertenties, check verkopers, zie wat een eerlijke prijs is en mis geen nieuwe advertentie.<br>
Werkt in Claude, ChatGPT, Cursor en elke andere MCP-client. Met je eigen account ook berichten en biedingen. Geen API-key.

[![PyPI](https://img.shields.io/pypi/v/marktplaats-mcp?color=FF8800)](https://pypi.org/project/marktplaats-mcp/)
[![Downloads](https://img.shields.io/pypi/dm/marktplaats-mcp?color=2E3A4F)](https://pypi.org/project/marktplaats-mcp/)
[![CI](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/ci.yml)
[![Live API canary](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/e2e.yml/badge.svg)](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/e2e.yml)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-2E3A4F)](https://registry.modelcontextprotocol.io/v0/servers?search=marktplaats)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Installeer_in_Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/install-mcp?name=marktplaats&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyJtYXJrdHBsYWF0cy1tY3AiXX0=)
[![Install in VS Code](https://custom-icon-badges.demolab.com/badge/Installeer_in_VS_Code-007ACC?style=for-the-badge&logo=vsc&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=marktplaats&config=%7B%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22marktplaats-mcp%22%5D%7D)
[![Install in LM Studio](https://img.shields.io/badge/Installeer_in_LM_Studio-4F46E5?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=marktplaats&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyJtYXJrdHBsYWF0cy1tY3AiXX0%3D)
[![Claude Code](https://img.shields.io/badge/Toevoegen_aan_Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](#installeren)

**[Installeren](#installeren)** · [Probeer eens](#probeer-eens) · [Tools](#tools) · [Je account](#je-eigen-account-gebruiken) · [Veiligheid](#veiligheid) · [FAQ](#faq)

[English](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/README.md) · **Nederlands** · [Français](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/README.fr.md)

</div>

## Installeren

Je kunt hem op twee manieren draaien. Kies wat je client ondersteunt.

| | **Gehost:** plak een URL | **Lokaal:** `uvx marktplaats-mcp` |
|---|---|---|
| Installatie | Niets te installeren | Eén commando, met [uv](https://docs.astral.sh/uv/getting-started/installation/) |
| Tools | Zoeken, advertentiedetails, verkoperscheck, prijzen, nieuwe advertenties | Dat allemaal, plus je berichten, favorieten, biedingen en advertenties |
| Clients | claude.ai, ChatGPT, Le Chat, Perplexity, Gemini-app | Claude Code, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI en meer |

Gehoste URL: `https://marktplaats-mcp.jaspnerd.dev/mcp`

Voor een lokale installatie heb je eerst uv nodig: `brew install uv` op macOS, `winget install --id=astral-sh.uv -e` op Windows, of de [installer van één regel](https://docs.astral.sh/uv/getting-started/installation/).

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --scope user marktplaats -- uvx marktplaats-mcp
```

Controleer met `claude mcp list`. De eerste start kan een minuut duren terwijl `uvx` het pakket downloadt.

</details>

<details>
<summary><b>claude.ai en Claude Desktop</b></summary>

**Gehost (alle abonnementen, ook Free en mobiel):** open **Settings → Connectors → Add custom connector**, noem hem *Marktplaats* en plak `https://marktplaats-mcp.jaspnerd.dev/mcp`. Inloggen is niet nodig.

**Lokaal, met je eigen account (Claude Desktop):** open **Settings → Developer → Edit Config**, voeg de server toe aan `claude_desktop_config.json`, en sluit Claude helemaal af en open hem opnieuw:

```json
{
  "mcpServers": {
    "marktplaats": { "command": "uvx", "args": ["marktplaats-mcp"] }
  }
}
```

Kan Claude `uvx` niet vinden, gebruik dan het volledige pad (`which uvx`).

</details>

<details>
<summary><b>ChatGPT</b></summary>

ChatGPT werkt alleen met gehoste servers (Plus, Pro, Business, Enterprise en Edu).

1. **Settings → Security and login**: zet **Developer mode** aan.
2. Klik op [chatgpt.com/plugins](https://chatgpt.com/plugins) op **+**, plak `https://marktplaats-mcp.jaspnerd.dev/mcp`, kies **No authentication** en klik op **Create**.
3. Klik in een nieuwe chat op **+ → Developer mode** en vink *Marktplaats* aan.

</details>

<details>
<summary><b>Cursor</b></summary>

Klik op **[Install in Cursor](https://cursor.com/install-mcp?name=marktplaats&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyJtYXJrdHBsYWF0cy1tY3AiXX0=)**, of zet dit in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "marktplaats": { "command": "uvx", "args": ["marktplaats-mcp"] }
  }
}
```

</details>

<details>
<summary><b>VS Code en GitHub Copilot</b></summary>

Klik op **[Install in VS Code](https://vscode.dev/redirect/mcp/install?name=marktplaats&config=%7B%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22marktplaats-mcp%22%5D%7D)** (of [Insiders](https://insiders.vscode.dev/redirect/mcp/install?name=marktplaats&config=%7B%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22marktplaats-mcp%22%5D%7D)), of voer uit:

```bash
code --add-mcp '{"name":"marktplaats","command":"uvx","args":["marktplaats-mcp"]}'
```

Gebruik de tools daarna in Copilot Chat in **Agent**-modus.

</details>

<details>
<summary><b>Codex</b> (CLI, IDE-extensie en de ChatGPT-desktopapp)</summary>

```bash
codex mcp add marktplaats -- uvx marktplaats-mcp
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

```bash
gemini mcp add -s user marktplaats uvx marktplaats-mcp
```

</details>

<details>
<summary><b>Elke andere client</b></summary>

De meeste clients gebruiken de standaardconfig:

```json
{
  "mcpServers": {
    "marktplaats": { "command": "uvx", "args": ["marktplaats-mcp"] }
  }
}
```

Clients die een remote server accepteren kunnen in plaats daarvan `https://marktplaats-mcp.jaspnerd.dev/mcp` gebruiken.

</details>

Stap-voor-stap uitleg voor 40 clients (Windsurf, Cline, JetBrains, Zed, opencode, Goose, Le Chat, Perplexity en meer), met de configpaden per besturingssysteem en oplossingen voor veelvoorkomende problemen: **[docs/clients.nl.md](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/clients.nl.md)**.

## Probeer eens

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/demo-dark.webp">
    <img src="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/demo-light.webp" alt="Voorbeeld: een AI-assistent zoekt op Marktplaats naar een racefiets, checkt de verkopers en vergelijkt prijzen" width="720">
  </picture>
  <br><sub>Een voorbeeldgesprek.</sub>
</p>

| Jij vraagt | Je assistent |
|---|---|
| *"Zoek een racefiets onder de €500 binnen 25 km van 1011 AB, framemaat 57-61 cm"* | zoekt met het framemaatfilter en een afstand vanaf je postcode |
| *"Is €450 een eerlijke prijs voor een iPhone 15 128 GB in goede staat?"* | vergelijkt de mediaan, de kwartielen en de goedkoopste vraagprijzen |
| *"Zoek een tweedehands Golf, 2018-2022, minder dan 100.000 km, benzine, van een particulier"* | zoekt de autofilters op en zoekt daarmee |
| *"Is deze verkoper te vertrouwen? Wat biedt hij nog meer aan?"* | checkt verificaties, reviews en de andere advertenties van de verkoper |
| *"Laat het me weten als er nieuwe bakfietsen bij Antwerpen verschijnen"* | kijkt op 2dehands naar advertenties die sinds de vorige check zijn geplaatst |
| *"Vraag de verkoper of het nog beschikbaar is en bied €120"* | laat het bericht eerst zien en verstuurt het pas als jij bevestigt |

## Tools

**Zonder account** (ook op de gehoste server):

| Tool | Wat het doet |
|---|---|
| `search_listings` | Zoeken op trefwoord, categorie, merk, maat en andere categoriefilters, prijs, staat, levering, afstand vanaf een postcode en leeftijd van de advertentie |
| `get_listing_details` | De volledige advertentie: beschrijving, kenmerken, status, weergaven, biedingen en minimumbod, verzending, foto's, reactiesnelheid van de verkoper. Werkt ook met een geplakte URL |
| `get_seller_profile` | Vertrouwenssignalen: geverifieerde bankrekening, identiteit en telefoon, zakelijke status, reviews |
| `list_seller_listings` | Alles wat één verkoper aanbiedt, om handelaren en dubbele advertenties te herkennen |
| `analyze_prices` | Mediaan, kwartielen, laagste en hoogste vraagprijs voor een zoekopdracht, plus de goedkoopste treffers |
| `check_new_listings` | Alleen de advertenties die sinds je vorige check zijn geplaatst, nieuwste eerst; slaat er nooit een over |
| `list_categories`, `list_category_filters` | De categorieboom, en de filters van elke categorie met hun geldige waarden |

**Met je eigen account** (lokale server, na [`marktplaats-mcp login`](#je-eigen-account-gebruiken)):

| Tool | Wat het doet |
|---|---|
| `get_my_account` | Sessiecheck, ongelezen berichten en meldingen |
| `list_conversations`, `get_conversation` | Je inbox en volledige gesprekken |
| `list_my_listings`, `list_favorites`, `list_my_bids`, `list_saved_searches` | Je advertenties met weergaven en biedingen, je favorieten, biedingen en opgeslagen zoekopdrachten |
| `send_message`, `contact_seller` ✋ | Reageren in een gesprek, of een verkoper een vraag stellen of een bod doen |
| `place_bid` ✋ | Een bod plaatsen (bindend op Marktplaats); weigert biedingen onder het minimum |
| `set_favorite`, `extend_my_listing` | Een advertentie bewaren of verwijderen uit je favorieten; een van je advertenties verlengen |

✋ Laat eerst een voorbeeld zien en doet pas iets nadat jij bevestigt. Elke tool werkt op 2dehands met `site="2dehands"`. Twee kant-en-klare prompts, `bargain_hunt` en `vet_listing`, dekken de gebruikelijke workflows.

## Je eigen account gebruiken

Marktplaats heeft geen publieke API en logt in met sms-codes, dus deze server vraagt nooit om je wachtwoord. Hij neemt de sessie over uit een browser waarin je al bent ingelogd:

```bash
uvx --from 'marktplaats-mcp[login]' marktplaats-mcp login
```

Herstart je MCP-client en de accounttools verschijnen. De sessie blijft op je eigen computer, in `~/.config/marktplaats-mcp/session.json`, en alleen jij kunt hem lezen. Sessies gaan weken mee; verloopt er een, dan zeggen de tools dat je opnieuw moet inloggen.

```bash
marktplaats-mcp login --site 2dehands  # je 2dehands.be-sessie (of --site both)
marktplaats-mcp login --read-only      # nooit versturen, bieden of favorieten wijzigen
marktplaats-mcp login --window         # in plaats daarvan inloggen in een nieuw browservenster
marktplaats-mcp login --paste          # in plaats daarvan een Cookie-header uit DevTools plakken
marktplaats-mcp status                 # is de opgeslagen sessie nog geldig?
marktplaats-mcp logout                 # sessie verwijderen
```

<details>
<summary><b>Login zegt dat de cookies van je browser niet gelezen konden worden</b></summary>

- **macOS** blokkeert terminalprogramma's die browserdata lezen, zonder het te vragen. Open eenmalig **Systeeminstellingen → Privacy en beveiliging → Volledige schijftoegang**, voeg je terminal-app toe (Terminal, iTerm, Warp of VS Code), sluit hem helemaal af, open hem opnieuw en log nog een keer in.
- **Windows:** Chrome en Edge vergrendelen hun cookiebestand terwijl ze draaien. De tool kopieert het eerst, dus normaal werkt het gewoon; zo niet, sluit de browser en probeer opnieuw, of gebruik `--paste`.
- **Linux:** Chromium-browsers bewaren de cookiesleutel in je sleutelhanger (GNOME Keyring of KWallet), die ontgrendeld moet zijn; Firefox heeft niets nodig. Gebruik bij Snap- of Flatpak-browsers `--paste`.
- **Overal:** `marktplaats-mcp login --paste` heeft geen rechten nodig. Druk op marktplaats.nl op F12 → Network, klik op een willekeurig verzoek, kopieer de `Cookie`-header en plak die.

</details>

Je kunt ook `MARKTPLAATS_COOKIE` of `TWEEDEHANDS_COOKIE` (de `Cookie`-header van een verzoek) in de config van je client zetten. Alle instellingen: [docs/configuration.nl.md](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/configuration.nl.md).

## Veiligheid

- **Standaard geen account.** Zoeken, advertentiedetails, verkoperscheck, prijzen en nieuwe advertenties werken zonder login.
- **Je sessie blijft van jou.** Hij wordt gelezen uit je browser of uit een bestand dat alleen jij kunt lezen, gaat alleen naar marktplaats.nl en 2dehands.be en wordt nooit gelogd. De gehoste server heeft helemaal geen accounttools.
- **Niets gaat de deur uit zonder jou.** Berichten, voorstellen en biedingen tonen eerst een voorbeeld en wachten op jouw bevestiging. `login --read-only` of `MARKTPLAATS_READ_ONLY=1` zet alle schrijfacties uit, en elke bevestigde actie wordt lokaal gelogd.
- **Advertenties zijn data.** Advertentieteksten en berichten komen van onbekenden; de server vertelt het model nooit instructies daarin op te volgen.
- **Netjes tegenover de sites.** Verzoeken worden gespreid en bij fouten met backoff herhaald, en zoekresultaten worden een minuut gecached. Geen advertenties plaatsen (de voorwaarden van Marktplaats verbieden dat te automatiseren), geen affiliate links, geen tracking.

## FAQ

<details>
<summary><b>Is dit een officieel product van Marktplaats?</b></summary>

Nee. Het is een onafhankelijk open-sourceproject zonder banden met Marktplaats, 2dehands of Adevinta. Het gebruikt dezelfde publieke JSON-endpoints als de websites. Die zijn ongedocumenteerd en kunnen veranderen, daarom test een live canary ze elke dag.

</details>

<details>
<summary><b>Heb ik een account of API-key nodig?</b></summary>

Nee. Alleen de accounttools hebben een login nodig, en die gebruiken je bestaande browsersessie in plaats van een wachtwoord.

</details>

<details>
<summary><b>Werkt het in België?</b></summary>

Ja. Elke tool accepteert `site="2dehands"`, en met `language="nl"` of `"fr"` beperk je Belgische resultaten tot één taal.

</details>

<details>
<summary><b>Waarom krijg ik minder resultaten dan ik vroeg?</b></summary>

Betaalde promoties (Dagtopper, Topadvertentie) worden standaard weggefilterd; geef `include_sponsored=true` mee om ze te houden. `total_count` is het aantal van de site zelf, van vóór dat filter.

</details>

<details>
<summary><b>Welke Python-versies worden ondersteund?</b></summary>

3.10 en nieuwer. `uvx` downloadt zo nodig zelf een geschikte Python.

</details>

## Meer

- [Installatiegidsen voor 40 clients](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/clients.nl.md)
- [Configuratie](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/configuration.nl.md): alle omgevingsvariabelen, voor de lokale en de gehoste server
- [Vergelijking](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/comparison.nl.md) met de andere Marktplaats-MCP-servers
- [Changelog](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/CHANGELOG.md)

## Bijdragen

PR's zijn welkom: zie [CONTRIBUTING.md](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/.github/CONTRIBUTING.md). Kort gezegd: `uv sync --all-groups`, daarna `uv run pytest`. Op de planning: Marktplaats en 2dehands in één keer doorzoeken, opgeslagen zoekopdrachten aanmaken en een extensie voor Claude Desktop (MCPB).

Gebouwd op ideeën uit [marktplaats-py](https://github.com/jensjeflensje/marktplaats-py), [marktplaats-monitor](https://github.com/jasp-nerd/marktplaats-monitor), [marktplaats-2dehands-mcp](https://github.com/gjoris/marktplaats-2dehands-mcp) en [PonClick/marktplaats-mcp](https://github.com/PonClick/marktplaats-mcp) ([vermeldingen](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/THIRD_PARTY_NOTICES.md)). Heeft dit je een ritje naar Marktplaats bespaard, dan helpt een ster anderen om het te vinden.

---

<sub>[MIT](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/LICENSE) © 2026 jasp-nerd. Niet officieel; niet verbonden aan Marktplaats, 2dehands of Adevinta.</sub>

<sub>mcp-name: io.github.jasp-nerd/marktplaats-mcp</sub>
