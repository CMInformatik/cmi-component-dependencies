---
paths:
  - "**/dependencies.json"
  - "**/version.json"
  - "**/Directory.Packages.props"
  - "**/*.csproj"
  - "**/package.json"
  - "**/appsettings*.json"
---

# dependencies.json

Die `dependencies.json` beschreibt pro Version, womit eine Komponente läuft, und wird beim Kunden-Update ausgewertet. Falsche Angaben führen zu fehlerhaften Updates. Schema: https://github.com/CMInformatik/cmi-component-dependencies/blob/v1/schemas/component-v1.json

## Regeln

1. Die Datei liegt im Repo-Root, in Monorepos pro deploybarer Komponente (z. B. `cmi-metatool/server`), auf `develop` und den unterstützten Release-Branches.
2. Passe sie im selben PR an, wenn eine neue Version entsteht oder eine Laufzeit-Abhängigkeit dazukommt, wegfällt oder eine höhere Mindestversion braucht.
3. `versions`: ein Eintrag pro unterstützter Major.Minor-Version, neueste zuoberst. Erfasst wird, womit die Version technisch läuft, nicht, ob der Kunde dafür Support bekommt.
4. `repository`: GitHub-Repo, bei Monorepos mit Pfad (`cmi-metatool/server`). Die Versionsangabe ist Pflicht. Die Abhängigkeit steht nur beim Aufrufer.
5. `component`: SqlServer, Postgresql, Redis, S3, RabbitMq, AspNetCoreRuntime, VcRedist, DotNetFramework, Elasticsearch, Solr, Iis, NodeJs. Ohne Versionierung (z. B. S3) `version` weglassen. Fehlt eine Komponente: Issue oder PR auf cmi-component-dependencies.
6. `version`: `">= 4.3.6"` mindestens, `">= 8.19 < 9.1"` Bereich, `"~27.0.0"` nur Patches, `"^10.0"` gleiche Major.
7. `optional: true`: nicht nötig für den Grundbetrieb, aber wenn eingesetzt, gilt die Version.
8. `operatingModel`: `null`, ausser die Komponente läuft nur in OnPrem, Hybrid oder Cloud.
9. Nur direkte Laufzeit-Abhängigkeiten: keine NuGet- oder npm-Pakete, keine Build-Tools, nichts Transitives.
10. Mindestversionen nur, wenn belegt oder getestet. Keine Werte aus anderen Repos oder der Vorversion übernehmen. Fehlt der Beleg: nachfragen.
11. Vor dem PR validieren: `pipx run check-jsonschema --schemafile https://raw.githubusercontent.com/CMInformatik/cmi-component-dependencies/v1/schemas/component-v1.json dependencies.json`
