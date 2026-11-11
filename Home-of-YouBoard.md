# YouBoard

An Android keyboard in the Material You style. It follows your system colors, lets you change key shapes, themes and backgrounds, and supports 25 languages.

## Installation

1. Download `YouBoard.apk` from **Releases** (or from the **Actions** artifacts).
2. Install it. If asked, allow installing from unknown sources.
3. Open YouBoard and enable the keyboard in system settings.
4. Switch to YouBoard as your current keyboard.

Requires Android 8.0+. Inline autofill suggestions need Android 11+.

## Features

### Themes
- System Material You colors (from your wallpaper), plus Purple, Green, Blue, Orange, Red and Windows 95 (in hidden settings).
- Gradient effects for the keyboard background.
- Your own photo as the keyboard background (Themes → Keyboard background → "+").

### Material You+
A 3-level scale in the Themes tab:
1. **Plain**: regular keys.
2. **Animations**: lively key animations, regular shapes.
3. **Shapes**: animations plus keys of different shapes and cookie-shaped top-bar buttons.

### Keyboard editor
Themes → Keyboard editor. Tap a key to select it, then:
- **Swap** it with a neighbor or with any other key.
- Give it a **fixed color**.
- Make it **wider or narrower** (50%–250%).
- **Delete** it. Deleted keys stay in the editor as faded ones and can be restored.

Settings are saved separately for each language. "Reset this language" brings back the default layout.

### Languages
- 25 languages. English is built in; others are downloaded inside the app.
- Switch languages with a button, a globe key or by swiping the space bar.
- The app language is set separately from the keyboard languages.

### Typing
- Word suggestions, autocorrect and personal shortcuts that expand into text.
- Swipe typing, space bar cursor joystick and long-press alternate characters.
- Voice input and inline autofill suggestions.
- Clipboard history.

### Emoji
- Emoji panel with recent emoji and your own set on the 🛠️ tab.
- Add your own set by pasting text or loading a `.txt` file (Settings → My emoji).
- Long-press an emoji to add or remove it from your set.

### Quick settings
Tap the arrow on the keyboard to open quick settings: one-handed mode, a shortcut to the app settings and more.

### Other
- Adjustable key height, size and roundness. Rounded top corners.
- Collapsible settings groups with animations.
- Crash reporter: if the app crashes, the next launch shows the error, which you can copy.

## Privacy

YouBoard does not send what you type anywhere. The internet is used only to download language dictionaries.

## Building from source

The project builds with GitHub Actions. Put `MaterialYouKeyboard.zip` in the repository root and push; the workflow unzips it and builds the APK.

Manually: run `gradle assembleDebug` inside the `MaterialYouKeyboard` folder.

Requirements: JDK 17, Gradle 8.10.2.

## Troubleshooting

**The app crashes on launch.** The next launch shows a crash report. Copy it and send it to the developer.

**Keys disappeared or the layout looks wrong.** Open Themes → Keyboard editor, pick the language and tap "Reset this language".

**Suggestions don't work for a language.** Make sure its dictionary is downloaded (Control Center → Keyboard languages).

**The keyboard flickers in some app.** Some apps hide the keyboard when its height changes. Report the app name to the developer.

## Feedback

Found a bug or have an idea? Open an Issue in this repository and include your Android version, the app where it happened and, if there was one, the crash report.