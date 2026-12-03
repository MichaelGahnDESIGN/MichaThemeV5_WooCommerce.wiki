# Installation

⚠️ Mach vor jeder Installation und vor jedem Update eine Sicherung von Shop und Datenbank. Probiere Neues zuerst in einem Test-Shop.

Du brauchst: WordPress ab 6.4, PHP ab 8.1, WooCommerce ab 8.0.

## Welche Datei?

| Datei | Wofür |
|---|---|
| `michatheme-v5-plugin-2.5.0.zip` | **Empfohlen.** Begleit-Plugin, das Theme ist mit dabei. |
| `michatheme-v5-woocommerce-2.5.0.zip` | Nur das Theme. |

Beide liegen im [Release v2.5.0](https://github.com/MichaelGahnDESIGN/MichaThemeV5_WooCommerce/releases/tag/v2.5.0).

Zu jeder ZIP-Datei gibt es eine Datei mit der Endung `.sha256` (Prüfsumme). So prüfst du auf dem Mac im Terminal, ob die Datei unverändert ist:

```
shasum -a 256 -c michatheme-v5-plugin-2.5.0.zip.sha256
```

Es muss `OK` erscheinen.

## Schritt für Schritt (mit Plugin)

1. WordPress öffnen: **Plugins, Installieren, Plugin hochladen**.
2. Die Plugin-ZIP wählen, installieren, aktivieren.
3. Es öffnet sich die Seite **Info**. Dort steht **Theme einrichten**. Es wird nichts von allein kopiert.
4. Theme noch nicht da? Haken „Ich habe ein Backup“ setzen, **Theme kopieren**, bestätigen. Danach **Theme aktivieren**.
5. Fertig. Die Einstellungen findest du unter **MGD Tools, MichaThemeV5**.

## Nur das Theme

**Design, Themes, Theme hinzufügen, Theme hochladen**, die Theme-ZIP wählen, aktivieren. Eingestellt wird dann im Customizer.
