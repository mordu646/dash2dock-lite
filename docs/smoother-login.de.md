# Ruhiger anmelden

🇬🇧 [English version](smoother-login.md)

Nach dem Anmelden ruckelte GNOME, kurz nachdem der Desktop erschien. Ein Teil davon war der Aufbau des Docks.

## Die Ursache

Das Dock wartete nach dem Laden der Erweiterung 0,25 Sekunden und baute sich dann auf. Beim Anmelden endet ungefähr da GNOMEs Startanimation. Der Aufbau von Symbolen und Anordnung hielt also ein Bild auf, das schon ganz zu sehen war.

## Die Änderung

Beim Anmelden entsteht das Dock jetzt, sobald seine Einstellungsdateien gelesen sind. Der Bildschirm wird dann noch aus dem Dunkeln eingeblendet, und ein Hänger fällt weniger auf. Schaltest du die Erweiterung später ein, ist alles wie vorher.

Der Code steht in [`extension.js`](../extension.js) und [`compat.js`](../compat.js).

## Was es bringt

Gemessen in einer getrennten Test-Sitzung mit GNOME 51.2 bei 2560x1600, nur mit dieser Erweiterung, je fünf Anmeldungen. Gezählt sind Bildpausen von mehr als 33 ms ab kurz vor dem Desktop:

| | Anmeldungen mit Pause | Längste Pause |
|---|---|---|
| Original | 5 von 5 | 90 ms |
| Dieser Fork | 0 von 5 | – |

Auf einem MacBook Pro 13" 2020 mit Fedora 45 lief eine frühere Fassung dieser Änderung zusammen mit [derselben Idee für Blur my Shell](https://github.com/mordu646/blur-my-shell/blob/master/docs/smoother-login.de.md). Ein Ruckler war noch da, aber deutlich angenehmer als vorher.

## Die Nachteile

- **Die Arbeit verschwindet nicht.** Sie fällt in das Einblenden aus dem Dunkeln, das dadurch stärker ruckeln kann.
- **Mit mehreren Erweiterungen passt sie nicht immer dort hinein.** Die Zahlen für beide zusammen stehen in der [Doku zu Blur my Shell](https://github.com/mordu646/blur-my-shell/blob/master/docs/smoother-login.de.md).

## Was getestet ist

- Die `icon-size` aus `config.json` gilt schon beim Anmelden. Das Dock ist so groß wie im Original und hat gleich viele Symbole.
- Die Erweiterung während des Starts ausschalten, später aus- und einschalten, Sperren und Entsperren.
- **Nicht getestet:** mehrere Bildschirme, eine `docks`-Liste in `config.json` und GNOME 45 bis 50.

## Installieren

Diese Fassung nennt GNOME 51 noch nicht. Dort lädt GNOME sie nur, wenn die Versionsprüfung aus ist, und das gilt dann für alle deine Erweiterungen:

```bash
gsettings set org.gnome.shell disable-extension-version-validation true
```

Du brauchst `git`, `make` und `glib2-devel`. `make install` ersetzt ein installiertes Dash2Dock Animated:

```bash
git clone https://github.com/mordu646/dash2dock-lite.git
cd dash2dock-lite
make install
```

Danach ab- und wieder anmelden.

---
Die Idee kam von Nic (mordu). Dash2Dock Animated ist von [icedman und Mitwirkenden](https://github.com/icedman/dash2dock-lite) und steht unter der [GPL-3.0](../LICENSE).
