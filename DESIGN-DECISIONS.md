# TzviScript design decisions

A record of the choices behind the TzviScript fonts, for anyone changing them later. It covers Block version 1.006 and Cursive version 1.003 (December 2026).

- **Decided** means Harrison asked for it or approved it. Don't change it without checking with him.
- **Working detail** means it was chosen while building, to carry out a decision. It can change if the decision still holds.

Contents: [Priorities](#priorities) · [Nikkud](#nikkud) · [Trope](#trope) · [Stroke guides](#stroke-guides) · [Letter shapes](#letter-shapes) · [Writing lines](#writing-lines) · [Trace fonts](#trace-fonts) · [Spacing](#spacing-and-kerning) · [Checklist](#checklist-before-exporting) · [Exact positions](#exact-positions)

## Priorities

**Decided**

- Readable and consistent beats stylized.
- Cursive is designed for tracing first.
- Nothing collides: not numbers, arrows, dots, vowels, trope or neighboring letters.
- If Harrison has moved a mark by hand, keep it there and match the other fonts to it.
- A fix to a letter or mark goes into every font in that family, not just the one where it was noticed.

## Nikkud

### Vowels below the letter

**Decided**

- Center vowels on the letter's lines and openings, not on its overall width.
- All vowels sit at the same level, including under י. The exceptions are block ך and ף.

| Letter | Where the vowel goes |
|:-:|---|
| ב | Directly under the dagesh, ignoring the foot that sticks out. The same with or without a dagesh |
| ו, י | Centered under the vertical line |
| ד, ר | Narrow vowels (such as שְׁוָא and חִירִיק) centered under the vertical line. Wide vowels (such as צֵירֵי, סֶגּוֹל, קָמַץ and פַּתַח) end at the right edge of the line, so they don't hang past it |
| ע | Centered between the two lines |
| ך (Block) | Raised into the open space beside the stem |
| ף (Block) | Raised under the tongue, beside the stem |

**Working detail**

- א and ת follow the ע rule: vowels are centered between the feet or legs.
- Under ק, vowels sit to the right of the long leg. Under ן, they sit to the left of the stem.
- Under cursive ן, wide vowels sit 30 units farther left than narrow ones, so they clear the stem.
- Trope under a vowel stays centered on that vowel, so it moves with it.
- **Before exporting again from the Font Maker:** the vowel positions for ב, ד, ר and cursive ן, the holam on cursive ל, and the order described in the next point were set in the exported font files (Block 1.006, Cursive 1.003). The saved Font Maker projects still have the older settings, so a new export will undo them.
- **Kerning comes before the marks** in the font's positioning rules. With the marks first, an iPhone showed the holam on ל pushed into the neck in אֱלֹהִים: the kerning moved the letter, but not its mark.
- In cursive, ך and ף have a different shape, so their vowels stay at the normal level.
- Vowels hang from 45 units below the baseline. In the stroke guide fonts it is 120, to clear the arrows.

### Holam

**Decided**

- The holam sits a bit northwest of the letter: up, and to the left of its top left corner.
- On וֹ, it is centered over the top of the letter instead.

**Working detail**

- On לֹ in Block, it sits beside the top of the tall neck.
- On לֹ in the cursive fonts without stroke guides, it clears the neck by about 41 units, the same as on other letters.
- On שֹׂ, it sits above and to the left of the sin dot, so the two dots make a diagonal.
- In the stroke guide fonts, it is raised where needed to clear a start dot, arrow or number.

### Shin and sin dots

**Decided**

- The dots are offset outward a bit: past the upper right for שׁ, past the upper left for שׂ.

**Working detail**

- In cursive, they stay close to the rounded top of the letter.

### Dagesh

**Decided**

- The dagesh sits inside the letter's opening and never touches a stroke.
- These were corrected one at a time, so check them first after any change: א, ב, ג, י, ך, מ, נ, ע, פ, ף, צ, ץ, ת.
- Harrison placed the dots on פ, ך, מ and נ himself in Block.

**Working detail (Block)**

| Letter | Where the dot goes |
|:-:|---|
| א | In the open space between the two feet |
| ב | Centered in the opening, ignoring the foot that sticks out |
| ג | In the opening between the top line and the foot |
| ו | To the left of the stem |
| י | Centered in the opening, under the top line |
| ך | Beside the stem, level with the middle of the letter |
| מ | Centered under the peak |
| נ | Close to the stem |
| ע | Centered between the two lines |
| פ, ף | Above and to the right of the tongue |
| ץ | Beside the stem, below the arm |
| ת | Centered between the two legs |

- The vowel on block ך was lowered slightly so that ךָּ, as in יְבָרְכֶךָּ, doesn't overlap.

## Trope

**Decided**

- **Adding trope must not throw off the nikkud.** Harrison reported this problem on December 26, 2026.
- Meteg (silluq) is different: it **should** move the vowel. The two sit side by side, centered under the letter as a pair.
- Trope placement is checked against a proven trope font, not judged by eye alone.

**Working detail**

- **Cause of the problem:** the Font Maker was set to put trope *beside* the vowel, which pushed the vowel sideways.
- **Fix:** use the setting that stacks trope *under* the vowel. The vowel stays where it was, and the trope is centered beneath it.
- If a trope mark and a vowel collide, move the trope.
- Most trope above the letter is centered over it. On ל in the solid Block fonts, it sits to the right of the neck at the normal height. On ל elsewhere, and on the tall cursive letters (ט, צ, ץ, ף), it sits above the letter's top.
- Yetiv and dechi go below the letter, to its right. Telisha gedola and geresh muqdam go above, at the right edge.
- Pashta, telisha qetana, segol and zinor (U+05AE) go above, at the left edge. The other zarqa character (U+0598) is centered.
- The reference was Taamey David CLM, cross-checked with Taamey Ashkenaz. They were used for placement only. The marks themselves were drawn to match TzviScript's vowels.

**Working detail for meteg:** the vowel moves about 39 units to make room. This is the Font Maker's normal behavior, so leave it as it is.

**Tested in the published files:** in all 16 fonts, no vowel moved in any of the 8,910 letter, vowel and trope combinations tried in each.

## Stroke guides

**Decided**

- Numbers appear only on letters with two or more strokes. A one-stroke letter has no "1".
- All numbers are the same size, large, and clear of everything around them.
- Arrows follow the curve of the stroke they describe.
- Arrow tips never go past the end of the main stroke.
- Arrows keep a consistent distance from the main strokes. Shift an arrow slightly if that's what it takes.
- Each stroke has one bold dot where the pencil starts. Fonts without stroke guides have no dots.
- In the stroke guide fonts, the dot sits at the start of the arrow. In the trace fonts, it sits on the letter itself.

### Stroke counts

| | Three strokes | Two strokes | One stroke |
|---|---|---|---|
| **Block** | א | ב ג ד ה ז ח מ ע צ ץ ק ש ת | ו ט י כ ך ל ם נ ן ס פ ף ר |
| **Cursive** | none | א ה ח ם ק ת | all the others |

**Decided**

- Block ל and ט are one stroke each. They keep more than one arrow, to show the path.
- The second stroke of block א goes up, starting where the right arm meets the diagonal.
- Cursive א is two strokes.
- The arrow on cursive ל stops partway up the stem. It does not continue over the tip.
- Cursive ש starts at the left, where the crossbar meets the curve. It goes along the crossbar, over the top, down the left side and out to the bottom right.

**Working detail**

- The other counts in the table are how the fonts are built now. They were listed for Harrison, but not confirmed letter by letter.
- In the trace fonts, block ח and ת and cursive ח, ם and ת show one dot for two strokes, because both strokes start at the same spot.
- Cursive ף starts at the top of the bottom loop, next to the stem.
- Start dots have a radius of 31 units in the stroke guide fonts and 52 in the trace fonts.

## Letter shapes

### Block

**Decided**

- Corners and points are sharp on מ, ק, ל, ט and צ.
- The corners of ס are flush, with no step where the strokes meet.
- The crossbar of ל lines up with the top of the other letters, and its neck rises above them.

**Working detail**

- Letters are 600 units tall. ל reaches 800. ך, ן, ף, ץ and ק drop to about −250.

### Cursive

**Decided**

| Letter | Shape |
|:-:|---|
| ב | The bottom hump stays low |
| ג, ז | The curves look like half circles |
| ד | A small swirl |
| ה | The outer stroke starts from ר, and the inner stroke is a smaller ר |
| ך | A longer tail |
| ל | A gentle hook with a clearly defined tip |
| ף | The bottom passes slightly through the stem |
| ת | A clearly defined foot along the baseline |

**Working detail**

- ך drops to −338. ל reaches 814, and צ, ץ and ף reach about 915.

## Writing lines

**Decided**

- Lined fonts have a top line, a dashed middle line and a baseline.
- The lines join up from letter to letter, so kerning matters most in these fonts. Edit the letters if that's what it takes.

**Working detail**

- The lines also run through spaces and punctuation.
- Baseline: 0 to 16. Middle: 292 to 308. Top: 584 to 600.
- Dashes are 24 units long and repeat every 40. **Every letter width and kerning value in a lined font must be a multiple of 40**, or the dashes stop lining up. Keep letter spacing at 0.
- Numbers are kept off the lines where possible.

## Trace fonts

**Decided**

- The main strokes are dotted so students can trace them. Writing lines and stroke guides stay solid.
- The nikkud is dotted too.
- Trope marks stay solid.

**Working detail**

- The writing lines break around the dotted letters, with a gap of about 35 units.

## Spacing and kerning

**Decided**

- Words should look evenly spaced. ישראל is the test word, because it once looked wrong.

**Working detail**

- Check spacing with vowels on, not only with bare letters.
- Two straight sides keep the full gap. Open shapes such as ר, י, ל and ד tuck in.
- Stroke guide fonts need more room, for the arrows and numbers.
- A space is 300 units wide.

## Checklist before exporting

1. Type every letter with a vowel, then add trope. The vowel should not move, except when the mark is a meteg.
2. Look hardest at ך, ן, ף, ק, י and ל, where marks have the least room.
3. Check trope above the letter next to a holam, a shin dot and a sin dot.
4. Check the dagesh on every letter, alone and with a vowel.
5. Read these words, on an iPhone or iPad as well as a computer: בְּרֵאשִׁית, אֱלֹהִים, דֶּרֶךְ, יִשְׂרָאֵל, חֹשֶׁךְ, שָׁלֹשׁ, יַעֲשֹׂה, וֶרֶד, יְבָרְכֶךָּ, חַיִּים.
6. In stroke guide fonts, check that numbers, arrows, dots and holams don't touch.
7. In lined fonts, check that all three lines run unbroken through a whole sentence.
8. Make the same change in the other fonts in the family.

## Exact positions

These are read from the published fonts. Each pair is x, y in font units: x from the left edge of the letter's space, y up from the baseline. Vowels hang from their point, holam and trope sit on theirs, and the dagesh is centered on its point. "Trope above" is for the centered marks. For ד, ר and cursive ן, "Vowel below" is the point for narrow vowels; wide ones sit farther left, as described above.

The lined and trace fonts start from these, but some marks and widths differ. Don't copy block numbers onto cursive letters. Use the rules above instead.

<details>
<summary>Block Solid</summary>

| Letter | Vowel below | Holam | Dagesh | Trope above | Width |
|:-:|:-:|:-:|:-:|:-:|:-:|
| א | 378, -45 | 22, 640 | 322, 95 | 332, 640 | 703 |
| ב | 281, -45 | 22, 640 | 281, 300 | 356, 640 | 751 |
| ג | 233, -45 | 22, 640 | 165, 345 | 233, 640 | 505 |
| ד | 476, -45 | 22, 640 | 245, 300 | 329, 640 | 698 |
| ה | 330, -45 | 22, 640 | 330, 330 | 330, 640 | 700 |
| ו | 175, -45 | 121, 640 | 85, 330 | 121, 640 | 281 |
| ז | 154, -45 | 22, 640 | 52, 300 | 154, 640 | 348 |
| ח | 330, -45 | 22, 640 | 330, 330 | 330, 640 | 699 |
| ט | 340, -45 | 22, 640 | 340, 330 | 340, 640 | 720 |
| י | 246, -45 | 22, 640 | 130, 448 | 156, 640 | 352 |
| כ | 329, -45 | 22, 640 | 303, 300 | 329, 640 | 697 |
| ך | 224, 262 | 22, 640 | 224, 337 | 248, 640 | 536 |
| ל | 238, -45 | 100, 735 | 175, 385 | 350, 640 | 515 |
| מ | 373, -45 | 91, 640 | 373, 200 | 373, 640 | 786 |
| ם | 341, -45 | 22, 640 | 341, 330 | 341, 640 | 722 |
| נ | 272, -45 | 240, 640 | 334, 300 | 390, 640 | 583 |
| ן | 80, -45 | 22, 640 | 156, 257 | 156, 640 | 352 |
| ס | 274, -45 | 22, 640 | 274, 330 | 274, 640 | 588 |
| ע | 412, -45 | 74, 640 | 412, 327 | 329, 640 | 698 |
| פ | 295, -45 | 22, 640 | 408, 446 | 295, 640 | 629 |
| ף | 244, 255 | 22, 640 | 346, 446 | 270, 640 | 580 |
| צ | 336, -45 | 22, 640 | 262, 185 | 336, 640 | 712 |
| ץ | 220, -45 | 22, 640 | 225, 150 | 220, 640 | 479 |
| ק | 380, -45 | 22, 640 | 315, 256 | 315, 640 | 669 |
| ר | 543, -45 | 22, 640 | 279, 300 | 305, 640 | 649 |
| ש | 329, -45 | see below | 460, 300 | 329, 640 | 708 |
| ת | 411, -45 | 74, 640 | 411, 300 | 369, 640 | 778 |

Center of the dot on שׁ: 628, 674. On שׂ: 30, 674.

</details>

<details>
<summary>Block Stroke Guide</summary>

| Letter | Vowel below | Holam | Dagesh | Trope above | Width |
|:-:|:-:|:-:|:-:|:-:|:-:|
| א | 378, -120 | 22, 668 | 390, 75 | 332, 690 | 752 |
| ב | 369, -120 | 110, 696 | 369, 300 | 444, 690 | 850 |
| ג | 279, -120 | 68, 701 | 202, 384 | 279, 690 | 579 |
| ד | 476, -120 | 22, 694 | 245, 300 | 329, 690 | 747 |
| ה | 330, -120 | 22, 696 | 330, 330 | 330, 690 | 807 |
| ו | 175, -120 | 121, 690 | 85, 330 | 121, 690 | 326 |
| ז | 154, -120 | 22, 668 | 52, 300 | 154, 762 | 364 |
| ח | 472, -120 | 164, 696 | 472, 330 | 472, 690 | 945 |
| ט | 481, -120 | 163, 668 | 481, 330 | 481, 694 | 906 |
| י | 246, -120 | 22, 686 | 130, 448 | 156, 690 | 397 |
| כ | 329, -120 | 22, 692 | 303, 300 | 329, 690 | 714 |
| ך | 224, 262 | 22, 696 | 224, 337 | 248, 690 | 582 |
| ל | 298, -120 | 44, 838 | 235, 385 | 298, 830 | 541 |
| מ | 373, -120 | 91, 668 | 373, 200 | 373, 746 | 746 |
| ם | 426, -120 | 107, 694 | 426, 330 | 426, 690 | 824 |
| נ | 272, -120 | 240, 690 | 334, 300 | 390, 690 | 600 |
| ן | 80, -120 | 22, 694 | 156, 257 | 156, 690 | 397 |
| ס | 359, -120 | 107, 700 | 359, 330 | 359, 690 | 690 |
| ע | 412, -120 | 74, 668 | 412, 327 | 329, 690 | 804 |
| פ | 352, -120 | 79, 668 | 465, 446 | 352, 690 | 703 |
| ף | 301, 200 | 79, 668 | 403, 446 | 327, 690 | 682 |
| צ | 353, -120 | 39, 668 | 195, 206 | 353, 690 | 689 |
| ץ | 386, -120 | 163, 668 | 366, 150 | 361, 690 | 580 |
| ק | 442, -120 | 84, 694 | 377, 256 | 377, 690 | 856 |
| ר | 543, -120 | 22, 696 | 279, 300 | 305, 690 | 695 |
| ש | 469, -120 | see below | 600, 300 | 469, 690 | 883 |
| ת | 455, -120 | 118, 670 | 455, 300 | 413, 690 | 930 |

Center of the dot on שׁ: 768, 674. On שׂ: 170, 674.

</details>

<details>
<summary>Cursive Solid</summary>

| Letter | Vowel below | Holam | Dagesh | Trope above | Width |
|:-:|:-:|:-:|:-:|:-:|:-:|
| א | 357, -45 | 65, 640 | 435, 300 | 357, 640 | 690 |
| ב | 254, -45 | 29, 640 | 254, 393 | 275, 640 | 579 |
| ג | 199, -45 | 220, 640 | 210, 194 | 272, 640 | 398 |
| ד | 449, -45 | 7, 640 | 294, 134 | 284, 640 | 562 |
| ה | 378, -45 | 19, 640 | 161, 155 | 265, 640 | 569 |
| ו | 112, -45 | 112, 640 | 32, 300 | 112, 640 | 231 |
| ז | 190, -45 | 56, 640 | 185, 191 | 107, 640 | 383 |
| ח | 307, -45 | 64, 640 | 307, 290 | 307, 642 | 617 |
| ט | 276, -45 | 46, 640 | 281, 269 | 374, 792 | 523 |
| י | 91, -45 | 47, 640 | 11, 445 | 91, 640 | 181 |
| כ | 264, -45 | 18, 640 | 253, 300 | 243, 642 | 556 |
| ך | 327, -45 | 22, 640 | 257, 300 | 247, 640 | 548 |
| ל | 169, -45 | 173, 640 | 169, 145 | 381, 854 | 390 |
| מ | 315, -45 | 64, 640 | 387, 434 | 315, 640 | 638 |
| ם | 278, -45 | 22, 640 | 283, 300 | 278, 640 | 585 |
| נ | 177, -45 | 239, 640 | 151, 279 | 270, 640 | 402 |
| ן | -74, -45 | 22, 640 | -14, 300 | 66, 640 | 181 |
| ס | 335, -45 | 43, 640 | 335, 300 | 335, 640 | 673 |
| ע | 270, -45 | 14, 640 | 270, 191 | 270, 640 | 554 |
| פ | 283, -45 | 91, 640 | 283, 445 | 257, 640 | 585 |
| ף | 169, -45 | 195, 656 | 169, 145 | 392, 952 | 467 |
| צ | 268, -45 | 45, 640 | 268, 248 | 268, 950 | 544 |
| ץ | 170, -45 | 22, 830 | 170, 145 | 300, 952 | 519 |
| ק | 328, -45 | 0, 640 | 313, 321 | 251, 640 | 548 |
| ר | 446, -45 | 4, 640 | 239, 290 | 255, 640 | 554 |
| ש | 292, -45 | see below | 281, 424 | 323, 640 | 558 |
| ת | 426, -45 | 199, 640 | 426, 290 | 426, 640 | 733 |

Center of the dot on שׁ: 462, 674. On שׂ: 178, 674.

</details>

<details>
<summary>Cursive Stroke Guide</summary>

| Letter | Vowel below | Holam | Dagesh | Trope above | Width |
|:-:|:-:|:-:|:-:|:-:|:-:|
| א | 476, -120 | 184, 764 | 554, 300 | 476, 690 | 854 |
| ב | 374, -120 | 149, 690 | 374, 393 | 395, 690 | 775 |
| ג | 302, -120 | 323, 668 | 313, 194 | 375, 690 | 538 |
| ד | 529, -120 | 87, 690 | 374, 134 | 364, 690 | 723 |
| ה | 469, -120 | 110, 690 | 252, 155 | 356, 690 | 743 |
| ו | 182, -120 | 182, 690 | 102, 300 | 182, 690 | 389 |
| ז | 246, -120 | 112, 668 | 241, 191 | 163, 690 | 517 |
| ח | 432, -120 | 189, 668 | 432, 290 | 432, 690 | 823 |
| ט | 363, -120 | 133, 668 | 368, 269 | 461, 836 | 711 |
| י | 150, -120 | 106, 668 | 70, 445 | 150, 690 | 327 |
| כ | 349, -120 | 103, 690 | 338, 300 | 328, 690 | 711 |
| ך | 309, -120 | 4, 676 | 239, 300 | 229, 690 | 609 |
| ל | 278, -120 | 304, 668 | 278, 145 | 490, 836 | 606 |
| מ | 423, -120 | 172, 668 | 495, 434 | 423, 690 | 832 |
| ם | 364, -120 | 108, 668 | 369, 300 | 364, 690 | 744 |
| נ | 228, -120 | 290, 668 | 202, 279 | 321, 690 | 532 |
| ן | -76, -120 | 20, 668 | -16, 300 | 64, 690 | 261 |
| ס | 428, -120 | 136, 668 | 428, 300 | 428, 710 | 838 |
| ע | 344, -120 | 88, 668 | 344, 191 | 344, 690 | 684 |
| פ | 386, -120 | 194, 696 | 416, 475 | 360, 690 | 763 |
| ף | 203, -120 | 229, 884 | 203, 145 | 426, 996 | 575 |
| צ | 319, -120 | 96, 928 | 319, 248 | 319, 996 | 670 |
| ץ | 203, -120 | 55, 944 | 203, 145 | 333, 994 | 608 |
| ק | 422, -120 | 94, 690 | 407, 321 | 345, 690 | 721 |
| ר | 521, -120 | 79, 690 | 314, 290 | 330, 690 | 710 |
| ש | 379, -120 | see below | 368, 424 | 410, 690 | 725 |
| ת | 481, -120 | 254, 770 | 481, 290 | 481, 690 | 866 |

Center of the dot on שׁ: 546, 710. On שׂ: 262, 712.

</details>
