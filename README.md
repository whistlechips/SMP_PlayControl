# SMP_Playcontrol

A consolidated Spider Monkey Panel transport-control and playback-information panel for foobar2000.

SMP_Playcontrol combines playback controls, seek/volume controls, track information, album artwork, wallpaper, configurable buttons, and Last.fm integration in a single self-contained JavaScript panel.
![image](https://github.com/user-attachments/assets/c18354e5-f536-4dd1-b365-21649329dc37)

## Current Version

**2.0.59**

Version 2.0.59 upgrades the embedded **Help / Documentation** to a self-contained HTML dialog with section navigation, searchable help text, selectable command examples, and a plain-text fallback. It retains the 2.0.58 Now Playing command property names and all existing playback, Title Formatting, native actions without foo_run, and Last.fm functionality.

## Features

### Playback controls

- Love / Unlove through Last.fm
- Previous Track
- Rewind
- Play / Pause
- Fast Forward
- Next Track
- Playback-order control

### Additional controls

- foobar2000 Preferences
- DSP Preferences
- Facets Search
- Configurable Shortcut 4 (Mp3tag by default)
- foo_skip enable / disable

### Track information

- Title
- Artist
- Album
- Elapsed time
- Remaining time / track length
- Album artwork

### Wallpaper

Album artwork can be used as panel wallpaper, with configurable wallpaper behavior, transparency, and blur.

### Last.fm

The integrated Last.fm functionality supports:

- Last.fm account configuration and authorization
- Love / Unlove
- Loved-track handling
- Importing Last.fm loved tracks
- Displaying tracks marked as loved in the foobar2000 Library

The existing Last.fm configuration and session data are retained by the script. The 2.0.x consolidation does not require re-authorizing an already configured account.

## Requirements

- foobar2000
- Spider Monkey Panel
- foo_skip
- Segoe Fluent Icons for the intended button appearance
- A configured text font; the default is Roboto, with Segoe UI used as the fallback when the configured font is unavailable

![image](https://github.com/user-attachments/assets/d7e99f1d-f1e4-465b-911f-c756b5cdf659)

## Installation

1. Download the current release ZIP.
2. Extract the contents into the appropriate foobar2000 profile location.
3. Add `SMP_Playcontrol.js` to a Spider Monkey Panel.
4. Configure the panel through the SMP Properties dialog.

![image](https://github.com/user-attachments/assets/10a6f8f9-49f6-4e5a-a8e4-9c853f5ec1a5)

## Configuration

PlayControl provides user-configurable properties for:

- Artwork
- Buttons
- Colors
- Panel behavior
- Seekbar
- Text
- Wallpaper

Customized properties can be exported/imported through the normal Spider Monkey Panel property facilities.
![image](https://github.com/user-attachments/assets/83984343-a16c-41f1-9116-d6baf71fb2bf)
![image](https://github.com/user-attachments/assets/8a38d21a-09f7-46ee-8e37-63af601cee59)

### Help / Documentation

Right-click the panel (outside the Last.fm heart) and choose **Help / Documentation** to open the guide embedded in `SMP_Playcontrol.js`. The guide is rendered by Spider Monkey Panel's `utils.ShowHtmlDialog()` in a centered, resizable window (initial size 900 x 700).

- Select a topic from the table of contents to jump directly to its section.
- Enter a word, property name, or command syntax in the search box to filter the matching sections; use Clear search to restore all topics.
- Select and copy text and formatted command examples using the standard text selection and context menu.
- Close the dialog using its Close button or Windows title-bar close control.

The HTML, CSS, browser JavaScript, and documentation are all included in the single script. No external help file, external browser window, network access, or additional component is required. The existing resource links, panel configuration commands, and Last.fm-specific right-click menu remain available.

**Compatibility:** Spider Monkey Panel 1.6.1 uses the installed non-Edge Internet Explorer rendering engine for HTML dialogs. The guide uses IE-compatible CSS and browser JavaScript rather than modern browser APIs. The dialog is modal; close it to return to the panel. If opening the HTML dialog throws an error, the original plain-text popup is displayed instead.

The guide covers playback and shortcuts, property syntax, colors, seekbar/volume settings, Title Formatting, inline text colors, all five configurable actions, wallpaper, and Last.fm.

### Property Syntax

- Boolean settings: `true` or `false`.
- Numeric settings: enter numbers without units.
- Colors: `R,G,B`, `R,G,B,A`, hyphen-separated RGB(A), or six-digit hexadecimal such as `#C8612C`. Channels and alpha range from 0 to 255; omitted alpha is opaque.
- Now Playing formats: native foobar2000 Title Formatting, including optional brackets, metadata fields, and functions such as `$if()`, `$max()`, and `$ifgreater()`.
- Inline Now Playing colors: `$rgb(r,g,b)` changes the text color, while `$rgb()` restores the normal or hover color. Keep each Title Formatting expression between color markers complete; do not split a bracketed expression or function across markers.

Example:

```text
$rgb(200,97,44)[%artist%]$rgb()[  •  %album%]
```

The default `TEXT: Now Playing Line3 Format` now uses JavaScript Unicode escapes (`\u2022`) in the source, producing the actual bullet character (•) in the Properties dialog. This avoids dependence on decoding literal UTF-8 bullets when resetting defaults. Existing customized values are preserved. If a saved format already contains `â€¢`, replace that text with the actual bullet character (•), or restore the corrected default. Back up custom properties before using Clear, which resets settings.

### Seekbar and volume-bar appearance

- `SEEKBAR: Thickness (px)` controls the height of the seekbar and volume bar (default: 6).
- `SEEKBAR: Handle Size (px)` controls the shared handle size (default: 12). Set it to 0 to hide the handles while retaining click, drag, and mouse-wheel controls.
- `SEEKBAR: Border` enables the existing bar outlines.

For a thicker, handle-free seekbar, set the thickness to 10 and the handle size to 0. The progress fill stays within the seekbar at every playback position, and the time labels retain clearance. The corner radius adapts to very short progress fills. The volume bar also stays within its background from mute (-100 dB) to maximum volume (0 dB).

No property keys or defaults have changed in 2.0.53 or 2.0.54; existing settings are retained.

### External commands and panel actions

The five action properties accept complete command strings with foobar2000 Title Formatting. The values below are editable defaults, not fixed actions:

| Property | Default value |
| --- | --- |
| `ARTWORK: Context Command` | `http://www.google.com/search?q=$replace(%album artist%+%album%, ,+)&ie=utf-8` |
| `TEXT: Now Playing Line1 Command` | `http://www.google.com/search?q=$replace(%artist%+%title%, ,+)&ie=utf-8` |
| `TEXT: Now Playing Line2 Command` | `http://www.google.com/search?q=$replace(%artist%, ,+)&ie=utf-8` |
| `TEXT: Now Playing Line3 Command` | `http://www.google.com/search?q=$replace(%artist%+%album%, ,+)&ie=utf-8` |
| `BUTTONS: Shortcut 4 Context Command` | `Mp3tag.exe /fp:"$directory_path(%path%)"` |

If upgrading from 2.0.57 or earlier, copy any customized values from the former Title, Artist and Album Context Command properties into the corresponding Now Playing Line1, Line2 and Line3 Command properties. Renaming property keys does not automatically transfer saved values.

The original foo_run Path strings can be pasted directly into the Properties dialog. Clicking the relevant artwork, Now Playing text or shortcut button evaluates the configured value using the playing track, or the focused track when stopped. Commands containing Title Formatting do not run if no track is available; static URLs and program launches can run without a track.

Since 2.0.56, action properties are read unchanged with no legacy service-name migration. Custom property values are retained. Replace any obsolete foo_run service name with a native command if foo_run has been removed. To deliberately keep an existing service while its component is installed, use the explicit `CONTEXT|` prefix or the unprefixed context command. An empty value disables the corresponding action. Back up your panel properties before upgrading.

#### Command formats

- **Direct URL:** an HTTP or HTTPS URL, optionally containing Title Formatting. The resulting URL is opened in the default browser. The original foo_run URL is evaluated as written; it does not automatically encode metadata separately.
- **Direct program command:** an `.exe` or `.com` filename followed by optional Title Formatting arguments. Enclose a program path containing spaces in double quotes.
- **Explicit URL:** `URL|complete URL or TF template`.
- **Encoded query:** `URLENC|literal URL prefix|Title Formatting expression|optional literal suffix`. The metadata result is URL-encoded, useful when tags contain characters such as ampersands, plus signs or hash signs.
- **Explicit program:** `EXE|literal executable path|optional TF arguments`. The program path is independent of metadata.
- **Context menu:** `CONTEXT|command name` (or the existing unprefixed foobar2000 context command).
- **Main menu:** `MENU|command name`.

Example encoded search:

```text
URLENC|https://www.google.com/search?q=|%artist% %title%|&ie=utf-8
```

Example with a fully qualified executable path (adjust it to match your installation):

```text
"C:\Program Files\Mp3tag\Mp3tag.exe" /fp:"$directory_path(%path%)"
```

The supplied Mp3tag default opens the containing directory, not just the current file. If Windows cannot locate `Mp3tag.exe`, enter its actual full executable path in the property.

External actions are initiated through Windows ShellExecute on a mouse click; nothing is launched when properties are loaded. Use only trusted commands, and avoid sending track metadata to command interpreters. An existing custom foo_run context service still needs that component until you replace its value with a native action.

## Project Structure

The current project is intentionally small:

```text
SMP_PlayControl/
├── SMP_Playcontrol.js
├── README.md
├── LICENSE
└── .gitignore
```

The JavaScript source is self-contained. Earlier helper, panel, seekbar, volume, album-art, and Last.fm source files have been consolidated into the single `SMP_Playcontrol.js` source file.

## Development

Development follows an incremental approach:

- make one functional or structural change at a time
- test the resulting revision before proceeding
- preserve working behavior while removing obsolete dependencies
- perform performance improvements separately from functional corrections
- keep stable versions available for testing and release

The Git repository preserves the historical project record while the current `main` branch is being brought up to date with the consolidated 2.x implementation.

## Version History

### 2.0.59

- Rendered the existing embedded HELP sections using `utils.ShowHtmlDialog()`, with an IE-compatible, self-contained HTML layout.
- Added a clickable table of contents, case-insensitive section search, highlighted command examples, selectable text, and a resizable dialog.
- Escaped HTML-sensitive text and non-ASCII characters to preserve literal Title Formatting syntax, URL ampersands, and Unicode bullets.
- Retained the plain-text popup as a fallback when the HTML dialog cannot be opened.
- Preserved all property names, defaults, existing context menus, action dispatch, and playback functionality from 2.0.58.

### 2.0.58

- Renamed the three Now Playing action properties to `TEXT: Now Playing Line1 Command`, `TEXT: Now Playing Line2 Command`, and `TEXT: Now Playing Line3 Command`.
- Updated the embedded Help / Documentation and the README property table to match the new names.
- Preserved the internal action variables, default command strings and existing action dispatcher.
- Existing customized values under the former names must be copied manually to the new properties; no automatic migration is performed.

### 2.0.57

- Replaced literal Unicode bullets in the default Now Playing Line 3 Title Formatting string with ASCII JavaScript Unicode escapes, matching Line 2, to prevent mojibake when restoring defaults.
- Added a text-only Help / Documentation item at the top of the regular panel context menu, opening the guide embedded in the script.
- Documented the current property syntax, including native Title Formatting and inline text colors, all five action properties and command forms, panel appearance, playback controls, wallpaper, and Last.fm.
- Preserved existing property values, action handling, playback behavior, Last.fm menu, resource links, and README images.

### 2.0.56

- Routed the remaining five direct main-menu command callers (rewind, fast-forward, DSP preferences, Facets, and skip tracks/bookmarks) through the existing `runPanelAction('MENU|...')` dispatcher.
- Retained native foobar2000 menu API calls only inside the dispatcher, avoiding recursive calls.
- Added `TEXT: Album Context Command` as a separate editable action for the third Now Playing line.
- Simplified `getActionProperty()` by removing its legacy-value argument and automatic service-name migration.
- Preserved the exact command strings, existing foo_skip component check, configurable properties, external-command support, and playback functionality.

### 2.0.55

- Added a shared native action dispatcher for artwork, Now Playing text, and Shortcut 4 controls.
- Accepted existing foo_run-style URL and executable command strings directly in the unchanged action properties, with full foobar2000 Title Formatting for URLs and arguments.
- Added explicit URL, encoded-query, executable, context-menu, and main-menu forms, and guarded missing metadata, blank actions and launch failures.
- Migrated only the four exact previous built-in foo_run service defaults; preserved custom property values and existing context menu support.
- Used Windows ShellExecute for external actions without requiring foo_run, while preserving the tested 2.0.54 playback and volume-bar behavior.

### 2.0.54

- Corrected the volume-bar background, progress fill, and border to use the same width as its interactive area, removing the extra width offsets.
- Clamped volume fill to the actual bar width, including zero fill at mute and full fill at 0 dB.
- Centered the visible volume handle on the same volume position used for the progress fill; zero-size handles remain hidden.
- Applied the short-fill corner-radius safeguards to both bars.
- Aligned click and drag calculations with the visible volume-bar endpoints while retaining the existing logarithmic volume mapping, wheel behavior, and playback-state colors.
- Retained the successfully tested 2.0.53 seekbar corrections and all existing properties and defaults.

### 2.0.53

- Fixed seekbar progress extending beyond its background and overlapping the playback-length / remaining-time display near the end of a track.
- Clamped playback and drag positions to the seekbar width; guarded zero-length and invalid playback positions.
- Centered the seekbar handle on the actual playback position and skipped drawing both shared handles when their size is 0.
- Separated the elapsed-time and playback-length label spacing from bar thickness, with clearance for a visible seekbar handle.
- Synchronized Now Playing text bounds with the current elapsed-time label layout and guarded very short progress fills.
- Preserved existing property keys and defaults, seek/volume controls, Last.fm integration, and Title Formatting support.
- Confirmed the seekbar corrections work in foobar2000 with Spider Monkey Panel 1.6.1.

### 2.0.52

- Prevented `EvalWithMetadb()` errors when a track metadata handle is temporarily null.
- Updated metadata initialization and new-track handling so Now Playing text lines 1–3 display after selecting a track in SMP Album Visualizer without requiring Next Track or Previous Track.
- Preserved generalized Title Formatting support introduced in 2.0.50.
- Confirmed the metadata fix works in foobar2000 with Spider Monkey Panel 1.6.1.

### 2.0.51

- Fixed a Last.fm authorization crash caused by an obsolete `panel.list_objects` reference.
- Confirmed Last.fm authorization succeeds in the consolidated implementation.

### 2.0.50

- Generalized Title Formatting evaluation through foobar2000's `EvalWithMetadb()`.
- Supported native Title Formatting functions such as `$max()`, `$min()`, `$if()`, and `$ifgreater()`.
- Retained special `$rgb()` handling for inline text colors.

### 2.0.49

- Corrected initialization ordering for startup panel geometry.
- Retained dynamic playback-state color handling for elapsed/track time.
- Continues the consolidated single-file architecture.

### 2.0.x

The 2.0.x development series consolidated the earlier multi-file PlayControl implementation into a self-contained Spider Monkey Panel script and removed obsolete dependencies and legacy configuration.

### Historical 1.x

The original PlayControl project was based on earlier Spider Monkey Panel work and incorporated functionality from several SMP contributors. The existing Git history contains the historical 1.x development record.

## License

See [LICENSE](LICENSE).
