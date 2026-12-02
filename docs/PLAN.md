# agents-home – Plan

Stand: 2026-12-02. Status: **Planung, noch nichts umgesetzt.**

> Ein Zuhause für Deine Coding-Agenten: ein Docker-Container mit code-server (VS Code im Browser), in dem Du per Config wählst, welche Agenten installiert werden. Open Source, MIT.

## 1. Entscheidungen

| Thema | Entscheidung |
|---|---|
| Name / Ort | `corvia-lab/agents-home`, öffentlich, MIT-Lizenz |
| Verteilung | Nur selbst bauen: Dockerfile + `docker-compose.yml`. **Kein** fertiges Image auf GHCR oder Docker Hub. |
| Agenten | Nicht vorinstalliert. Installation zur Laufzeit beim Containerstart, gesteuert über die Config, Quelle immer die offizielle Install-URL des Anbieters. |
| Config-Format | Einfache Key-Value-Datei (`KEY=value`), ohne Parser-Abhängigkeit wie `yq`; leicht vom Plugin zu lesen und zu schreiben. |
| Config vs. Secrets | Getrennt: `agents-home.conf` (was installiert wird) und `.env` (Passwort, optionale API-Keys). Im Repo liegen nur `*.example`-Dateien. |
| Login | Abo-Login interaktiv über `login.sh` im Container-Terminal; API-Keys optional über `.env`. |
| Oberfläche | v1: Skripte. v2: schlankes VS-Code-Plugin, das nur die Skripte aufruft. Keine eigene Weboberfläche. |
| Tests | Skripte, Image und Plugin werden in der CI automatisch getestet. Die CI veröffentlicht nichts. |

### Warum kein fertiges Image?

Die Agenten (z. B. Claude Code, Cursor, Copilot CLI) sind proprietäre Produkte ihrer Anbieter. Wer ein Image mit eingebauten Agenten veröffentlicht, verbreitet sie weiter. agents-home veröffentlicht deshalb nur eigenen Code; die Agenten lädt jede Installation selbst von der offiziellen Quelle, und die Nutzenden stimmen beim Installieren und Anmelden den Bedingungen der Anbieter zu. (Einschätzung, keine Rechtsberatung.)

## 2. Repo-Struktur (Ziel)

```
agents-home/
├── Dockerfile
├── docker-compose.yml
├── agents-home.conf.example     # Key-Value: Agenten an/aus, Erweiterungen, JDK …
├── .env.example                 # CODE_SERVER_PASSWORD, *_API_KEY (leer)
├── .gitignore                   # agents-home.conf, .env
├── rootfs/usr/local/bin/
│   ├── entrypoint.sh            # nicht interaktiv: Config lesen → installieren → code-server starten
│   ├── install-agents.sh        # idempotent, je Agent eine Funktion
│   ├── login.sh                 # interaktiv: aktive, noch nicht angemeldete Agenten anmelden
│   └── status.sh                # installiert? angemeldet? Version? (auch --json für das Plugin)
├── extension/                   # v2: VS-Code-Plugin (TypeScript) mit eigenen Tests
├── tests/                       # Tests für Skripte und Container (z. B. bats)
├── examples/
│   └── pangolin/                # optionales Compose-Override für ein Reverse-Proxy-Netz
├── docs/
│   ├── PLAN.md                  # dieses Dokument
│   ├── agents.md                # je Agent: Install, Login, Ablage der Zugangsdaten
│   └── security.md
├── .github/workflows/           # CI, siehe Abschnitt 7
├── AGENTS.md / CLAUDE.md        # Regeln für Agenten, die an diesem Repo arbeiten
├── LICENSE                      # MIT
└── README.md
```

### Config-Beispiel (`agents-home.conf.example`)

```ini
# Agenten: 1 = installieren, 0 = nicht installieren
AGENT_CLAUDE=0
AGENT_VIBE=0
AGENT_CODEX=0
AGENT_COPILOT=0
AGENT_CURSOR=0

# Optionale Werkzeuge
WITH_JDK=0
# VS-Code-Erweiterungen (Open VSX), Leerzeichen-getrennt
EXTENSIONS=""
```

Regeln: nur `KEY=value`, Kommentare mit `#`, keine Secrets. Die Skripte lesen die Datei **nicht** per `source` (es wird kein Code ausgeführt), sondern parsen Zeile für Zeile gegen eine Liste erlaubter Schlüssel.

## 3. Ablauf

| Schritt | Wer, wann | Wo |
|---|---|---|
| `cp *.example`, anpassen, `docker compose up -d --build` | Nutzer, einmalig bzw. für Basis-Updates | Host |
| `entrypoint.sh` → `install-agents.sh` | Docker, bei jedem Start | Container, nicht interaktiv: fehlende Agenten installieren, Hinweis ins Log, wenn ein aktiver Agent nicht angemeldet ist |
| `login.sh [agent]` | Nutzer, einmalig und bei Bedarf | Container-Terminal (code-server oder `docker compose exec -it`) |
| `status.sh` | Nutzer, später das Plugin | Container |

