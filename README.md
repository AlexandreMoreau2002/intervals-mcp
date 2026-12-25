# intervals-mcp

> [!IMPORTANT]
> **Projet clôturé dans ce dépôt.** Le développement se poursuit dans [coach/mcp/](https://github.com/AlexandreMoreau2002/coach/tree/main/mcp).

À l’origine, ce serveur MCP permettait à Claude de lire les activités et les données de récupération sur intervals.icu. Il a évolué pour donner aussi accès au carnet d’entraînement Obsidian et aux consignes du coach. Le serveur et les skills sont désormais maintenus et déployés ensemble depuis [coach](https://github.com/AlexandreMoreau2002/coach).

Pour installer, configurer ou mettre à jour le connecteur, consulte la [documentation actuelle du serveur](https://github.com/AlexandreMoreau2002/coach/blob/main/mcp/README.md).

<details>
<summary>Documentation historique d’intervals-mcp</summary>

Petit serveur MCP qui donne à Claude un accès en lecture à mon compte
[intervals.icu](https://intervals.icu), lui-même synchronisé avec Garmin Connect.

```
Montre Garmin → Garmin Connect → intervals.icu → ce MCP (VPS) → Claude
```

## Outils

| Outil | Ce qu'il renvoie |
|---|---|
| `list_activities` | activités sur une période (distance, durée, FC, charge…) |
| `get_activity` | détail d'une activité et ses intervalles détectés |
| `get_activity_streams` | FC, allure, cadence, altitude point par point (sous-échantillonné) |
| `get_wellness` | forme (ctl), fatigue (atl), FC repos, VFC, sommeil, jour par jour |

## Configuration

| Variable | Rôle |
|---|---|
| `INTERVALS_API_KEY` | clé API intervals.icu (Settings > Developer Settings) |
| `INTERVALS_ATHLETE_ID` | id athlète (`i…`), `0` = titulaire de la clé |
| `MCP_SECRET` | si défini : HTTP sur `/mcp/<MCP_SECRET>` ; sinon stdio |

Le secret dans l'URL tient lieu d'authentification : les connecteurs
personnalisés de Claude n'envoient pas d'en-tête, et l'URL ne sort jamais du
compte Claude.

## Lancer en local

```bash
INTERVALS_API_KEY=… uv run --script server.py
```

## Brancher dans Claude

**En local, avec Claude Code** (stdio, rien à héberger) :

```bash
claude mcp add --env INTERVALS_API_KEY=… --transport stdio intervals -- uv run --script /chemin/vers/server.py
```

**Sur claude.ai et l'app mobile** (HTTP, serveur hébergé) : dans les réglages,
ajouter un connecteur personnalisé avec l'URL `https://<domaine>/mcp/<MCP_SECRET>`.
Cette URL donne accès aux données : la traiter comme un mot de passe.

Exemples de questions :

- « Résume mes sorties de la semaine. »
- « Compare les intervalles de mes deux dernières séances de fractionné. »
- « Est-ce que je récupère bien ? Regarde ma VFC et mon sommeil sur 14 jours. »

## Production

- Dokploy, compose raw `intervals-mcp`, service `mcp` (port 8000), réseau `dokploy-network`.
- Secrets sur le VPS : `/etc/dokploy/secrets/intervals-mcp.env` (root, 600), jamais dans ce repo.
- Code livré dans `/etc/dokploy/releases/intervals-mcp/` (version dans `RELEASE`).
- Redéployer : `scripts/deploy-prod.sh`, avec `INTERVALS_MCP_COMPOSE_ID=…` dans un fichier `.env.deploy` à la racine (ignoré par Git).
- URL : `https://<domaine>/mcp/<secret>`.
- Santé : toute autre URL que `/mcp/<secret>` renvoie 404.

</details>
