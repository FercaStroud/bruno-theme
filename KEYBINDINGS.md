Bruno Keybindings
=================

Custom IntelliJ-style productivity shortcuts that pair with the Bruno pastel theme. Copy them into your VS Code Keyboard Shortcuts (JSON) to mirror this setup or cherry-pick your favorites.

Bindings
- IntelliJ core navigation
  - `cmd+b` - `editor.action.goToDeclaration` - Go to declaration/definition.
  - `cmd+click` - `editor.action.openLink` - Open link or follow definition via mouse click.
  - `cmd+alt+b` - `editor.action.goToImplementation` - Jump to implementation.
  - `shift+cmd+b` - `editor.action.goToTypeDefinition` - Jump to type definition.
  - `cmd+u` - `editor.action.goToReferences` - Show references.
  - `cmd+e` - `workbench.action.openRecent` - Open recent files or workspaces.
  - `cmd+shift+e` - `workbench.action.openRecentlyOpened` - Open recently opened items.
  - `cmd+alt+left` - `workbench.action.navigateBack` - Navigate back in history.
  - `cmd+alt+right` - `workbench.action.navigateForward` - Navigate forward in history.
- Search / Everywhere
  - `shift+shift` (in Quick Open) - `workbench.action.quickOpenNavigateNext` - Cycle results when Quick Open is active.
  - `shift+shift` - `workbench.action.quickOpen` - Global Quick Open ("search everywhere").
  - `cmd+o` - `workbench.action.quickOpen` - Quick open files.
  - `cmd+shift+o` - `workbench.action.gotoSymbol` - Go to symbol in file.
- Refactor
  - `shift+f6` - `editor.action.rename` - Rename symbol.
  - `alt+cmd+v` - `editor.action.extractVariable` - Extract variable.
  - `alt+cmd+m` - `editor.action.extractMethod` - Extract method.
- Editing
  - `cmd+/` - `editor.action.commentLine` - Toggle line comment.
  - `cmd+d` - `editor.action.copyLinesDownAction` - Duplicate line/selection downward.
  - `alt+up` - `editor.action.moveLinesUpAction` - Move line/selection up.
  - `alt+down` - `editor.action.moveLinesDownAction` - Move line/selection down.
  - `cmd+y` - `editor.action.deleteLines` - Delete line.
  - `cmd+shift+v` - `editor.action.clipboardRing` - Cycle clipboard ring (paste history).
- Code actions
  - `alt+enter` - `editor.action.quickFix` - Quick fix / lightbulb.
  - `cmd+enter` - `editor.action.insertLineAfter` - Insert line after.
  - `cmd+shift+enter` - `editor.action.insertLineBefore` - Insert line before.
- File actions
  - `cmd+n` - `workbench.action.files.newUntitledFile` - New untitled file.
  - `cmd+shift+n` - `workbench.action.quickOpenNavigateNext` - Move to next Quick Open result.
  - `cmd+w` - `workbench.action.closeActiveEditor` - Close active editor.
  - `cmd+shift+w` - `workbench.action.closeAllEditors` - Close all editors.
- Running / terminal
  - `ctrl+r` - `workbench.action.debug.start` - Start debugging.
  - `cmd+shift+r` - `workbench.action.terminal.runSelectedText` - Run selected text in terminal.
  - `alt+f12` - `workbench.action.terminal.toggleTerminal` - Toggle integrated terminal.
- Panels / project view
  - `cmd+1` - `workbench.view.explorer` - Focus Explorer.
  - `cmd+2` - `workbench.view.search` - Focus Search.
  - `cmd+9` - `workbench.view.debug` - Focus Debug.
  - `cmd+0` - `workbench.view.extensions` - Focus Extensions.
- Code folding
  - `cmd+minus` - `editor.fold` - Fold region.
  - `cmd+equal` - `editor.unfold` - Unfold region.
  - `cmd+shift+minus` - `editor.foldAll` - Fold all.
  - `cmd+shift+equal` - `editor.unfoldAll` - Unfold all.
- Tabs
  - `alt+left` - `workbench.action.previousEditor` - Previous tab.
  - `alt+right` - `workbench.action.nextEditor` - Next tab.
  - `cmd+shift+t` - `workbench.action.reopenClosedEditor` - Reopen closed tab.
- Custom
  - `cmd+i` - `composerMode.agent` - Trigger Composer agent command.

How to Use
- Open the Command Palette and choose the Keyboard Shortcuts JSON editor.
- Copy the contents of `keybindings.json` from this repository into your user or workspace keybindings, merging with any existing shortcuts or replacing them as you prefer.
- Feel free to cherry-pick only the bindings you want; they work alongside the Bruno theme defined in `settings.json`.
