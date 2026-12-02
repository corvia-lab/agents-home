# agents-home

**Ein Zuhause für Deine Coding-Agenten.** Ein Docker-Container mit [code-server](https://github.com/coder/code-server) (VS Code im Browser), in dem Du selbst wählst, welche Agenten einziehen: Claude Code, Mistral Vibe, Codex, GitHub Copilot CLI und/oder Cursor.

Dort besuchst Du Deine Agenten und arbeitest mit ihnen zusammen – vom Notebook, PC oder Tablet aus, ohne auf dem Gerät etwas zu installieren.

> **Status: Planung.** Es gibt noch keinen lauffähigen Code. Den Plan findest Du in [docs/PLAN.md](docs/PLAN.md).

## Idee

- **Ein Container, Deine Auswahl:** In einer einfachen Config-Datei schaltest Du die Agenten an oder aus. Beim Start installiert der Container die gewählten Agenten.
- **Nichts vorinstalliert:** Die Agenten werden direkt von den offiziellen Quellen der Anbieter geladen. agents-home liefert nur Dockerfile, Compose-Datei und Skripte.
- **Selbst bauen statt fertiges Image:** `docker compose up -d --build` – kein Image aus einer Registry nötig.
- **Config und Zugangsdaten getrennt:** `agents-home.conf` legt fest, was installiert wird; `.env` enthält das Passwort für code-server und optional API-Keys.
- **Anmelden ohne Browser im Container:** `login.sh` führt Dich durch die Anmeldung der gewählten Agenten (Login-Link und Code auf Deinem Gerät öffnen). Alternativ API-Keys.
- **Später:** ein VS-Code-Plugin, das Status und Anmeldung in die Oberfläche holt.

## Geplante Nutzung

```bash
git clone https://github.com/corvia-lab/agents-home
cd agents-home
cp agents-home.conf.example agents-home.conf   # Agenten wählen
cp .env.example .env                           # Passwort setzen
docker compose up -d --build
# code-server im Browser öffnen, im Terminal:
login.sh
```

*(Noch nicht umgesetzt – so soll es aussehen.)*

## Hinweis zu den Agenten

Die Agenten sind Produkte ihrer jeweiligen Anbieter (Anthropic, Mistral AI, OpenAI, GitHub, Anysphere/Cursor) und unterliegen deren Nutzungsbedingungen. Für die Nutzung brauchst Du ein eigenes Konto bzw. Abo oder einen API-Key beim jeweiligen Anbieter. agents-home ist kein offizielles Projekt dieser Anbieter.

## Mitmachen

Ideen und Rückmeldungen gern als Issue. Für Coding-Agenten, die an diesem Repo arbeiten, gelten die Regeln in [AGENTS.md](AGENTS.md).

## Lizenz

[MIT](LICENSE) – gilt für den Code dieses Repos, nicht für die Agenten, die der Container installiert.
