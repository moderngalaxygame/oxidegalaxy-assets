# Oxide Galaxy · Assets

Bild-Assets für das Spiel **Oxide Galaxy** ([moderngalaxygame/moderngalaxygame](https://github.com/moderngalaxygame/moderngalaxygame)).
Das Repository ist öffentlich; das Spiel lädt die Bilder **direkt von hier**. Es gibt keinen Build,
keine Workflows und keinen Veröffentlichungsschritt: Neue oder geänderte Motive werden als Dateien
abgelegt und per Commit veröffentlicht. Alle Dateien liegen direkt im Git (kein Git-LFS), damit
normale HTTP-Abfragen die Bilder unverändert ausliefern.

## Aufbau

| Pfad | Inhalt | Verwendung |
| --- | --- | --- |
| [assets/art](assets/art) | 107 SVG-Container mit je einem eingebetteten JPEG | Katalog-Art des Spiels (Pfade = Spielkatalog) |
| [assets/orion](assets/orion) | 65 WebP-Exporte, 48 Icons, Signet, Sprite, Manifest, Galerie | Orion-Oberfläche des Spiels |
| `assets/orion/sources`, `assets/orion/examples` | 7 Quelltafeln, 1 Beispielbild | Quellen/Archiv, nicht für das Spiel |
| [assets/orion/index.html](assets/orion/index.html) | Offline-Galerie zur Vorschau | nur Vorschau, keine Spielressource |

### `assets/art/` – Katalog-Art

Die Pfade entsprechen dem Spielkatalog, z. B. `assets/art/buildings/metal_mine.svg`,
`assets/art/planets/planet-desert.svg` oder `assets/art/panoramas/moon.svg`.

| Ordner | Motive |
| --- | ---: |
| buildings | 20 |
| research | 29 |
| ships | 20 |
| defense | 16 |
| resources | 5 |
| planets | 10 |
| panoramas | 7 |

### `assets/orion/` – Orion-Oberfläche

| Verzeichnis | Anzahl | Format |
| --- | ---: | --- |
| planets | 16 (12 Planeten, 4 Monde) | WebP mit Transparenz |
| avatars | 16 | WebP |
| alliances | 9 | WebP mit Transparenz |
| backgrounds | 3 | WebP |
| banners | 12 | WebP |
| resources | 9 | WebP mit Transparenz |
| icons | 48 | SVG |
| brand | 1 (`oxide.svg`) | SVG |

- [manifest.json](assets/orion/manifest.json) listet jedes Motiv mit `id`, `group`, `file` (relativ zu
  `assets/orion/`), `width` und `height`; die Kombination aus `group` und `id` ist eindeutig.
- [sprite.svg](assets/orion/sprite.svg) ist eine Symbolsammlung für `<use>`-Referenzen.
- `backgrounds/`: `lobby`, `orion` und `starmap` sind für Lobby, Spieloberfläche und Sternenkarte
  vorgesehen; die linke Seite der Banner bietet Platz für den Seitentitel.

### Namensregel `_2`

Orion-Motive liegen als WebP (Spielvariante) und als PNG-Quelle vor. Wo beide denselben Namen hätten,
behält die **WebP**-Datei den Namen (`planets/desert.webp`), die PNG-Quelle bekommt den Postfix `_2`
(`planets/desert_2.png`). Das Spiel lädt ausschließlich die Dateien ohne `_2`.

## Direktzugriff aus dem Spiel

Das Repository ist öffentlich, ein Token ist nicht nötig. Basis-URL für den Branch `main`:

```text
https://raw.githubusercontent.com/moderngalaxygame/oxidegalaxy-assets/main/
```

Beispiele:

```text
https://raw.githubusercontent.com/moderngalaxygame/oxidegalaxy-assets/main/assets/orion/planets/desert.webp
https://raw.githubusercontent.com/moderngalaxygame/oxidegalaxy-assets/main/assets/orion/sprite.svg
https://raw.githubusercontent.com/moderngalaxygame/oxidegalaxy-assets/main/assets/art/buildings/metal_mine.svg
```

Für stabile Caches und reproduzierbare Stände den Commit statt `main` in die URL schreiben
(`.../oxidegalaxy-assets/<commit>/assets/...`). Als CDN-Spiegel geht auch jsDelivr:
`https://cdn.jsdelivr.net/gh/moderngalaxygame/oxidegalaxy-assets@main/assets/...`.

Hinweise für die Einbindung:

- `raw.githubusercontent.com` liefert `Cache-Control: max-age=300`; jsDelivr cached länger.
- `manifest.json` im Frontend-Build einlesen und die relative `file`-Angabe mit der Basis-URL verbinden.
- Das SVG-Sprite für `<use href="...#warning">` von derselben Origin wie die Seite ausliefern
  (Datei in den Spiel-Build übernehmen); Icons lassen sich sonst direkt als `<img>` laden.
- Die CSP des Spiels muss die Asset-Origin für Bilder erlauben (`img-src`), bei `fetch` auf
  `manifest.json` zusätzlich `connect-src`.
- Keine Secrets oder privaten Daten in diesem Repository ablegen.
