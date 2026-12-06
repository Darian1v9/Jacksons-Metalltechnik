# Jacksons Metalltechnik – Website

Statische Website (HTML/CSS/JS, kein Build-Schritt) für Jacksons Metalltechnik.
Design: modern & schlicht, Farbwelt Schwarz / Weiß / Messing.

## Seiten

| Datei | Inhalt |
|---|---|
| `index.html` | Home: Hero, Was wir tun, Leistungen, Ablauf, Zitat, Werkstoffe, CTA |
| `leistungen.html` | 6 Leistungen im Detail mit Unternavigation + Oberflächen |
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

Die Schriften (Manrope, Cormorant Garamond – Open Font License) werden lokal aus `assets/fonts/` geladen
(DSGVO-konform, keine Verbindung zu Google). Benötigt werden:

- `assets/fonts/manrope-variable.woff2`
- `assets/fonts/cormorant-garamond-500.woff2`
- `assets/fonts/cormorant-garamond-500-italic.woff2`

Hochladen auf GitHub: Repo → *Add file → Upload files* → Dateien in den Ordner `assets/fonts/` ziehen
(Pfad oben im Upload-Dialog eintippen). Fehlen die Dateien, greift automatisch eine Systemschrift.

## Vor dem Livegang ersetzen (Checkliste)

Alle Platzhalter sind im Code mit `class="ph"` markiert (leicht messingfarben hinterlegt).
Suche nach `class="ph"` findet alle Stellen.

- [ ] Adresse, Telefon, E-Mail (in jeder Seite im Footer + Kontakt)
- [ ] Inhabername, Meistertitel, Werdegang (`ueber-uns.html`)
- [ ] Kennzahlen: Jahre Erfahrung, Projekte, Mitarbeiter (`ueber-uns.html`)
- [ ] Einzugsgebiet „Musterstadt und Umgebung“ (`ueber-uns.html`)
- [ ] Erreichbarkeit / Öffnungszeiten (`kontakt.html`)
- [ ] Impressum: USt-ID, Handwerkskammer, Betriebsnummer
- [ ] Datenschutz: Stand-Datum, Web3Forms-Anbieterangaben – rechtlich prüfen lassen
- [ ] Web3Forms Access Key
- [ ] Logo (aktuell Wortmarke „J“ im Messing-Rahmen + Schriftzug)
- [ ] Wenn alles ersetzt ist: CSS-Regel `.ph { … }` in `assets/css/style.css` löschen

## Bilder tauschen

Platzhalter liegen in `assets/img/*.svg`. Echte Fotos (JPG/WebP, ca. 1600–2000 px breit) einfach
in `assets/img/` legen und im HTML die Endung anpassen, z. B. `hero.svg` → `hero.jpg`.

| Datei | Verwendung |
|---|---|
| `hero.svg` | Startseite, großes Hintergrundbild (Werkstatt/Schweißen) |
| `intro.svg` | Startseite „Was wir tun“ (Hochformat 4:5) |
| `gelaender`, `treppen`, `tore`, `balkone`, `stahlbau`, `reparatur` | Leistungsseite (16:10) |
| `werkstatt.svg` | Zitat-Band + Kopfbild Leistungen |
| `team.svg` | Kopfbild Über uns |
| `inhaber.svg` | Portrait Inhaber (Hochformat 4:5) |
| `karte.svg` | Kontakt (Anfahrtskarte/Foto) |
