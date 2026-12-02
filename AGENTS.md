# Regeln für Agenten in agents-home

Gilt für alle Coding-Agenten (Claude Code, Mistral Vibe, Codex, Copilot, Cursor u. a.), die an diesem Repo arbeiten.

## Projekt

- Zweck: Docker-Container mit code-server, in dem Nutzende per Config wählen, welche Coding-Agenten installiert werden. Details und Stand: [docs/PLAN.md](docs/PLAN.md). Lies den Plan, bevor Du etwas umsetzt.
- Sprache: Deutsch, Anrede „Du“, knapp und sachlich. Fakten, Annahmen und Meinungen trennen.
- Lizenz: MIT. Nur eigenen Code ins Repo bringen.

## Grundsätze (nicht verhandelbar)

- **Keine Agenten im Repo oder Image:** keine Binaries, keine `.vsix` fremder Anbieter, keine Kopien fremder Installer-Skripte. Installiert wird immer zur Laufzeit von der offiziellen URL des Anbieters.
- **Nichts veröffentlichen:** Die CI baut und testet nur. Kein Push von Images in eine Registry, kein Veröffentlichen im Marketplace.
- **Keine Secrets:** nicht im Repo, nicht im Image, nicht in Logs. Zugangsdaten gehören in `.env` (nicht eingecheckt) oder in die Ablage des jeweiligen Tools.
- **Config wird geparst, nicht ausgeführt:** `agents-home.conf` niemals per `source` oder `eval` laden.
- **Config und Credentials getrennt:** `agents-home.conf` für Einstellungen, `.env` für Zugangsdaten.

## Code

- Bash-Skripte: `set -euo pipefail`, idempotent (mehrfach ausführbar), laufen als Nicht-root-Benutzer im Container.
- Nach jeder Skriptänderung prüfen: `bash -n` und `shellcheck`. Dockerfile mit `hadolint`.
- Plugin (`extension/`): Logik in reine TypeScript-Module ohne VS-Code-API auslagern, damit sie unit-testbar bleibt. Neue Funktionen nur mit Tests. Das JSON-Format von `status.sh --json` ist ein Vertrag – Änderungen nur mit angepassten Fixtures und Tests.
- Versionsabhängige Angaben (Befehle, Paketnamen, Features) an der offiziellen Doku prüfen und die Quelle in der Doku verlinken.

## Zusammenarbeit

- Arbeite in einem eigenen Branch: `agent/<agent-name>/<thema>`, z. B. `agent/claude/dockerfile`.
- Keine direkten Commits auf `main`, kein Merge. Änderungen kommen per Pull Request; Review und Merge macht ein Mensch.
- Bearbeite nur Dateien, die zu Deiner Aufgabe gehören. Bei Überschneidung mit einem anderen Agenten: nachfragen.
- Ungeprüfte Annahmen in der Doku als solche kennzeichnen. Nichts als „getestet“ markieren, was nicht wirklich gelaufen ist.
- Commit-Identität: kein Klarname und keine private Mailadresse in Commits.
