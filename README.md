# Undertale Last Breath: Mobile Edition — Translations

Official community localization repository for **Undertale Last Breath: Mobile Edition** (a free, non-commercial fan game).

Translations are hosted and managed via [Crowdin](https://crowdin.com/project/ulb-mobile-edition).

## How to Contribute

1. Go to the [ULB: Mobile Edition project on Crowdin](https://crowdin.com/project/ulb-mobile-edition).
2. Sign in or create a free account.
3. Choose your language (or request a new one) and start translating!

---

## Translator Guidelines

Hello! Thank you for helping translate **Undertale Last Breath: Mobile Edition**. To make sure the text displays properly in-game and doesn't break dialogue boxes, please follow these simple rules:

### 1. Do not touch technical tags and commands
Many strings contain special engine commands and variables — **keep them strictly unchanged** (do not translate words inside brackets or delete them):

* **Variables:** `hp` (inside curly brackets) — automatically inserts the healed health amount.
* **Colors and effects:** `[color=red]...[/color]`, `[color=#080000]...[/color]`, `[color=yellow]...[/color]` — make sure closing tags stay intact.
* **Animations, voices, and pauses:** Commands like `call=Enemy:head_anim:why`, `voice=Evil Flowey`, `wait=0.3`, `p_pause=on` (inside curly brackets) control character sprites, animations, and voice sounds in real time.
* **Text alignment:** `offset_x=32` (inside curly brackets) aligns the second line after the `*` asterisk in the battle box — keep this tag in the exact same spot as in the original text.

### 2. Line breaks and text length
* **Line breaks (`\n`):** Dialogue line breaks are placed manually to fit the width of the in-game text box. Try to keep a similar line length (around 30–35 characters per line) and place line breaks naturally so the text doesn't overflow off-screen.
* **Buttons and UI:** Item names (like `L.Hero` or `S.Piece`), menu buttons (`START`, `EXTRAS`, `CONFIG`, `EXIT`), and battle popups (`MISS`, `BLOCK`) must be kept as short as possible to fit inside the UI slots.

### 3. Style and character tone
* **Leading asterisks:** In battle descriptions and flavor text, keep the `* ` symbol at the start of lines.
* **Character speech patterns:**
  1. **Sans** speaks in all lowercase (except for certain serious moments in Phase 3), sounding laid-back yet dark and serious at times.
  2. **Gaster** in Phase 3 speaks coldly and ruthlessly.
  3. **Credits screen:** Developer nicknames, testers, and team names (such as `ZerJox`, `SubRaiN`, `McatR`, `IMAGINATION`) must not be translated, though team roles can be translated (except the word `"TEAM"` in the `TEAM IMAGINATION` label!).

### 4. Important JSON formatting tip
* **Quotes inside text:** If you edit the JSON files by hand and need quotation marks inside a dialogue line, write `\"` with a backslash or use single quotes `'...'` so you don't break the file structure.


---

## Translating Sprites & Media

If you want to translate in-game sprites (buttons, banners, UI graphics) into your language:

1. Check the `Media/en-us/Sprites/` folder for the original English graphics that need translation (you can also check `Media/ru-ru/Sprites/` as a reference example).
2. Keep the **exact same filenames, image dimensions, and folder structure** (e.g., `Media/<your-language-code>/Sprites/Combat Engine/Buttons/ACT 0.png`).
3. Submit your translated `.png` files via a **Pull Request** on GitHub or send them directly to the developer.

*That's all, folks!*

---

## License

All translation files in this repository are licensed under the **MIT License** (see the `LICENSE` file for details).
