---
name: handwerker-website
description: >
  Erstelle professionelle, echte Websites für lokale Dienstleister (Handwerker, Bauunternehmen,
  Restaurants, Friseure, Reinigungsfirmen) — als separate HTML/CSS/JS-Dateien, die der Kunde
  direkt bearbeiten kann. Nutze diesen Skill IMMER wenn der Nutzer eine Website für ein lokales
  Unternehmen oder einen Handwerksbetrieb erstellen soll, auch wenn er nur schreibt "Mach eine
  Website für [Branche] in [Stadt]". Dieser Skill verhindert typische KI-Website-Fehler
  (Emojis, Fake-Statistiken, zu viele abgerundete Ecken, immer schwarz/gold) und sorgt dafür,
  dass das Ergebnis wie eine echte Agentur-Website aussieht.
---

# Handwerker-Website Skill

## Schritt 1: Input verstehen
Frag einmalig kurz nach:
- Bilder/Videos vorhanden?
- Wunschfarbe oder Logo?
- Welche Seiten? (Standard: Hero, Leistungen, Über uns, Kontakt)
Wenn keine Antwort: direkt mit Branche-Defaults loslegen.

## Schritt 2: Branche → Referenz
Passende Referenz aus diesem Dokument weiter unten laden.

## Schritt 3: Dateistruktur
Immer separate Dateien:
- index.html
- style.css
- script.js
- assets/ (mit Bild-Platzhaltern und Kommentaren)

Beispiel Kommentar:
<!-- BILD ERSETZEN: Hero-Foto (Empfehlung: 1920x1080px) -->

## Schritt 4: Designregeln

NIEMALS ERLAUBT:
- Emojis im Website-Inhalt
- Fake-Statistiken ("100% Zufriedenheit", "500+ Kunden")
- Border-radius über 8px auf Karten
- Gradient-Blobs oder Glassmorphism
- "Wir sind Ihr Partner für..." als Hauptaussage
- Immer Schwarz + Gold
- Zentrierter Text überall
- Zu viele Schriftgrößen

IMMER ANWENDEN:
- Scroll-Animationen (IntersectionObserver) auf allen Sektionen
- Farben passend zur Branche
- Eine Schrift für Headlines, eine für Fließtext
- Echte Texte (Ortsname, Gründungsjahr, echter Service)
- Navigation: max. 5 Punkte, sticky, Hamburger-Menü mobile
- CTA-Button in Navbar und Hero
- Footer mit Adresse, Telefon, Öffnungszeiten, Impressum-Link

## Schritt 5: Animations-Standard (script.js)

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) entry.target.classList.add('visible');
  });
}, { threshold: 0.15 });
document.querySelectorAll('.animate').forEach(el => observer.observe(el));
```

CSS:
```css
.animate { opacity: 0; transform: translateY(30px); transition: opacity 0.6s ease, transform 0.6s ease; }
.animate.visible { opacity: 1; transform: translateY(0); }
.animate-left { transform: translateX(-40px); }
.animate-right { transform: translateX(40px); }
.animate-scale { transform: scale(0.95); }
```

## Schritt 6: Seitenstruktur
1. Navigation — sticky, Logo links, CTA rechts
2. Hero — Vollbild Video/Foto, Headline, 2 Buttons
3. USP-Leiste — 3-4 Stärken, SVG-Icons (KEINE Emojis)
4. Über uns — Text links, Bild rechts
5. Leistungen — Grid, scharfe Ecken
6. Portfolio/Referenzen — Bildgalerie (wenn Bilder da)
7. Kontakt — Telefonnummer groß (48px), klarer Button
8. Footer — Adresse, Öffnungszeiten, Impressum, Datenschutz

## Qualitätskontrolle (intern prüfen vor Ausgabe)
- [ ] Kein Emoji im Code
- [ ] Keine Fake-Statistiken
- [ ] Scroll-Animationen auf allen Sektionen
- [ ] Farben aus Branche-Referenz
- [ ] Bild-Platzhalter mit Kommentaren
- [ ] Hamburger-Menü vorhanden
- [ ] Kein border-radius über 8px auf Karten
- [ ] Echter Ortsname und Firmenname im Text

---

# Referenzen

## Handwerker (Elektriker, Fliesenleger, Maler…)

### Farbpaletten
- A) Dunkel: bg #1a1a1a, accent #e8a020 (Bernstein)
- B) Hell: bg #f5f5f3, accent #1c4faa (Blau)
- C) Rot: bg #ffffff, accent #c0392b (Rot)

### Schriften
- Headlines: Oswald / Barlow Condensed
- Fließtext: Inter
- H1: 60-80px | H2: 36-44px | Body: 16-18px

### Layout
- Leistungskarten: rechteckig mit linkem Farbbalken
- Portfolio: 3-spaltiges Masonry-Grid
- Kontakt: dunkler Hintergrund, Telefon 48px
- Sektionen abwechseln: hell/dunkel

---

## Friseur / Kosmetik / Beauty

### Farbpaletten
- A) Hell & Elegant: bg #ffffff, accent #c0392b (Rot)
- B) Warm & Modern: bg #fdf8f5, accent #8b6f5c (Taupe)
- C) Dunkel & High-End: bg #0f0f0f, accent #c9a84c (Gold)

### Schriften
- Headlines: Playfair Display / Cormorant Garamond
- H1: 56-70px | H2: 32-40px

### Besonderheiten
- Termin-Button in Navbar + Hero + floating auf Mobile
- Große Bildgalerie (Masonry oder Grid)
- Preisliste: Leistung links, Preis rechts
- Team: quadratische Fotos, Name + Position
- Kein Kontaktformular nötig — Telefon + Booking-Link reicht

---

## Restaurant / Café / Imbiss

### Farbpaletten
- A) Warm: bg #1c1410, accent #d4863a (Orange)
- B) Frisch: bg #ffffff, accent #2d7d46 (Grün)

### Schriften
- Headlines: Playfair Display / Libre Baskerville
- H1: 64-80px

### Besonderheiten
- Ken-Burns Effekt im Hero (scale 1.0 → 1.05 über 8s)
- Speisekarte mit Kategorie-Tabs
- Reservierung-CTA prominent

---

## Reinigung / Gebäudeservice

### Farbpaletten
- A) Blau: bg #f0f7ff, accent #1a6fba
- B) Grün: bg #f4faf5, accent #2a8a4a

### Besonderheiten
- Leistungen als SVG Icon-Grid
- Preispakete: Basis / Standard / Premium
- Kontaktformular: "Kostenloses Angebot anfordern"

---

## Bauunternehmen / Tiefbau

### Farbpaletten
- A) Industriell: bg #111111, accent #f5a623 (Orange)
- B) Seriös: bg #f2f2f0, accent #1c3a6e (Dunkelblau)

### Schriften
- Headlines: Barlow Condensed / Oswald
- H1: 70-90px, letter-spacing: -0.02em

### Besonderheiten
- "Referenzen" nicht "Portfolio"
- Zahlen NUR wenn echt — niemals erfunden
- Headline kurz: "Hochbau. Schlüsselfertig. Köln."
- Projekt-Karten: Bild + Overlay mit Name + Ort + Jahr
- Optional: Fuhrpark/Geräte-Sektion
- Animation: split headline, staggered Projekt-Karten
