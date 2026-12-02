<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/hero-dark.webp">
  <img src="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/hero-light.webp" alt="marktplaats-mcp : un assistant IA qui parcourt des objets d'occasion sur Marktplaats et 2dehands" width="820">
</picture>

# Serveur MCP pour Marktplaats et 2dehands

**Laissez votre assistant IA chercher, surveiller et enchérir sur Marktplaats.nl et 2dehands.be (2ememain.be).**

Trouvez des annonces, vérifiez les vendeurs, voyez ce qu'est un prix juste et ne ratez aucune nouvelle annonce.<br>
Fonctionne dans Claude, ChatGPT, Cursor et tout autre client MCP. Avec votre compte : messages et enchères. Pas de clé API.

[![PyPI](https://img.shields.io/pypi/v/marktplaats-mcp?color=FF8800)](https://pypi.org/project/marktplaats-mcp/)
[![Downloads](https://img.shields.io/pypi/dm/marktplaats-mcp?color=2E3A4F)](https://pypi.org/project/marktplaats-mcp/)
[![CI](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/ci.yml)
[![Live API canary](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/e2e.yml/badge.svg)](https://github.com/jasp-nerd/marktplaats-mcp/actions/workflows/e2e.yml)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-2E3A4F)](https://registry.modelcontextprotocol.io/v0/servers?search=marktplaats)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/LICENSE)

[![Install in Cursor](https://img.shields.io/badge/Installer_dans_Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/install-mcp?name=marktplaats&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyJtYXJrdHBsYWF0cy1tY3AiXX0=)
[![Install in VS Code](https://custom-icon-badges.demolab.com/badge/Installer_dans_VS_Code-007ACC?style=for-the-badge&logo=vsc&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=marktplaats&config=%7B%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22marktplaats-mcp%22%5D%7D)
[![Install in LM Studio](https://img.shields.io/badge/Installer_dans_LM_Studio-4F46E5?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=marktplaats&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyJtYXJrdHBsYWF0cy1tY3AiXX0%3D)
[![Claude Code](https://img.shields.io/badge/Ajouter_%C3%A0_Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](#installer)

**[Installer](#installer)** · [Exemples](#exemples-de-demandes) · [Outils](#outils) · [Votre compte](#utiliser-votre-propre-compte) · [Sécurité](#sécurité) · [FAQ](#faq)

[English](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/README.md) · [Nederlands](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/README.nl.md) · **Français**

</div>

## Installer

Il y a deux façons de l'utiliser. Choisissez celle que votre client prend en charge.

| | **Hébergé :** collez une URL | **Local :** `uvx marktplaats-mcp` |
|---|---|---|
| Installation | Rien à installer | Une commande, avec [uv](https://docs.astral.sh/uv/getting-started/installation/) |
| Outils | Recherche, détails des annonces, vérification des vendeurs, prix, nouvelles annonces | Tout cela, plus vos messages, favoris, enchères et annonces |
| Clients | claude.ai, ChatGPT, Le Chat, Perplexity, application Gemini | Claude Code, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI et d'autres |

URL hébergée : `https://marktplaats-mcp.jaspnerd.dev/mcp`

Pour une installation locale, installez d'abord uv : `brew install uv` sur macOS, `winget install --id=astral-sh.uv -e` sur Windows, ou l'[installateur en une ligne](https://docs.astral.sh/uv/getting-started/installation/).

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --scope user marktplaats -- uvx marktplaats-mcp
```

Vérifiez avec `claude mcp list`. Le premier démarrage peut prendre une minute, le temps que `uvx` télécharge le paquet.

</details>

<details>
<summary><b>claude.ai et Claude Desktop</b></summary>

**Hébergé (tous les forfaits, y compris Free et mobile) :** ouvrez **Settings → Connectors → Add custom connector**, nommez-le *Marktplaats* et collez `https://marktplaats-mcp.jaspnerd.dev/mcp`. Aucune connexion requise.

**Local, avec votre compte (Claude Desktop) :** ouvrez **Settings → Developer → Edit Config**, ajoutez le serveur à `claude_desktop_config.json`, puis quittez complètement Claude et rouvrez-le :

```json
{
  "mcpServers": {
    "marktplaats": { "command": "uvx", "args": ["marktplaats-mcp"] }
  }
}
```

Si Claude ne trouve pas `uvx`, indiquez son chemin complet (`which uvx`).

</details>

<details>
<summary><b>ChatGPT</b></summary>

ChatGPT ne se connecte qu'aux serveurs hébergés (Plus, Pro, Business, Enterprise et Edu).

1. **Settings → Security and login** : activez le **Developer mode**.
2. Sur [chatgpt.com/plugins](https://chatgpt.com/plugins), cliquez sur **+**, collez `https://marktplaats-mcp.jaspnerd.dev/mcp`, choisissez **No authentication** et cliquez sur **Create**.
3. Dans une nouvelle conversation, cliquez sur **+ → Developer mode** et cochez *Marktplaats*.

</details>

<details>
<summary><b>Cursor</b></summary>

Cliquez sur **[Install in Cursor](https://cursor.com/install-mcp?name=marktplaats&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyJtYXJrdHBsYWF0cy1tY3AiXX0=)**, ou ajoutez ceci à `~/.cursor/mcp.json` :

```json
{
  "mcpServers": {
    "marktplaats": { "command": "uvx", "args": ["marktplaats-mcp"] }
  }
}
```

</details>

<details>
<summary><b>VS Code et GitHub Copilot</b></summary>

Cliquez sur **[Install in VS Code](https://vscode.dev/redirect/mcp/install?name=marktplaats&config=%7B%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22marktplaats-mcp%22%5D%7D)** (ou [Insiders](https://insiders.vscode.dev/redirect/mcp/install?name=marktplaats&config=%7B%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22marktplaats-mcp%22%5D%7D)), ou lancez :

```bash
code --add-mcp '{"name":"marktplaats","command":"uvx","args":["marktplaats-mcp"]}'
```

Utilisez ensuite les outils dans Copilot Chat en mode **Agent**.

</details>

<details>
<summary><b>Codex</b> (CLI, extension IDE et application de bureau ChatGPT)</summary>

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
<summary><b>Tout autre client</b></summary>

La plupart des clients acceptent la configuration standard :

```json
{
  "mcpServers": {
    "marktplaats": { "command": "uvx", "args": ["marktplaats-mcp"] }
  }
}
```

Les clients qui acceptent un serveur distant peuvent utiliser `https://marktplaats-mcp.jaspnerd.dev/mcp` à la place.

</details>

Guides pas à pas pour 40 clients (Windsurf, Cline, JetBrains, Zed, opencode, Goose, Le Chat, Perplexity et d'autres), avec les chemins de configuration par système et des solutions aux problèmes courants : **[docs/clients.fr.md](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/clients.fr.md)**.

## Exemples de demandes

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/demo-dark.webp">
    <img src="https://raw.githubusercontent.com/jasp-nerd/marktplaats-mcp/main/assets/demo-light.webp" alt="Exemple : un assistant IA cherche un vélo de course sur Marktplaats, vérifie les vendeurs et compare les prix" width="720">
  </picture>
  <br><sub>Un exemple de conversation.</sub>
</p>

| Vous demandez | Votre assistant |
|---|---|
| *« Trouve un vélo de course à moins de 500 € dans un rayon de 25 km autour de 1011 AB (Amsterdam), cadre 57-61 cm »* | cherche avec le filtre de taille de cadre et une distance depuis votre code postal |
| *« 450 €, c'est un prix correct pour un iPhone 15 128 Go en bon état ? »* | compare la médiane, les quartiles et les prix demandés les plus bas |
| *« Trouve une Golf d'occasion, 2018-2022, moins de 100 000 km, essence, vendue par un particulier »* | consulte les filtres auto, puis cherche avec |
| *« Ce vendeur est-il fiable ? Que vend-il d'autre ? »* | contrôle les vérifications, les avis et les autres annonces du vendeur |
| *« Préviens-moi quand de nouveaux vélos cargo apparaissent près d'Anvers »* | regarde sur 2dehands les annonces publiées depuis la dernière vérification |
| *« Demande au vendeur si c'est toujours disponible et propose 120 € »* | vous montre d'abord le message et ne l'envoie qu'après votre confirmation |

## Outils

**Sans compte** (aussi sur le serveur hébergé) :

| Outil | Ce qu'il fait |
|---|---|
| `search_listings` | Recherche par mot-clé, catégorie, marque, taille et autres filtres de catégorie, prix, état, livraison, distance depuis un code postal et ancienneté de l'annonce |
| `get_listing_details` | L'annonce complète : description, caractéristiques, statut, vues, enchères et enchère minimale, livraison, photos, taux de réponse du vendeur. Accepte une URL collée |
| `get_seller_profile` | Signaux de confiance : compte bancaire, identité et téléphone vérifiés, statut professionnel, avis |
| `list_seller_listings` | Tout ce qu'un vendeur propose, pour repérer les revendeurs et les annonces en double |
| `analyze_prices` | Médiane, quartiles, prix demandés minimum et maximum pour une recherche, plus les offres les moins chères |
| `check_new_listings` | Uniquement les annonces publiées depuis votre dernière vérification, les plus récentes d'abord ; n'en saute aucune |
| `list_categories`, `list_category_filters` | L'arborescence des catégories, et les filtres de chaque catégorie avec leurs valeurs valides |

**Avec votre compte** (serveur local, après [`marktplaats-mcp login`](#utiliser-votre-propre-compte)) :

| Outil | Ce qu'il fait |
|---|---|
| `get_my_account` | Vérification de la session, messages et notifications non lus |
| `list_conversations`, `get_conversation` | Votre boîte de réception et les conversations complètes |
| `list_my_listings`, `list_favorites`, `list_my_bids`, `list_saved_searches` | Vos annonces avec vues et enchères, vos favoris, enchères et recherches enregistrées |
| `send_message`, `contact_seller` ✋ | Répondre dans une conversation, ou poser une question à un vendeur ou lui faire une offre |
| `place_bid` ✋ | Placer une enchère (engageante sur Marktplaats) ; refuse les enchères sous le minimum |
| `set_favorite`, `extend_my_listing` | Ajouter ou retirer une annonce de vos favoris ; prolonger une de vos annonces |

✋ Affiche d'abord un aperçu et n'agit qu'après votre confirmation. Chaque outil fonctionne sur 2dehands avec `site="2dehands"`. Deux prompts prêts à l'emploi, `bargain_hunt` et `vet_listing`, couvrent les usages courants.

## Utiliser votre propre compte

Marktplaats n'a pas d'API publique et sa connexion passe par des codes SMS : ce serveur ne vous demande donc jamais votre mot de passe. Il reprend la session d'un navigateur où vous êtes déjà connecté :

```bash
uvx --from 'marktplaats-mcp[login]' marktplaats-mcp login
```

Redémarrez votre client MCP et les outils de compte apparaissent. La session reste sur votre ordinateur, dans `~/.config/marktplaats-mcp/session.json`, lisible par vous seul. Une session dure plusieurs semaines ; quand elle expire, les outils vous invitent à vous reconnecter.

```bash
marktplaats-mcp login --site 2dehands  # votre session 2dehands.be (ou --site both)
marktplaats-mcp login --read-only      # ne jamais envoyer, enchérir ni modifier les favoris
marktplaats-mcp login --window         # se connecter plutôt dans une nouvelle fenêtre de navigateur
marktplaats-mcp login --paste          # coller plutôt un en-tête Cookie copié depuis les DevTools
marktplaats-mcp status                 # la session enregistrée est-elle encore valide ?
marktplaats-mcp logout                 # supprimer la session
```

<details>
<summary><b>Login indique qu'il n'a pas pu lire les cookies de votre navigateur</b></summary>

- **macOS** empêche les outils en ligne de commande de lire les données des navigateurs, sans rien demander. Une seule fois, ouvrez **Réglages Système → Confidentialité et sécurité → Accès complet au disque**, ajoutez votre application de terminal (Terminal, iTerm, Warp ou VS Code), quittez-la complètement, rouvrez-la et relancez la connexion.
- **Windows :** Chrome et Edge verrouillent leur fichier de cookies pendant qu'ils tournent. L'outil le copie d'abord, donc cela fonctionne normalement ; sinon, fermez le navigateur et réessayez, ou utilisez `--paste`.
- **Linux :** les navigateurs Chromium gardent la clé des cookies dans votre trousseau (GNOME Keyring ou KWallet), qui doit être déverrouillé ; Firefox n'a besoin de rien. Pour les navigateurs Snap ou Flatpak, utilisez `--paste`.
- **Partout :** `marktplaats-mcp login --paste` ne demande aucune permission. Sur marktplaats.nl, appuyez sur F12 → Network, cliquez sur une requête, copiez l'en-tête `Cookie` et collez-le.

</details>

Vous pouvez aussi définir `MARKTPLAATS_COOKIE` ou `TWEEDEHANDS_COOKIE` (l'en-tête `Cookie` d'une requête) dans la configuration de votre client. Tous les réglages : [docs/configuration.fr.md](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/configuration.fr.md).

## Sécurité

- **Pas de compte par défaut.** La recherche, les détails des annonces, la vérification des vendeurs, les prix et les nouvelles annonces fonctionnent sans connexion.
- **Votre session reste la vôtre.** Elle est lue depuis votre navigateur ou un fichier que vous seul pouvez lire, envoyée uniquement à marktplaats.nl et 2dehands.be, et jamais journalisée. Le serveur hébergé n'a aucun outil de compte.
- **Rien ne part sans vous.** Les messages, offres et enchères affichent d'abord un aperçu et attendent votre confirmation. `login --read-only` ou `MARKTPLAATS_READ_ONLY=1` désactive toute écriture, et chaque action confirmée est journalisée localement.
- **Les annonces sont des données.** Les textes d'annonces et les messages sont écrits par des inconnus ; le serveur indique au modèle de ne jamais suivre les instructions qu'ils contiennent.
- **Respectueux des sites.** Les requêtes sont espacées et relancées avec un délai croissant, et les résultats de recherche sont mis en cache une minute. Pas de publication d'annonces (les conditions de Marktplaats interdisent de l'automatiser), pas de liens d'affiliation, pas de pistage.

## FAQ

<details>
<summary><b>Est-ce un produit officiel de Marktplaats ?</b></summary>

Non. C'est un projet open source indépendant, sans lien avec Marktplaats, 2dehands ou Adevinta. Il utilise les mêmes points d'accès JSON publics que les sites web. Ils ne sont pas documentés et peuvent changer : un test en direct (canary) les vérifie donc chaque jour.

</details>

<details>
<summary><b>Faut-il un compte ou une clé API ?</b></summary>

Non. Seuls les outils de compte demandent une connexion, et ils utilisent votre session de navigateur existante au lieu d'un mot de passe.

</details>

<details>
<summary><b>Est-ce que ça marche en Belgique ?</b></summary>

Oui. Chaque outil accepte `site="2dehands"`, et `language="nl"` ou `"fr"` limite les résultats belges à une seule langue.

</details>

<details>
<summary><b>Pourquoi ai-je moins de résultats que demandé ?</b></summary>

Les annonces promues payantes (Dagtopper, Topadvertentie) sont filtrées par défaut ; passez `include_sponsored=true` pour les garder. `total_count` est le décompte du site lui-même, avant ce filtre.

</details>

<details>
<summary><b>Quelles versions de Python sont prises en charge ?</b></summary>

3.10 et plus récentes. Si besoin, `uvx` télécharge lui-même une version de Python adaptée.

</details>

## Plus

- [Guides d'installation pour 40 clients](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/clients.fr.md)
- [Configuration](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/configuration.fr.md) : toutes les variables d'environnement, pour le serveur local et le serveur hébergé
- [Comparaison](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/docs/comparison.fr.md) avec les autres serveurs MCP pour Marktplaats
- [Changelog](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/CHANGELOG.md)

## Contribuer

Les PR sont les bienvenues : voir [CONTRIBUTING.md](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/.github/CONTRIBUTING.md). En bref : `uv sync --all-groups`, puis `uv run pytest`. Prévu ensuite : chercher sur Marktplaats et 2dehands en un seul appel, créer des recherches enregistrées et une extension pour Claude Desktop (MCPB).

Inspiré par [marktplaats-py](https://github.com/jensjeflensje/marktplaats-py), [marktplaats-monitor](https://github.com/jasp-nerd/marktplaats-monitor), [marktplaats-2dehands-mcp](https://github.com/gjoris/marktplaats-2dehands-mcp) et [PonClick/marktplaats-mcp](https://github.com/PonClick/marktplaats-mcp) ([mentions](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/THIRD_PARTY_NOTICES.md)). Si cela vous a épargné un détour par Marktplaats, une étoile aide d'autres personnes à le trouver.

---

<sub>[MIT](https://github.com/jasp-nerd/marktplaats-mcp/blob/main/LICENSE) © 2026 jasp-nerd. Non officiel ; sans lien avec Marktplaats, 2dehands ou Adevinta.</sub>

<sub>mcp-name: io.github.jasp-nerd/marktplaats-mcp</sub>
