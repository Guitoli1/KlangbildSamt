# Klangbild Samt

Resonanz-Glätter: findet schrille, näselnde oder dröhnende Stellen selbst und senkt sie nur ab, solange sie herausstechen.
Gut für Gesang, Becken, verzerrte Gitarren und hallige Aufnahmen.
Audio Unit für Logic Pro (außerdem VST3 und Standalone), gebaut mit [JUCE](https://juce.com).

![Klangbild Samt](docs/screenshot.png)

## Bedienung

| Element | Wirkung |
|---|---|
| **Stärke** | wie früh und wie kräftig eingegriffen wird |
| **Feinheit** | breite, weiche Absenkungen ↔ schmale Kerben |
| **Von / Bis** | Arbeitsbereich (im Fenster hell unterlegt) |
| **Tempo** | träge (für Raumklang) ↔ flink (für Anschläge und Becken) |
| **Höchstens** | tiefste erlaubte Absenkung, 2 bis 24 dB |
| **Mischung** | Anteil des bearbeiteten Klangs |
| **Abhören** | *NUR ABGESENKTES*: du hörst nur, was herausgenommen wird – praktisch zum Einstellen |
| **Ausgang** | ±12 dB |

Das Fenster zeigt den Klang und von oben in Rot die Absenkungen.

**Tipps:** Zuerst ABHÖREN einschalten, Von und Bis eingrenzen, bis nur noch das Störende zu hören ist, dann zurückschalten.
Vor Kompressor und Hall einsetzen. Das Plugin verzögert um etwa 43 ms (bei 48 kHz); Logic gleicht das beim Mischen aus,
zum Einspielen bitte ausschalten.

### Presets
Standard · Gesang (schrille Stellen) · Gesang (näselnd und eng) · Verzerrte Gitarre · Becken und Hi-Hat · Akustikgitarre · Bass · Raum · Mix · Rettung

## Installation in Logic Pro

Am einfachsten über den [Klangbild-Installer](https://github.com/Guitoli1/KlangbildInstaller):

```bash
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Selbst bauen

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```
