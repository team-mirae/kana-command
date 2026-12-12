# kana-command

Dial symbols for a kana coordinate system, from Mirae Research.

> **Status: glyphs only.** The coordinate system these symbols are for is not designed yet. Nothing here defines addressing, encoding or a checksum.

## The symbols

The 46 modern kana, あ to ん: no small kana, and no obsolete ゐ or ゑ. Hiragana and katakana are two drawings of the same 46 symbols, so either script can stand for any symbol.

Each glyph is drawn on a 12 × 12 grid in straight strokes of one weight, with a node square at each stroke end. It reads as its kana and still works as a dial symbol: same weight, same box, sized to sit in a ring.

![All 92 glyphs](glyphs/contact-sheet.png)

## Files

| Path | What |
| --- | --- |
| `glyphs/hiragana/<romaji>.svg` | 46 hiragana glyphs |
| `glyphs/katakana/<romaji>.svg` | 46 katakana glyphs |
| `glyphs/contact-sheet.png` | Every glyph with its kana, for checking |

File names are Hepburn romaji: `a i u e o ka ki ku ke ko sa shi su se so ta chi tsu te to na ni nu ne no ha hi fu he ho ma mi mu me mo ya yu yo ra ri ru re ro wa wo n`.

Each SVG is a 120 × 120 viewBox, strokes and nodes in `currentColor` (ink `#15171A` by default). Inline it and set CSS `color` to recolour it.

## Licence

[MIT](LICENSE) © 2026 Mirae Research (미래 리서치).

<sub>미래 리서치 · 사업자등록번호 726-15-02574</sub>
