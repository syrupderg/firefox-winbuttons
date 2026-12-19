# Firefox Winbuttons

A single-file `userChrome.css` tweak that replaces the minimize, maximize/restore, and close buttons in Firefox with crisp Windows 11 / Windows 10 style buttons.

Works on Firefox and other browsers that are based on Firefox.

## Installation

1. **Disable the system title bar**
   - Right-click an empty area on the tab bar or toolbar and select **Customize Toolbar...**
   - Uncheck **Title Bar** in the bottom-left corner so the window controls sit inside the tab strip.

2. **Enable custom CSS in `about:config`**
   - Open a new tab and navigate to `about:config`.
   - Accept the warning prompt if shown.
   - Search for `toolkit.legacyUserProfileCustomizations.stylesheets`.
   - Double-click it to set its value to **`true`**.

3. **Locate your profile folder**
   - Navigate to `about:support`.
   - Under **Application Basics**, find **Profile Folder** (or **Profile Directory** on Linux) and click **Open Folder** / **Show Folder**.

4. **Add `userChrome.css`**
   - Inside your profile folder, create a new folder named `chrome` (all lowercase).
   - Place the `userChrome.css` file from this repository inside that `chrome` folder.
   - Make sure the file is saved as `userChrome.css` and not `userChrome.css.txt`.

5. **Restart the browser**
   - Close all Firefox windows and reopen the browser (or use **Restart Normally** in `about:profiles`).

## Configuration (`about:config`)

You can customize the buttons directly in `about:config` without editing the CSS file. Create any of the preferences below as a **Boolean** and click **+**.

| Preference | Type | Default (unset) | `true` | `false` |
| --- | --- | --- | --- | --- |
| `userchrome.winbuttons.rounded` | Boolean | Rounded (`8px`) | Rounded button bottom corners (`8px`, close bottom-right stays square) | Square button bottom corners (`0px`) |
| `userchrome.winbuttons.traffic-colors` | Boolean | Off | Orange minimize (`#d48c20` / `#aa7019`), green maximize/restore (`#15803d` / `#166534`), red close (`#c42b1c` / `#9e1b1b`) | Grey minimize/maximize hover, red close hover |
| `userchrome.winbuttons.win10mode` | Boolean | Off (Win 11) | Windows 10 mode (`0px` square window corners & top-right close corner) | Windows 11 mode (`8px` rounded window corners in windowed mode) |

## Quick CSS Tweaks

If you want to adjust values manually inside `userChrome.css`:

- **Button size:** Change `width`/`min-width` (`50px`) and `height`/`max-height` (`35px`) inside `.titlebar-buttonbox .titlebar-button`.
- **Corner radius:** Edit `--winbtn-bottom-radius` and `--winbtn-top-right-radius` inside `:root`.
- **Hover/active colors:** Update the `--winbtn-min-*`, `--winbtn-max-*`, and `--winbtn-close-*` variables in `:root` and inside `@media -moz-pref("userchrome.winbuttons.traffic-colors")`.
- **Light theme icons:** Replace all four occurrences of `%23ffffff` in the SVG `background-image` URLs with `%23000000`.
