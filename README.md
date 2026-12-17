# Typable · type.able.online

An open type family for interfaces and publishing, made for
[Design.able.online](https://github.com/lab255/designable),
[Aluminium](https://github.com/lab255/aluminium) and OpenBook.

| Member | Axes | For |
|---|---|---|
| **Typable Sans** | weight 100–900, optical size 8–96, grade | Interface text, display, captions, readouts |
| **Typable Serif** | weight 100–900, optical size 8–96 | Document body, print, editorial display |
| **Typable Mono** | weight 100–900 | Code, terminals, tables |

Every member shares the same vertical metrics, so sans, serif and mono sit on
one baseline and one line height. Optical size covers caption to display;
grade changes weight without changing widths (for dark mode and per-platform
rendering), so nothing reflows.

## Status

**In development, nothing released yet.** Fonts appear here at each release.
The first release will be Latin (with Vietnamese); Greek, Cyrillic, Arabic,
Devanagari and a CJK companion follow.

## Install (from the first release)

```sh
npm install @able.online/type
```

```css
@import "@able.online/type/typable.css";
```

Or download the fonts from [type.able.online](https://type.able.online) or
this repo's releases.

## Files (from the first release)

```
fonts/variable/   TrueType variable fonts, for screens
fonts/static/     hinted TrueType statics, one per weight
fonts/woff2/      web fonts
fonts/print/      CFF2 variable fonts, for print
```

## Licence

The fonts are licensed under the [SIL Open Font License 1.1](OFL.txt), with
no Reserved Font Name. You can use them in apps, documents and websites,
embed and bundle them, and subset or convert them. You cannot sell the fonts
on their own.
