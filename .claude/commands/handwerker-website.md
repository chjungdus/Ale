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

## Schritt 2: Branche → Referenz laden
- Handwerker (Elektriker, Fliesenleger, Maler…) → references/handwerker.md
- Restaurant / Café / Imbiss → references/restaurant-reinigung.md
- Friseur / Kosmetik / Beauty → references/friseur.md
- Reinigung / Gebäudeservice → references/restaurant-reinigung.md
- Bauunternehmen / Tiefbau → references/bau.md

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
