---
paths:
  - "**/*.cs"
  - "**/*.resx"
---

# Fehlercodes: gemeinsame Regeln

Gilt in allen Repositories für Fehlercodes, die Benutzende oder API-Clients zu sehen bekommen. Produktspezifische Ergänzungen stehen in den übrigen `error-codes-*.md`.

- Ein Fehlercode besteht nur aus Buchstaben und Ziffern, ohne Leerzeichen, Bindestrich, Unterstrich oder Punkt.
- Bestehende Fehlercodes nie ändern, auch wenn sie diesen Regeln nicht entsprechen. Nur der Meldungstext darf sich ändern.
- Ein Fehlercode wird an genau einer Codestelle erzeugt. Eine neue Codestelle bekommt einen neuen Code, auch bei ähnlicher Fehlersituation.