## 4. Image (Dockerfile)

- Basis: **Empfehlung `debian:<stable>-slim`** (glibc, schlank, von Claude Code offiziell unterstützt). Alternative: Ubuntu LTS. **Kein Alpine**: code-server und VS-Code-Erweiterungen mit nativem Code setzen glibc voraus; Claude Code bräuchte unter musl Zusatzpakete und `USE_BUILTIN_RIPGREP=0`. Entscheidung offen, siehe Abschnitt 9.
- code-server über das offizielle `install.sh`.
- Im Image (ohne Agenten): git, curl, ca-certificates, gh, Node.js LTS (systemweit, npm-Prefix ins Home), Python 3 + uv, ripgrep, jq, tmux; JDK optional (`WITH_JDK`).
- Nicht-root-Benutzer `dev`, UID/GID anpassbar; kein Docker-Socket.
- code-server lauscht auf 8080; Compose veröffentlicht standardmäßig nur `127.0.0.1:8080`.

## 5. Agenten (v1)

| Agent | Installation (offiziell) | Login aus dem Container | Status-Befehl | Ablage |
|---|---|---|---|---|
| Claude Code | `curl -fsSL https://claude.ai/install.sh \| bash` | Login-URL kopieren, Code einfügen | zu prüfen | `~/.claude` |
| Mistral Vibe | `curl -LsSf https://mistral.ai/vibe/install.sh \| bash` | „Launch browser“, Taste `c` kopiert die URL; oder API-Key | zu prüfen | `~/.vibe` |
| Codex | npm `@openai/codex` | `codex login --device-auth` (Device-Code-Login muss im ChatGPT-Konto aktiviert sein) | `codex login status` | `~/.codex` |
| Copilot CLI | npm `@github/copilot` | `copilot login` (Gerätecode) | zu prüfen | Standard: OS-Schlüsselbund – im Container zu prüfen |
| Cursor | `curl https://cursor.com/install -fsS \| bash` | `NO_OPEN_BROWSER=1 agent login` | `agent status` | zu prüfen |

Volumes: `home` (gesamtes `/home/dev`: Agenten, Logins, Configs) und `workspace` (Projekte; optional Bind-Mount).

VS-Code-Erweiterungen kommen aus Open VSX, z. B. `anthropic.claude-code`, `mistralai.mistral-vibe-code`, Java-Pack. Die Copilot-Erweiterung ist dort voraussichtlich nicht verfügbar (zu prüfen); die Copilot CLI im Terminal ist davon unabhängig.

