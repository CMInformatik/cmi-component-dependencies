---
paths:
  - "docs/**/*.md"
  - "doc/**/*.md"
  - "*/docs/**/*.md"
  - "apps/*/docs/**/*.md"
---

# Betriebsdoku

## Zweck

Die Betriebsdoku auf dokumentation.cmi.ch ist öffentlich, richtet sich an Kunden, Partner und Betrieb ausserhalb von CMI und ist darum einheitlich neutral formuliert.

## Geltungsbereich

1. Gilt für Doku-Ordner, aus denen Doku für Lesende ausserhalb von CMI entsteht, z. B. `docs/`, `server/docs/`, `apps/*/docs/`.
2. Gilt nicht für Guidance für Agents wie `docs/context/` und `docs/structure/`. Dort gilt `sprache-artefakte.md`.

## Regeln

1. Sprich die Lesenden nicht an: keine «du»-Form, keine «Sie»-Form. Diese Regel geht der «du»-Form aus `sprache-artefakte.md` vor.
2. Formuliere im Sachstil, mit Passiv oder Infinitiv, z. B. «Den Origin in `AllowedOrigins` ergänzen.» oder «Die Felder werden im Designer festgelegt.»
3. Ziehe das Passiv der aktiven Form vor, wo diese eine Anrede bräuchte.
4. Zitiere Oberflächentexte so, wie die Oberfläche sie zeigt, auch wenn sie eine Anrede enthalten, z. B. «Ihre Outlook-Version unterstützt die Ablage nicht.».
5. Beschreibe bei einer behobenen Sicherheitslücke nur die Handlung, die der Betrieb ausführen muss, ohne Begründung und ohne früheren Zustand («bisher», «nicht mehr», «nur noch»). Lücke, Endpoints, Parameter und Angriffsweg bleiben ungenannt, auch im Changelog. Verlangt die Behebung keine Handlung, entfällt der Eintrag. Funktionsänderungen und Breaking Changes ohne Sicherheitsbezug werden weiterhin dokumentiert.

## Richtig und falsch

1. Richtig: «Im Designer werden Felder ein- oder ausgeblendet.» / Falsch: «Im Designer blendest du Felder ein oder aus.»
2. Richtig: «Den CMI Server Service neu starten.» / Falsch: «Starten Sie den CMI Server Service neu.»
3. Richtig: «Nach dem Update den CMI Server Service neu starten.» / Falsch: «Bisher war der Benutzerexport ohne Anmeldung erreichbar. Nach dem Update den CMI Server Service neu starten.»
