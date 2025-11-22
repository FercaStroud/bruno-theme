Bruno – Pastel Rainbow Dark VS Code Theme
=========================================

Bruno is a dark, pastel, candy-like color theme for VS Code with a bold yellow accent for focus and selections. It emphasizes readability and scope awareness through rainbow bracket guides, visible indent guides, and dedicated support for Blade templates in Laravel/PHP projects.

What's Included
- `settings.json` — the Bruno pastel rainbow dark theme.
- `keybindings.json` — custom IntelliJ-inspired shortcuts (see Keybindings section).
- Both can be used together or cherry-picked independently.

Features
- Dark UI with consistent backgrounds across editor, sidebar, panel, and terminal.
- Bright yellow accent for selection highlights, focus borders, buttons, and tab top borders.
- Rainbow bracket colors and multi-level indent guides for quick scope awareness.
- Blade-aware syntax highlighting for directives, echo delimiters `{{ }}`, and raw output `{!! !!}`.
- Pastel token colors by category: keywords, variables, strings, numbers, functions, classes/types, constants/properties, punctuation, and comments.
- Terminal ANSI colors aligned to the same pastel palette.
- Editor behavior tuned for clarity: visible folding controls, bracket pair colorization, minimap on, smooth caret, and semantic highlighting.

Installation
- Open the VS Code Command Palette and choose to edit your `settings.json`.
- Copy the `settings.json` content from this repository into your user or workspace settings. You can merge it with your existing preferences or replace just the theme-related blocks.
- Save the file and reload VS Code to apply the colors.

How to Apply the Theme
- This theme is delivered as `settings.json` overrides, not as a packaged extension.
- Keep your own preferences intact; merge or replace only the `workbench.colorCustomizations` and `editor.tokenColorCustomizations` blocks as needed.
- Icon themes are not bundled—keep whichever icon theme you prefer.

Keybindings
- IntelliJ-style productivity shortcuts are provided in `keybindings.json`.
- See the full list and import steps in `KEYBINDINGS.md`.
- You can merge them with your existing keybindings or pick only the ones you want; they work alongside the Bruno theme.

Blade Support
- Blade directives such as `@extends` and `@section` are highlighted with their own pastel tone.
- Blade echo delimiters `{{ }}` and raw echo `{!! !!}` receive distinct colors, along with their embedded content, to make template boundaries obvious—particularly helpful in Laravel/PHP projects.

Screenshots
- ![Editor overview](images/s1.png)
- ![Blade template highlighting](images/s2.png)
- ![Terminal and palette](images/s3.png)
- ![Indent guides and brackets](images/s4.png)

Customization Tips
- Adjust the accent yellow to your taste by changing the yellow entries in `workbench.colorCustomizations`.
- Tweak font size or minimap visibility through the existing editor behavior settings.
- Override any token color by adding or editing entries under `editor.tokenColorCustomizations`.

Repository Structure
- `settings.json` — the complete theme configuration from the original VS Code setup.
- `keybindings.json` — custom keyboard shortcuts.
- `KEYBINDINGS.md` — detailed keybinding reference and import instructions.
- `README.md` — this documentation and usage guide.
- `LICENSE` — MIT license for the theme.

Publish to Git
- Create a new repository in your preferred hosting service, add these files (theme and keybindings), create an initial commit, and push the repository to your remote. Optionally add a short description and tags so others can find the project.

License
- Licensed under the MIT License; see `LICENSE` for full text.
