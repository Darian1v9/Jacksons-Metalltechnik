# Jacksons – Ingenieurbüro für Metalltechnik · Website

Statische Website (HTML/CSS/JS, kein Build-Schritt) für Jacksons – Ingenieurbüro für Metalltechnik.
Design: modern & schlicht, abgeleitet vom Logo – Anthrazit, Stahlgrau, Kupfer (`#aa5438`), Winkel-Motiv aus der Bildmarke.

## Logo

`assets/logo/` enthält Bildmarke und Schriftzug als Vektor (SVG), je in einer Version für helle (`-dark`) und dunkle Hintergründe (`-light`).
Quelle: „Schriftzug und Logo – neu.pdf“, Variante JACKSONS in Kupfer.

## Seiten

| Datei | Inhalt |
|---|---|
| `index.html` | Home: Hero, Was wir tun, Leistungen, Ablauf, Zitat, Werkstoffe, CTA |
| `leistungen.html` | 6 Leistungen im Detail mit Unternavigation + Ausführung |
| `ueber-uns.html` | Geschichte, Kennzahlen, Werte, Inhaber |
| `kontakt.html` | Kontaktdaten + Formular (Name, E-Mail, Telefon, Nachricht) |
| `impressum.html`, `datenschutz.html` | Rechtstexte (Vorlagen) |

## Online stellen (GitHub Pages)

1. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, Ordner `/ (root)` → Save.
2. Nach ca. 1 Minute ist die Seite unter `https://darian1v9.github.io/Jacksons-Metalltechnik/` erreichbar.
3. Eigene Domain: unter Settings → Pages „Custom domain“ eintragen und beim Domain-Anbieter einen CNAME auf `darian1v9.github.io` setzen.

## Kontaktformular aktivieren (Web3Forms, kostenlos)

1. Auf <https://web3forms.com> die E-Mail-Adresse von Jackson eintragen → Access Key kommt per Mail.
2. In `kontakt.html` den Wert `HIER-WEB3FORMS-ACCESS-KEY-EINTRAGEN` durch den Key ersetzen.
3. Testanfrage schicken – fertig. Bis dahin zeigt das Formular einen Hinweis statt zu senden.

## Schriften

Die Schrift (Manrope – Open Font License) wird lokal aus `assets/fonts/manrope-variable.woff2` geladen
(DSGVO-konform, keine Verbindung zu Google).

Hochladen auf GitHub: Repo → *Add file → Upload files* → Datei in den Ordner `assets/fonts/` ziehen
(Pfad oben im Upload-Dialog eintippen). Fehlen die Dateien, greift automatisch eine Systemschrift.

## Vor dem Livegang ersetzen (Checkliste)

Alle Platzhalter sind im Code mit `class="ph"` markiert (leicht kupferfarben hinterlegt).
Suche nach `class="ph"` findet alle Stellen.

- [ ] Adresse, Telefon, E-Mail (in jeder Seite im Footer + Kontakt)
- [ ] Inhabername, Berufsbezeichnung, Werdegang (`ueber-uns.html`)
- [ ] Kennzahlen: Jahre Erfahrung, Projekte, Mitarbeiter (`ueber-uns.html`)
- [ ] Einzugsgebiet „Musterstadt und Umgebung“ (`ueber-uns.html`)
- [ ] Erreichbarkeit / Öffnungszeiten (`kontakt.html`)
- [ ] Impressum: USt-ID, Berufsbezeichnung, ggf. Ingenieurkammer
- [ ] Datenschutz: Stand-Datum, Web3Forms-Anbieterangaben – rechtlich prüfen lassen
- [ ] Web3Forms Access Key
- [ ] Wenn alles ersetzt ist: CSS-Regel `.ph { … }` in `assets/css/style.css` löschen

## Bilder tauschen

Platzhalter liegen in `assets/img/*.svg`. Echte Fotos (JPG/WebP, ca. 1600–2000 px breit) einfach
in `assets/img/` legen und im HTML die Endung anpassen, z. B. `hero.svg` → `hero.jpg`.

| Datei | Verwendung |
|---|---|
| `hero.svg` | Startseite, großes Hintergrundbild (Werkstatt/Schweißen) |
| `intro.svg` | Startseite „Was wir tun“ (Hochformat 4:5) |
| `konstruktion`, `statik`, `gelaender`, `tore`, `balkone`, `stahlbau` | Leistungsseite (16:10) |
| `werkstatt.svg` | Zitat-Band + Kopfbild Leistungen |
| `team.svg` | Kopfbild Über uns |
| `inhaber.svg` | Portrait Inhaber (Hochformat 4:5) |
| `karte.svg` | Kontakt (Anfahrtskarte/Foto) |
