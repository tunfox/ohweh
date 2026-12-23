# OhWeh

*Früher „OHNO!“ unter tunfox.github.io/Ohno – alte Links leiten hierher weiter.*

Ablegespiel für 1–8 Personen an **einem** Handy (Pass-and-Play) – allein gegen Bots oder reihum, freie Plätze übernehmen Bots; Ansagen und Sprüche in Deutsch, Englisch, Spanisch und Französisch. Zwei Kartendesigns: **Bauhaus** und **Jung**, Farbsymbole für Menschen mit Rot-Grün-Schwäche.

**Spielen:** https://tunfox.github.io/ohweh/

Auf der Startseite auf **„Auf den Home-Bildschirm“** tippen: Android installiert OhWeh direkt als App, auf dem iPhone zeigt der Knopf die drei Schritte in Safari. Danach startet das Spiel wie eine App – auch offline.

**Weitergeben:** „Spiel teilen“ auf der Startseite, im Menü und nach jeder Runde zeigt einen QR-Code zum Abscannen. Er ist fest eingebaut und funktioniert deshalb auch offline. „Link teilen“ öffnet das Teilen-Menü des Handys (AirDrop, Quick Share, Messenger).

## Mehrere Geräte

Ein Gerät ist der **Tisch** (z. B. ein iPad): Es zeigt Zieh- und Ablagestapel, wer dran ist und wie viele Karten jeder hat, und spricht die Ansagen. Alle anderen treten per **QR-Code oder Raumcode** mit ihrem Handy bei – iPhone und Android gemischt, bis zu 8 Spieler, auch mehrere pro Handy, freie Plätze mit Bots.
Die Verbindung läuft direkt zwischen den Geräten (WebRTC), vermittelt über den kostenlosen PeerJS-Dienst – dafür braucht jedes Gerät beim Verbinden kurz Internet (z. B. über den Hotspot des Tisch-Geräts).
**Kein Gast-WLAN:** Gast- und Hotel-WLANs trennen die Geräte meist voneinander (Client-Isolation), dann kommt keine Verbindung zustande. Stattdessen Heim-WLAN, mobile Daten oder den Hotspot des Tisch-Geräts nutzen.

**Ohne Internet koppeln (Beta):** Für Funkloch, Flugmodus oder Ausland ohne Daten. Im Reiter „Mehrere Geräte“ den Schalter „Ohne Internet koppeln“ einschalten. Das neue Handy zeigt einen QR-Code, der Tisch scannt ihn und zeigt einen Antwort-Code, den das Handy scannt. Jedes schon verbundene Handy kann weitere Handys koppeln („Weiteres Handy verbinden“). Voraussetzungen: alle im selben WLAN oder im Hotspot des Tisch-Geräts, Kamera auf beiden Geräten, OhWeh vorher einmal online geöffnet. Technisch: WebRTC direkt im lokalen Netz, die Verbindungsdaten laufen per QR-Code statt über einen Server.

## Anleitung und Vergleich

Spielanleitung mit FAQ: [Deutsch](https://tunfox.github.io/ohweh/anleitung/) · [English](https://tunfox.github.io/ohweh/en/how-to-play/) · [Español](https://tunfox.github.io/ohweh/es/como-jugar/) · [Français](https://tunfox.github.io/ohweh/fr/regles/)

Vergleich mit UNO!™-App und Four Colors: [Deutsch](https://tunfox.github.io/ohweh/vergleich/) · [English](https://tunfox.github.io/ohweh/en/comparison/) · [Español](https://tunfox.github.io/ohweh/es/comparativa/) · [Français](https://tunfox.github.io/ohweh/fr/comparatif/)

Das Spiel startet in der Sprache des Browsers; `?lang=de|en|es|fr` wählt sie fest, `#ein-handy` bzw. `#mehrere` öffnet den passenden Reiter.

## Datenschutz

Die Seite zählt Aufrufe und Spielstarts anonym mit [GoatCounter](https://www.goatcounter.com). Nach Angabe von GoatCounter werden dabei keine IP-Adressen oder anderen personenbezogenen Daten gespeichert, nur zusammengefasste Zahlen. Gezählt wird nur auf tunfox.github.io, nicht in Kopien des Spiels.

## Lizenz

© 2026 tunfox – lizenziert unter [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de), vollständiger Text in [LICENSE](LICENSE).
Teilen und Bearbeiten erlaubt, auch kommerziell, wenn „tunfox“ genannt, die Lizenz verlinkt und auf Änderungen hingewiesen wird.

Namensnennung bitte so: **„OhWeh von tunfox, CC BY 4.0“** mit Link zur Lizenz.

Nicht von dieser Lizenz erfasst: die Schriften Jost, Outfit und Bowlby One (SIL Open Font License 1.1, geladen über Google Fonts) sowie die Bibliotheken qrcode-generator (© 2009 Kazuhiko Arase, MIT-Lizenz, im Spiel eingebettet, Lizenztext im Quelltext), jsQR (© Cosmo Wolfe, Apache-2.0, in `qrscan.js`, nur für die Offline-Kopplung) und PeerJS (MIT-Lizenz, nur im Mehrgeräte-Modus aus dem Netz geladen).
