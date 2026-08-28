# Phishing-Auge

**Betrug erkennt man an Details.** Phishing funktioniert ohne Hexerei: Ablenkung, Eile, ein
Detail im Absender, ein Link, der woandershin führt. Acht erfundene Nachrichten — keine echte
Marke, kein echter Absender — und die Aufgabe: die verdächtigen Stellen anklicken. Fehlalarme
zählen gegen dich, denn wer alles verdächtigt, hört auf, genau hinzusehen.

→ **[Blatt öffnen](https://ssims437.github.io/phishauge/)**

- **8 Nachrichten** — 5 Betrug, 3 sauber; klickbare Kandidaten-Stellen mit Bewertung in Echtzeit
- **Fehlalarme zählen** — saubere Stellen sehen täuschend echt aus (PDF-Anhang, Frist, Portal-Hinweis)
- **Auflösungsmodus** — jede Betrugsstelle mit Kategorie und Begründung: Absender, Zeitdruck,
  Link, Anhang, Geheimdaten, Umweg über Geld
- **Prüflauf** — das Modell gegen die Bewertungslogik, an drei Grenzfällen und einer Gegenprobe

## Was der Prüflauf zeigt

| Behauptung | Ergebnis |
|---|---|
| jede Nachricht trägt ihre Wahrheit im Modell | 8 Nachrichten (5 Betrug, 3 sauber) — 10 echte Betrugsstellen mit Kategorie und Begründung |
| perfekte Markierung = alle echten Stellen, 0 Fehlalarm | 10 von 10 gefunden, nichts angeklagt |
| leere Markierung übersieht alles Betrügerische | 0 Klicks: 10 von 10 übersehen |
| **alles Markieren zahlt Fehlalarme** | alle 3 sauberen Stellen fälschlich angeklagt — Panik ist keine Verteidigung |
| **Gegenprobe: die schwatzhafte Musterlösung** | eine Musterlösung, die jede Stelle verdächtigt, wird von derselben Logik beanstandet |

## Was mich das gekostet hat

**Das Modell war halb deklariert.** Die erste Fassung trug die Wahrheit („diese Nachricht ist
Betrug") nur an der Nachricht, nicht an den einzelnen Stellen — der Prüflauf meldete trocken
„0 echte Betrugsstellen". Und die ersten sauberen Nachrichten hatten gar keine klickbaren Stellen:
Fehlalarme waren unmöglich, das Spiel also eine Scheinsicherheit. Beides wurde sichtbar, weil der
Prüfstand zählt statt lobt — eine Übung, deren Bewertungslogik nichts misst, ist schlimmer als
keine.

**Was das Blatt nicht kann:** Es trainiert das Auge, nicht den Nachrichtenfluss — technische
Filter (SPF, DKIM, DMARC, Gateway-Warning-Tags) sieht man hier nicht, und gegen perfekt
geklonte Absenderseiten hilft nur der Weg zurück über die bekannte Adresse. Auch sind alle
Beispiele erfunden und deshalb harmloser als echte Kampagnen, die sich zu aktuellen Anlässen
schneiden.

## Technik

Eine einzelne HTML-Datei. Kein Build, keine Bibliothek, nichts verlässt den Browser, hell und dunkel.

## Die ganze Sammlung

Alle Blätter nach Feld geordnet, jedes mit eigenem Repo:
**[ssims437.github.io](https://ssims437.github.io/)**

## Lizenz

MIT
