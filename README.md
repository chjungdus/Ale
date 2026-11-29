# handwerker-website: a Claude Code skill for local-business websites

A slash command for [Claude Code](https://claude.com/claude-code) that builds
real-looking websites for local service businesses (tradespeople, construction,
restaurants, hairdressers, cleaning companies) as plain `index.html`,
`style.css` and `script.js` files that the customer can edit directly.

It exists to stop the typical AI-website mistakes: emojis in the content,
invented statistics ("500+ happy customers"), overly rounded cards, gradient
blobs, black-and-gold everywhere, and centered text on every section.

The skill text is written in German because it targets the German-speaking
local market, but Claude follows it in whatever language you prompt in.

## What it does

- Asks once for images, brand colour and wanted pages, then starts with
  sensible defaults for the industry.
- Loads an industry reference: colour palettes, font pairings, type sizes,
  layout rules and industry-specific details (booking button for salons,
  menu tabs for restaurants, price packages for cleaning services, and so on).
- Enforces hard design rules: no emojis, no fake numbers, border radius of
  8px or less on cards, one headline font and one body font, max. 5 nav items.
- Adds scroll animations with `IntersectionObserver` on every section.
- Ends with a quality checklist (placeholders commented, hamburger menu
  present, real place and company name in the copy, ...).

## Install

Copy the command file into your Claude Code commands folder.

Per project:

```sh
mkdir -p .claude/commands
curl -L -o .claude/commands/handwerker-website.md \
  https://raw.githubusercontent.com/chjungdus/claude-websitebauskill/main/.claude/commands/handwerker-website.md
```

For all projects (user level), put the file in `~/.claude/commands/` instead.

## Use

In Claude Code:

```
/handwerker-website Elektriker in Düsseldorf-Bilk, Familienbetrieb seit 1998
```

or just describe the job ("Mach eine Website für einen Friseur in Köln").
The description is written so Claude picks the skill up on its own for such
requests.

## Industries covered

| Industry | Notable rules |
| --- | --- |
| Handwerker (electrician, tiler, painter) | Rectangular service cards with a colour bar, 3-column masonry portfolio |
| Friseur / Kosmetik | Booking button in navbar, hero and floating on mobile, price list left/right |
| Restaurant / Café / Imbiss | Ken Burns hero, menu with category tabs, prominent reservation CTA |
| Reinigung / Gebäudeservice | SVG icon grid, Basic / Standard / Premium packages |
| Bauunternehmen / Tiefbau | "Referenzen" instead of "Portfolio", numbers only if real |

## Contributing

Issues and pull requests are welcome, especially:

- new industry references (palettes, fonts, layout notes)
- translations of the skill text
- improvements to the quality checklist

Please keep rules concrete and testable ("border-radius max. 8px"), not vague
("make it look nice").

## License

[MIT](LICENSE)
