# Stand an das Release-Portal melden

Jedes Komponenten-Repository meldet seinen Stand einmal pro Nacht an das CMI Release-Portal: das letzte offizielle
Release, die Commits seither und den Inhalt von `dependencies.json` auf dem Standardbranch. Das Portal holt nichts auf
GitHub und hat keinen Zugang dorthin. Öffentlich wird eine neue Version erst, wenn die Redaktion sie freigibt.

## Einrichten

Lege im Komponenten-Repository `.github/workflows/releaseportal-report.yml` auf dem Standardbranch an:

```yaml
name: Release-Portal melden

on:
  schedule:
    - cron: "23 1 * * *"
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  report:
    uses: CMInformatik/cmi-component-dependencies/.github/workflows/report.yml@report-v1
    with:
      portal-url: ${{ vars.RELEASEPORTAL_URL }}
```

Die Adresse steht in der Organisationsvariable `RELEASEPORTAL_URL`, zum Beispiel `https://portal.example.ch`. Sie ist nicht
geheim und zugleich die Zielgruppe des OIDC-Tokens; im Portal steht derselbe Wert unter `RepositoryReports:Audience`.

Wähle für den `cron` eine eigene Minute, damit nicht alle Repositories gleichzeitig melden. Ein Secret braucht es nicht.

Liegen mehrere Komponenten im Repository, nenne je Zeile den Pfad, unter dem ihre `dependencies.json` liegt:

```yaml
    with:
      portal-url: ${{ vars.RELEASEPORTAL_URL }}
      components: |
        server
        web
```

Hat jede Komponente eigene Releases, folgt nach dem Pfad der Anfang ihrer Tags. Gemeldet wird dann die höchste Version
mit diesem Anfang:

```yaml
      components: |
        apps/word-add-in cmi-word-v
```

## Regeln

1. Ein Tag endet auf eine Version wie `5.2.11`, davor darf `v`, `v.` oder `v-` stehen. Sonst bricht der Lauf ab.
2. Vorabversionen und Entwürfe zählen nicht.
3. Weist das Portal die Meldung ab, schlägt der Lauf fehl und nennt den Grund.

## Sicherheit

- GitHub stellt dem Lauf ein OIDC-Token aus, das nur kurz und nur für die genannte Adresse gilt. Auf
  GitHub berechtigt es zu nichts.
- Das Portal nimmt nur Meldungen an, deren Token diesen Workflow am Tag `report-v1` nennt. Wer den Workflow oder den Tag
  ändern kann, kann für jedes Repository melden. Änderungen brauchen darum eine Review mit Codeowner, und ein Ruleset
  schützt den Tag vor Verschieben und Löschen.
- Eine Änderung mit neuem Verhalten bekommt einen neuen Tag (`report-v2`), den das Portal vorher einträgt.
