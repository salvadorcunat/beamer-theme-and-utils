# A private highly customizable beamer presentations theme

## Preamble options

- **tone**: blue, teal, red, pink, green, orange or blackandwhite; or the reversed options, e.g. bluereversed, pinkreversed, etc. Added to "special" tones, reuma and lafe. The first one based on department logo colors; the second one in La Fe's web page colors and style (e.g. block colors).
    + This is the dominant color in the presentation. There are variations of it depending on the selection.
    + There are reversed versions of most tones.
    + Example: tone=teal
- **font**: fira, go, arimo, gillius2 and carlito.
    + This is the font used in the presentation. It is applied to all text.
    + Example: font=fira
- **titlepagestyle**: centered, centeredwithlogo, reversed, line, halfscreen, halftriangle, network, leftrectangle, leftrectanglefull.
    + Predefined styles for title page. These are not mandatory.
    + Do not use if we have a full background image for title page; or use 'centered' or 'reversed' depending on image color and geometry.
    + Example: titlepagestyle=lines
- **blockstyle**: normal, boxed, boxrounded,  shadowed, lines.
    + Predefined styles for blocks. This option is mandatory.
- **blockcolors**: plain (no background), normal, reversed, complementary, complementarynormal. This option only affects "normal" block style.
    + This option is mandatory.
- **itemstyle**: Select FontAwesome icons up to three item levels.
    + Example: `itemstyle={faArrowRight}{faCheckSquare}{}`
    + This is optional.
- **sectionpage**: no arguments. Places a section title at the beginning of each section. Depends of frame title style.
    + This is optional.
- **biblio**: Activate and automatize bibliography. A Fontawesome icon can be especified. Empty {} for none. a .bib file with basename as .tex is needed.
    + Example: `biblio={faBook}`
    + This is optional.
- **frametitlelayout**: blockwithlogo (do not select logo for blocksimple), boxes, lines, reversed, boxrounded, centered, leftrectangle, leftrectanglefull.
- **usefootline**: none, plain, reversed, clearbg, checker, sectionchecker, fullchecker, infolines, split, miniframes, numbered.
- **sidebars**: This is special option, they are called directly as individual options: idebarplain, sidebarmnf, sidebarfancy, sidebarchecker, sidebarsectionschecker. Each style has its own options to be called; e.g.  `sidebarchecker={left}{0.035\paperwidth}{0.5\paperheight}{}{}`
- **backgrnd**: Set a background for the full presentation. footbar, fullshade, lightshade, bubles, obliquebars, squares, randombubles
- **shade**: Automatically aply shading to some items (frame titles, block titles ...),

## Commands for use in document if needed

- **\logointitlepage{}{}** : 2 arguments, 1st mandatory = logo file, 2nd optional position left/right (defaults to right).
- **\logoinfootline**
- **\logoinsidebar**: One argument = logo file, position hardcoded in sidebar
- **\logoinframetitle**: Two argunets, 1st mandatory = logo file, 2nd optional logo position left/right (default to left).
- **\navsyminfootline**: Three arguments, 1st mandatory = left/right side, 2nd and 3rd optional X and Y positions.

## Decorations per frame

- **\lightshadebg{color}**: Mandatory param for base color. Mostly used in backgrounds. Full frame background shading.
- **\bublesbg[Xadjust][Yadjust]**: Column of buble-like decoration.
- **\obliquebars{color}**: Draw some oblique bars in upper and lowerzones of slide.
- **\bublesgenerator[7]**: Random column of buble like spheres. 7 mandatory params.
- **\squaregenerator[7]**: Random column of rotated squares. Params like \bublesgenerator.
- **\fototrianglebg[][][]{image.png}**: Places a 45º rotated square photo and other rightmost triangles.
- **\fotorectanglebg[][][]{image.png}**: Places a square, bar limited,  photo on the left of the frame.
- **\adnbg[1]**: ADN chain simil with theme colors. Can be lplaced left or right of the slide.

## Other

- **\mTableStyle[4]**: 4 mandatory params: Style (boret or dark); columns configuration (as in \table); header; rows. Column separator is ";", no whitespace after the semicolon. Row separator is "|".
- **\nbcite{shortcite}**: Used for citations against bibliography. Dislays a number without brackets  refering a bibliographic reference (commonly from a bib file).