Quellen: [Claude Code Setup](https://code.claude.com/docs/en/setup), [Mistral Vibe Install](https://docs.mistral.ai/vibe/code/cli/install-setup), [Codex Auth](https://developers.openai.com/codex/auth), [Copilot CLI Auth](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli), [Cursor CLI Install](https://cursor.com/docs/cli/installation), [Cursor CLI Auth](https://cursor.com/docs/cli/reference/authentication).

## 6. VS-Code-Plugin (v2)

Ein schlankes Plugin, das beim Build in code-server installiert wird. Es enthält **keine eigene Logik** für Installation oder Login, sondern ruft die Skripte auf.

Funktionen:
- Status-Ansicht (Seitenleiste/Statusleiste) aus `status.sh --json`
- Knopf „Anmelden“: öffnet ein Terminal mit `login.sh <agent>`
- Walkthrough für die Ersteinrichtung
- Config-Editor: Agenten in `agents-home.conf` an- und abwählen, danach Installation anstoßen

### Testbarkeit (Anforderung: weitestgehend automatisch)

Damit das Plugin automatisch testbar bleibt, wird es so geschnitten:

| Ebene | Was | Wie | Läuft in der CI |
|---|---|---|---|
| Unit | Logik ohne VS-Code-API: Parsen von `status.sh --json`, Lesen/Schreiben der Key-Value-Config, Zuordnung Agent → Befehl | Reine TypeScript-Module, Tests mit Mocha | ja |
| Integration | Plugin im echten VS Code: Befehle registriert, Status-Ansicht befüllt, „Anmelden“ öffnet Terminal mit dem richtigen Befehl, Config-Editor schreibt die Datei | `@vscode/test-cli` + `@vscode/test-electron`; Skripte durch Fake-Skripte mit festen Ausgaben ersetzt | ja, unter `xvfb` |
| Container-E2E | Plugin in code-server im gebauten Container: Plugin lädt, Status zeigt die laut Config aktiven Agenten | Container starten, code-server per Browser-Automatisierung (z. B. Playwright) prüfen – **Annahme, Machbarkeit noch zu prüfen** | ja, sobald machbar |
| Manuell | Echte Logins bei den Anbietern (Gerätecode, Browser) | Checkliste in `docs/` | nein – braucht echte Konten |

Designregeln dafür:
- Pfad zu den Skripten konfigurierbar, damit Tests Fake-Skripte unterschieben können.
- `status.sh --json` hat ein festes, versioniertes Format (Vertrag zwischen Skript und Plugin); Beispielausgaben liegen als Test-Fixtures im Repo.
- Keine Netzwerkzugriffe aus dem Plugin selbst.

Fakten zur Testumgebung (laut VS-Code-Doku): Integrationstests laufen in einer eigenen VS-Code-Instanz („Extension Development Host“) mit vollem Zugriff auf die VS-Code-API; auf Linux-CI-Rechnern ohne Bildschirm ist `xvfb` nötig. Quellen: [Testing Extensions](https://code.visualstudio.com/api/working-with-extensions/testing-extension), [Continuous Integration](https://code.visualstudio.com/api/working-with-extensions/continuous-integration).

Annahme: Was in VS Code Desktop (Electron) getestet ist, verhält sich in code-server gleich. Deshalb die zusätzliche Container-E2E-Ebene.

## 7. CI (GitHub Actions)

Grundsatz: Die CI **baut und testet nur**. Sie veröffentlicht kein Image und keine `.vsix` in einem Marketplace. Die `.vsix` darf als Build-Artefakt am Workflow-Lauf hängen (eigener Code).

| Job | Inhalt | Auslöser |
|---|---|---|
| `lint-scripts` | `shellcheck` für alle Skripte, `hadolint` für das Dockerfile | Push, Pull Request |
| `test-scripts` | Tests für Config-Parser, `status.sh`, Idempotenz (z. B. mit bats), ohne Netz zu den Anbietern | Push, Pull Request |
| `build-image` | `docker build` ohne Agenten, Smoke-Test: Container startet, code-server antwortet auf 8080, Login-Seite erreichbar | Push, Pull Request |
| `extension` | `npm ci`, Lint, Typprüfung, Unit-Tests, Integrationstests unter `xvfb`, `.vsix` bauen | Push, Pull Request (wenn `extension/` geändert) |
| `e2e` | Image mit Plugin bauen, Container starten, Browser-Test gegen code-server | Pull Request auf `main`, nachts |
| `agents-install` | Image starten mit je einem aktivierten Agenten, prüfen ob installiert und `status.sh` „installiert, nicht angemeldet“ meldet | nachts / manuell (braucht Netz zu den Anbietern, kann an deren Änderungen brechen) |

Echte Logins testet die CI nicht: Dafür bräuchte sie Zugangsdaten zu Konten der Anbieter. Das bleibt eine manuelle Checkliste vor jedem Release.

## 8. Meilensteine

| # | Inhalt | Fertig, wenn |
|---|---|---|
| M0 | README, Plan, AGENTS.md, LICENSE | im Repo |
| M1 | Dockerfile + Compose + entrypoint, **ohne** Agenten; CI-Jobs `lint-scripts`, `build-image` | code-server läuft, Login per Passwort, Volumes überleben Neustart, CI grün |
| M2 | `install-agents.sh` + Config; CI-Jobs `test-scripts`, `agents-install` | jeder Agent einzeln an/aus, Neustart installiert nichts doppelt |
| M3 | `login.sh`, `status.sh` (inkl. `--json`) | alle fünf Logins im Container manuell getestet (inkl. Copilot ohne Schlüsselbund) |
| M4 | Doku (README, `docs/agents.md`, `docs/security.md`, Pangolin-Beispiel) | vollständig, Annahmen gekennzeichnet |
| M5 | v0.1.0 (nur Quellcode-Tag) | auf einem echten Docker-Host getestet |
| M6 | Plugin (v2) mit Unit- und Integrationstests; CI-Job `extension` | Tests grün, `.vsix` wird gebaut und ins Image installiert |
| M7 | Container-E2E; CI-Job `e2e` | Plugin im Container automatisch geprüft |

## 9. Offen / vor der Umsetzung zu prüfen

1. Basis-Image: Debian slim (Empfehlung) oder Ubuntu LTS.
2. Status-Befehle für Claude Code, Vibe und Copilot an der Doku verifizieren.
3. Copilot CLI ohne OS-Schlüsselbund: Wo landet das Token?
4. Login-Flows von Cursor und Vibe im Container: Ist ein Rückruf an `localhost` nötig?
5. Laufen Cursor-CLI und Codex auf dem gewählten Basis-Image ohne Zusatzpakete?
6. Sudo im Container: ja oder nein.
7. Container-E2E für das Plugin: Browser-Automatisierung gegen code-server in der CI machbar und stabil?
8. Sprache der Doku: Deutsch (aktuell) oder zusätzlich Englisch für ein internationales Publikum.
