# Ruhiger anmelden

🇬🇧 [English version](smoother-login.md)

Nach dem Anmelden ruckelte GNOME, kurz nachdem der Desktop erschien. Ein Teil davon war der Aufbau des Docks.

## Die Ursache

Das Dock wartete nach dem Laden der Erweiterung 0,25 Sekunden und baute sich dann auf. Beim Anmelden endet ungefähr da GNOMEs Startanimation. Der Aufbau von Symbolen und Anordnung hielt also ein Bild auf, das schon ganz zu sehen war.

## Die Änderung

1. **Nicht mehr fest warten:** Beim Anmelden entsteht das Dock, sobald seine Einstellungsdateien gelesen sind ([Pull Request 412](https://github.com/icedman/dash2dock-lite/pull/412)). In diesem Fork kommt es erst dran, wenn GNOME gerade nichts zu tun hat.
2. **Unsichtbar füllen:** Kommt in GNOME ein Symbol dazu, gestaltet GNOME oft auch dessen Nachbarn neu. Bei einem sichtbaren Dock summiert sich das. Deshalb wird es versteckt gefüllt.
3. **In kleinen Schritten zeigen:** Danach kommt ein Symbol nach dem anderen dazu, immer wenn GNOME gerade nichts zu tun hat. Dazwischen kann GNOME Bilder zeichnen.

Davon siehst du nichts, das Dock erscheint wie immer. Schaltest du die Erweiterung später ein, wird es genauso aufgebaut.

Der Code steht in [`extension.js`](../extension.js), [`dock.js`](../dock.js) und [`compat.js`](../compat.js).

## Was es bringt

Gemessen am 27. Dezember 2026 in einer getrennten Test-Sitzung mit GNOME 51.2 bei 2560x1600.

**Auf dem Desktop**, nur mit dieser Erweiterung, je 20 Anmeldungen. Gezählt sind Hänger von mehr als 28 ms:

| | Anmeldungen mit Hänger | Längster Hänger |
|---|---|---|
| Original | 13 von 20 | 113 ms |
| Dieser Fork | 0 von 20 | – |

**Beim Einblenden**, die längste Bildpause, mittlerer Wert aus je 15 Anmeldungen:

| | Nur Punkt 1 | Dieser Fork |
|---|---|---|
| Zusammen mit Blur my Shell | 74 ms | 30 ms |
| Zusammen mit vier anderen Erweiterungen | 125 ms | 90 ms |

Läuft nur das Dock, reicht im Test schon Punkt 1.

Auf einem MacBook Pro 13" 2020 mit Fedora 45, zusammen mit [derselben Idee für Blur my Shell](https://github.com/mordu646/blur-my-shell/blob/master/docs/smoother-login.de.md), war die Anmeldung mit dieser Fassung zuerst „deutlich smoother“. Ein kleiner Ruckler ist geblieben.

## Was nicht geklappt hat

Eine weitere Änderung sollte es noch runder machen und hat es verschlimmert.

- **Die Idee:** Auf dem MacBook baute sich das Dock erst rund 0,2 Sekunden nach dem Desktop auf, weil es hinter anderen Aufgaben warten musste. Also bekam es Vorrang, damit es vorher fertig ist.
- **Was passierte:** Bei drei von drei Anmeldungen gab es einen dicken Ruckler, genau wenn GNOME den Desktop herauszoomt. Vom Laden der Erweiterungen bis zum fertigen Desktop dauerte es 490 bis 640 ms statt rund 310 ms. Mit der Fassung davor war der Ruckler wieder deutlich schwächer.
- **Warum der Test es nicht zeigte:** In der Test-Sitzung ist weniger los, dort startete das Dock immer früh. Beide Fassungen sahen deshalb gleich aus. Außerdem haben wir Pausen vor dem fertigen Desktop zu leicht genommen: Mit [Settle](https://github.com/mordu646/settle-lockscreen) ist das Bild da schon hell und in Bewegung.
- **Die Folge:** Die Änderung ist hier wieder raus und [Pull Request 413](https://github.com/icedman/dash2dock-lite/pull/413) zurückgezogen. Neue Fassungen laufen jetzt erst auf einem echten Gerät, bevor wir sie anbieten.

## Die Nachteile

- **Die Arbeit verschwindet nicht.** Sie fällt je nach Rechner in GNOMEs Startanimation oder kurz danach. Beides kann weiter etwas ruckeln.
- **Pull Request 412 allein kann auch betroffen sein.** Damit baut sich das Dock ebenfalls während der Startanimation auf. Auf dem MacBook lief eine frühere Fassung davon besser als das Original, aber nur zusammen mit der Änderung an Blur my Shell.
- **Eine Garantie ist es nicht.** Ist der Rechner beim Anmelden stark beschäftigt, landet ein Teil trotzdem auf dem Desktop.
- **Das Füllen nutzt eine interne Funktion von GNOME** (`Dash._redisplay`). Fehlt sie einmal, baut sich das Dock auf wie mit Punkt 1 allein.

## Was getestet ist

- Die `icon-size` aus `config.json` gilt schon beim Anmelden. Das Dock ist so groß wie im Original und hat gleich viele Symbole.
- Aussehen, Position der Symbole und die Bewegung unter der Maus sind gleich wie vorher.
- Die Erweiterung aus- und einschalten, auch mitten im Aufbau.
- Sperren und Entsperren, bisher nur mit Punkt 1.
- **Nicht getestet:** mehrere Bildschirme, ein Dock an der Seite, automatisches Ausblenden, eine `docks`-Liste in `config.json` und GNOME 45 bis 50.

## Installieren

Das Paket ist für GNOME 45 bis 51, getestet ist aber nur 51 (Fedora 45). Die Anpassungen des Originals für GNOME 51 sind dabei.

```bash
curl -LO https://github.com/mordu646/dash2dock-lite/releases/download/v50.1-mordu.1/dash2dock-lite-mordu.zip
gnome-extensions install --force dash2dock-lite-mordu.zip
```

Ab- und wieder anmelden, dann:

```bash
gnome-extensions enable dash2dock-lite@icedman.github.com
```

- **Es ist eine Vorabversion.** Das Paket hat die Test-Sitzung bestanden, lief aber noch auf keinem echten Rechner. Der Code für die Anmeldung ist derselbe wie auf dem MacBook, neu sind hier die Anpassungen des Originals für GNOME 51.
- **Es ersetzt das Original.** Beide haben dieselbe Kennung, darum kann nur eins installiert sein. Deine Einstellungen bleiben.
- **Automatische Updates gibt es nicht.** Neue Fassungen stehen bei den [Releases](https://github.com/mordu646/dash2dock-lite/releases). Installierst du das Original neu, ersetzt es diese hier.
- **Entfernen:** `gnome-extensions uninstall dash2dock-lite@icedman.github.com`

---
Die Idee kam von Nic (mordu). Dash2Dock Animated ist von [icedman und Mitwirkenden](https://github.com/icedman/dash2dock-lite) und steht unter der [GPL-3.0](../LICENSE).
