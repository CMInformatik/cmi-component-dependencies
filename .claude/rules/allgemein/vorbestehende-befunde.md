# Vorbestehende Befunde

## Zweck

Wir hinterlassen die Codebase besser, als wir sie angetroffen haben. Ein Befund verschwindet nicht, weil er schon vor dem PR bestand.

## Geltungsbereich

1. Gilt beim Umsetzen, beim Review und beim Beantworten von Review-Kommentaren.
2. Gilt für Befunde in Dateien, die der PR ändert, und im Ablauf, den er ändert. Dateien ohne Bezug zur Änderung fasst ein PR weiterhin nicht an.

## Regeln

1. Vorbestehend ist eine Einordnung, kein Grund zum Weglassen oder Ablehnen. Melde und beantworte einen vorbestehenden Befund wie jeden anderen.
2. Behebe einen vorbestehenden Befund im selben PR, wenn er in einer geänderten Datei oder im geänderten Ablauf liegt.
3. Sprengt die Behebung den PR nachweisbar, nenne den Umfang (Dateien, Tests, Risiko) und ein Folge-Ticket. Ohne Folge-Ticket ist Vertagen eine Ablehnung und braucht eine fachliche Begründung.
4. Belege die Einordnung am Basis-Stand, z. B. mit `git show <basis>:<pfad>`. Ohne Beleg ist vorbestehend nur eine Behauptung.
5. Ein Review filtert vorbestehende Befunde nicht still weg. Es markiert sie als vorbestehend und stuft sie nach ihrer Wirkung ein, nicht nach ihrem Alter.
