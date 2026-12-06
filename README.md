# Screen Session Picker

**Interaktives Terminal-Menü zum Auflisten und Verbinden mit laufenden GNU-screen-Sitzungen.**

![Bash](https://img.shields.io/badge/Bash-4%2B-7A2332?style=flat-square)
![Linux](https://img.shields.io/badge/System-Linux-26272B?style=flat-square)
![dialog](https://img.shields.io/badge/Oberfläche-dialog-26272B?style=flat-square)
![Lizenz](https://img.shields.io/badge/Lizenz-MIT-26272B?style=flat-square)

## Nutzen

Kein `screen -ls` und kein Abtippen von Prozess-IDs mehr: `screens` starten, Sitzung mit den Pfeiltasten auswählen und direkt verbinden. Nach dem Trennen (`Strg+A`, `D`) erscheint wieder das Menü.

## Funktionen

- Listet alle laufenden screen-Sitzungen, sortiert nach Prozess-ID
- Navigation mit den Pfeiltasten über `dialog`
- Rückkehr ins Menü nach dem Trennen einer Sitzung
- Wartet sauber, wenn keine Sitzung läuft
- Optionales Farbschema über eine eigene `dialogrc`

## Installation

```bash
sudo apt install screen dialog
sudo cp bin/screens /usr/local/bin/screens
sudo chmod +x /usr/local/bin/screens
# optionales Farbschema
sudo cp etc/dialogrc /etc/dialogrc
```

## Verwendung

```bash
screens
```

Beenden mit `Strg+C`.

> **Hinweis:** Das Skript liest die Sitzungen aus `/var/run/screen/S-root/` und ist daher für den Betrieb als **root** gedacht. Für andere Benutzer den Pfad in `bin/screens` anpassen.

## Lizenz

Veröffentlicht unter der [MIT-Lizenz](LICENSE).

---

<sub>Entwickelt von Hamza ([gh-hamza](https://github.com/gh-hamza))</sub>
