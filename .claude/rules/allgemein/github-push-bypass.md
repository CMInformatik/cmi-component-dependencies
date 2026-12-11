---
paths:
  - ".github/**"
---

# Push-Sperre für .github/

## Zweck

Das Org-Ruleset «CI Manager Only» lehnt jeden Push ab, der Dateien unter `.github/` ändert, damit kein ungeprüfter Workflow läuft. Ein CI Manager gibt einen solchen Push per Bypass-Antrag frei.

## Regeln

1. Pushe normal, auch wenn du die Ablehnung erwartest. Erst die Ablehnung liefert den Link zum Bypass-Antrag (`…/exemptions/new/…`). Hänge an diesen Push keine weiteren Befehle wie `gh pr create`.
2. Gib der Entwickler:in den Link aus der letzten Ablehnung und schlag eine Begründung in einem Satz vor. Den Antrag stellt sie im Browser, du kannst ihn nicht stellen.
3. Ändere den Branch nicht, bis die Freigabe da ist, und pushe danach dieselben Commits erneut.
4. Zeigt die API beim Ruleset keine Bypass-Akteure (`bypass_actors: null`), ist der Antrag trotzdem möglich. Schlag keinen Umweg vor, auch nicht das Deaktivieren eines Repo-Rulesets.
