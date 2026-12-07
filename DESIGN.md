# Northbound Premed design system

Direction: quiet premium. A private advising office, not a startup. White space, fine rules and confident type do the work. No decorative animation. Red appears only where someone can act.

Note: chosen from design rules and the owner's pick. The UXKIN reference library could not be reached from this session.

## Color

| Token | Light | Dark | Role |
|---|---|---|---|
| --bg | #ffffff | #0f0f10 | Page background |
| --surface | #f6f5f3 | #18181a | Quiet panels (sample plan, form, featured price) |
| --ink | #121212 | #f1f0ed | Headings and body text |
| --muted | #5c5f66 | #a4a6ad | Secondary text, captions |
| --rule | #e4e2de | #2b2b2e | Hairlines and borders |
| --primary | #9e1420 | #d4434e | Buttons, links, focus. Nothing decorative |
| --on-primary | #ffffff | #ffffff | Text on primary |
| --research | #1d4fb8 | #7ea4f2 | Labels for research items only |

Contrast: all text pairs pass 4.5:1.

## Typography

- Display: Newsreader 400 and 500, for h1 to h3 only
- Text: Inter 400, 500, 600
- Scale: 60 / 42 / 28 / 20 / 17 (body) / 15 / 13. Line height 1.1 for display, 1.6 for text
- Sentence case everywhere. No all caps, no eyebrow labels
- Body lines at most 68 characters

## Spacing

- 8px scale: 8, 16, 24, 32, 48, 64, 96, 128
- Section padding: 128px desktop, 72px phone
- Content width: 1120px, left aligned

## Shape and depth

- Radius: 6px on buttons and inputs, 10px on panels. Nothing else rounded
- No shadows. Separation comes from rules and surface color

## Components

- Primary button: --primary fill, white text, 48px tall. Hover darkens 8 percent
- Secondary button: transparent, 1px --ink border
- Quiet link: --ink text, underline on hover
- Focus: 2px --primary outline, 3px offset, on every control
- Inputs: 48px tall, 1px --rule border, 16px text, label above
- Lists and tables: rows divided by 1px --rule, never boxed cards
- Tabs: text buttons with a 2px underline for the selected one

## Imagery and motion

- No stock photos, no illustrations, no icons for decoration
- The hero shows a typeset sample advising plan, as a real object of the service
- Motion: only color change on hover and the FAQ opening. Nothing moves by itself
