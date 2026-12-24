# VIBRA

### Desktop voice dictation

Speak naturally and turn your voice into messages, emails, notes and AI prompts.

Vibra is a lightweight desktop application written in C11. It uses Groq for speech recognition and optional AI rewriting.

- Native desktop application for Windows, macOS and Linux.
- Seven writing styles and 99 languages, plus automatic language detection.
- Live waveform, animated processing indicator, custom dictionary and reusable snippets.
- No Electron or embedded browser.
- Start automatically when you sign in.

**Requirements** — A microphone, internet connection and your own [Groq API key](https://console.groq.com/keys). Transcription requires an internet connection.

---

## Downloads

| Operating system | Download file |
| --- | --- |
| Windows • 64-bit | `Vibra-Setup-x64.exe` |
| macOS • Intel & Apple Silicon | `Vibra-macOS-Universal.zip` |
| Linux • Debian/Ubuntu x64 | `Vibra-amd64.deb` |
| Linux • Debian/Ubuntu ARM64 | `Vibra-arm64.deb` |
| Other compatible Linux desktops | `Vibra-Linux.tar.gz` |
| C source code and build scripts | `Vibra-C-Source.zip` |

Choose the file for your operating system from the repository's downloads.

## Quick navigation

- [Windows guide](#windows-guide)
- [macOS guide](#macos-guide)
- [Linux guide](#linux-guide)
- [Common features](#common-features)
- [Privacy and data](#privacy-and-data)
- [Troubleshooting](#troubleshooting)
- [How Vibra works](#how-vibra-works)
- [Release status](#release-status)

---

# Windows guide

**Windows x64**

## 1. Install Vibra

1. Download `Vibra-Setup-x64.exe`.
2. Quit any existing copy of Vibra from the system tray.
3. Open the installer and confirm installation.
4. Launch Vibra from the Start menu or its tray icon.

- Installed for your current Windows user.
- No separate runtime is required.
- The unsigned test build may display a Windows security warning.

## 2. Connect your Groq API key

1. Create a key at [console.groq.com/keys](https://console.groq.com/keys).
2. Open **Settings** in Vibra.
3. Paste the key and click **Save key**.
4. Select your language, microphone and writing style.
5. Allow microphone access if prompted.

## 3. Start dictating

| Action | Controls |
| --- | --- |
| Start recording | Hold <kbd>Ctrl</kbd> + <kbd>Alt</kbd> |
| Finish and paste | Release the shortcut |
| Hands-free recording | Double-tap the shortcut |
| Finish hands-free recording | Tap the shortcut once |
| Discard recording | Press <kbd>Esc</kbd> |

- Click the text field where you want your transcript.
- Speak while recording and keep the destination field focused until the result arrives.
- Vibra automatically pastes the completed transcription.

## 4. Customize your settings

- **Hotkey** — Change the global dictation shortcut.
- **Microphone** — Select your preferred input device.
- **Pause Vibra** — Temporarily disable the dictation shortcut.
- **Restore clipboard** — Restore your previous clipboard text after pasting.
- **Press enter** — Say “press enter” at the end of a dictation to submit the pasted message. Disable this setting if you prefer to review messages first.
- **Start with Windows** — Enable or disable automatic startup.

## 5. History and automatic startup

- Search, copy and remove previous dictations.
- Store up to **500** history entries, including writing style, word count and recording duration.
- Startup is enabled during a fresh installation.
- Vibra opens in the system tray when you sign in. Recording begins only when you request it.
- Your saved API key is protected by Windows DPAPI.
- Local preferences, rules and history are stored in `%LOCALAPPDATA%\Vibra`.

## 6. Build from source

1. Extract `Vibra-C-Source.zip`.
2. Keep `VibraDesktop.c`, `login.h` and the platform folders together.
3. Install x64 MinGW-w64 and ensure GCC and windres are on your PATH.
4. Open a terminal in the extracted Vibra source folder and run:

```bat
windows\build.cmd
```

The app and setup executable are created in the `dist` directory.

Offline check:

```bat
dist\Vibra.exe --self-test
```

## 7. Uninstall

1. Quit Vibra from the system tray.
2. Open **Windows Settings → Apps → Installed apps**.
3. Select Vibra and choose **Uninstall**.

Personal data may remain in the local data folder. Back up any history or rules you want to keep.

---

# macOS guide

**Intel & Apple Silicon • Universal app • macOS 12 or later**

Your Mac must also support the required Homebrew packages. The test app is not notarized, so macOS may display a security warning.

## 1. Install Vibra

1. Download `Vibra-macOS-Universal.zip`.
2. Install [Homebrew](https://brew.sh) if it is missing.
3. Extract the entire ZIP archive.
4. Open `Install-Vibra.command`.
5. Enter `y` to install GTK 3 and PortAudio.
6. Launch Vibra from your `~/Applications` folder.

Use native Homebrew for your Mac architecture.

| Apple Silicon | Intel |
| --- | --- |
| `/opt/homebrew` | `/usr/local` |

- Keep GTK 3 and PortAudio installed.
- To update, quit Vibra and move the old app bundle to Trash before running the installer.

If required libraries are missing, run:

```bash
brew install gtk+3 portaudio
```

## 2. Connect your Groq API key

1. Create a key at [console.groq.com/keys](https://console.groq.com/keys).
2. Open **Settings** and enter your key.
3. Select a language and writing style.
4. Allow microphone access when macOS requests it.

The API key stays in memory for the session. You can enter it again next time or supply it through the `GROQ_API_KEY` environment variable.

## 3. Start dictating

| Action | Controls |
| --- | --- |
| Start recording | Click **Record** or press <kbd>F8</kbd> |
| Finish recording | Click **Finish** or press <kbd>F8</kbd> again |
| Discard recording | Press <kbd>Esc</kbd> |
| Use your transcript | Click **Copy transcript**, then paste |

- Vibra uses the system's default microphone.
- Keep Vibra focused when using keyboard shortcuts.
- Some keyboards require <kbd>Fn</kbd> + <kbd>F8</kbd>.
- Automatic pasting and global dictation shortcuts are currently Windows features.

## 4. History and automatic startup

- Keep up to **100** transcripts during the current session.
- History clears when Vibra exits.
- Language, style, custom instructions, dictionary and snippets are saved in `preferences.ini`. The key is not saved there.
- Startup is enabled on first launch through a per-user LaunchAgent.
- Open Settings and toggle **Start with macOS** to change it.
- Vibra requests a hidden launch at sign-in. Recording does not start automatically.
- If you move the app, turn startup off and back on from its new location. Check system login permissions if necessary.

## 5. Build from source

1. Extract `Vibra-C-Source.zip` and keep its files together.
2. Install Xcode Command Line Tools and native Homebrew.
3. From the extracted Vibra source folder, run:

```bash
bash macos/build.sh
```

4. Copy `dist/Vibra.app` into Applications before opening it.

Offline check:

```bash
dist/Vibra.app/Contents/MacOS/Vibra --self-test
```

The source build script compiles for the current Mac's architecture.

## 6. Uninstall

1. Disable **Start with macOS**.
2. Quit Vibra.
3. Move `Vibra.app` to Trash.

Back up local preferences you want to keep.

---

# Linux guide

**x64 & ARM64 • Debian, Ubuntu and compatible glibc-based desktops**

## 1. Install Vibra

### Debian and Ubuntu

Check your architecture:

```bash
dpkg --print-architecture
```

Download the corresponding package and run the matching command from your download folder.

**x64 (amd64)**

```bash
sudo apt install ./Vibra-amd64.deb
```

**ARM64 (aarch64)**

```bash
sudo apt install ./Vibra-arm64.deb
```

APT handles the required dependencies. Open Vibra from the applications menu.

### Other Linux distributions

Download `Vibra-Linux.tar.gz`.

Install these libraries and system components using your distribution's package manager.

- GTK 3.22 or later
- GLib 2.40 or later
- Cairo
- PortAudio 19 (`libportaudio.so.2`)
- libcurl 7.56 or later
- System CA certificates

Extract the archive and run the following in the extracted Vibra folder as a regular user.

```bash
sh install.sh
```

The script selects the correct CPU architecture. Launch Vibra from the applications menu.

## 2. Connect your Groq API key

1. Create a key at [console.groq.com/keys](https://console.groq.com/keys).
2. Open **Settings** and enter your key.
3. Choose a language and writing style.
4. Check microphone access and the system's default input device.

Enter the key each session or supply it through `GROQ_API_KEY`.

## 3. Start dictating

| Action | Controls |
| --- | --- |
| Start recording | Click **Record** or press <kbd>F8</kbd> |
| Finish recording | Click **Finish** or press <kbd>F8</kbd> again |
| Discard recording | Press <kbd>Esc</kbd> |
| Use your transcript | Click **Copy transcript**, then paste |

- F8 works while Vibra is focused.
- The app uses your system's default microphone.
- Global shortcuts and automatic pasting are currently Windows features.

## 4. History and automatic startup

- Keep up to **100** transcripts during the current session.
- History clears when you exit Vibra.
- Language, style, custom instructions, dictionary and snippets are saved in `preferences.ini` under the user configuration directory (normally `~/.config/vibra`). The API key is not saved there.
- Startup is enabled on first launch using XDG autostart.
- Toggle **Start with Linux** in Settings to change it.
- Vibra requests a minimized window at login. Desktop environments may override minimization.
- Signing in does not start microphone recording.

## 5. Build from source

Extract `Vibra-C-Source.zip` and keep the source files and platform folders together.

On Debian or Ubuntu, install the build dependencies:

```bash
sudo apt install build-essential pkg-config libgtk-3-dev portaudio19-dev libcurl4-openssl-dev dpkg-dev
```

From the extracted Vibra source folder, run:

```bash
sh linux/build.sh
```

The script builds a package for the current CPU architecture.

Offline check after installing the .deb:

```bash
/usr/bin/vibra --self-test
```

## 6. Uninstall

Turn off **Start with Linux** and quit Vibra first.

**Debian/Ubuntu**

```bash
sudo apt remove vibra-desktop
```

**Tarball installation**

Remove the following installed files.

- `~/.local/bin/vibra`
- `applications/vibra.desktop` under your data directory
- `icons/hicolor/256x256/apps/vibra.png` under your data directory

The data directory is normally `~/.local/share` or the location configured through `XDG_DATA_HOME`. Personal preferences may remain after uninstalling.

---

# Common features

## Voice dictation

- Speak naturally, including corrections and pauses.
- The waveform displays microphone activity in real time.
- The moving pencil indicates transcription or rewriting in progress.
- Press <kbd>Esc</kbd> while recording to discard the audio.
- Wait until processing is complete before recording again.

Try this in Clean mode.

> **Speak:** Um, meet at two, no, at three.
>
> **Possible result:** Meet at three.

## Seven AI writing styles

Choose a style to match what you are writing.

| Style | What it does |
| --- | --- |
| **Clean** | Removes filler words, repetition and spoken corrections. |
| **Email** | Formats text with suitable greetings, paragraphs and a professional tone. |
| **Chat** | Produces short, conversational messages. |
| **AI Prompt** | Converts a spoken request into a structured prompt for an AI tool. |
| **Notes** | Organizes ideas into clear bullet points. |
| **Custom** | Follows your own writing instructions. |
| **Raw** | Skips AI rewriting. Local dictionary and snippet rules still apply. |

- Use the built-in examples to compare the styles.
- Try custom instructions such as “Use British spelling” or “Keep the tone formal.”
- Check important names, dates and numbers before sending a transcript.

## Multilingual dictation

- Choose from **99 languages**, plus Auto-detect.
- English is the default language.
- Includes Telugu, Hindi, Tamil, Kannada, Spanish, French and many more.
- Select a specific spoken language if automatic detection is unreliable.

## Personal dictionary

Correct frequently misrecognized words, names, acronyms and phrases.

| Heard | Write |
| --- | --- |
| git hub | GitHub |
| a p i | API |
| kuber netties | Kubernetes |

Save up to **256** word or phrase replacements. Edit the dictionary to match your vocabulary.

## Smart snippets

Expand short spoken triggers into reusable text.

| Spoken trigger | Expanded text |
| --- | --- |
| my email | alex@example.com |
| my portfolio | https://example.com |
| my sign off | Best regards, Alex |

- Save up to **128** reusable snippets.
- Use snippets for addresses, email signatures, links and frequently used replies.
- For example, say “insert my email” to request your saved email address.

---

# Privacy and data

- Finishing a recording sends microphone audio to Groq over HTTPS.
- AI rewriting may send the transcript and custom writing instructions.
- Raw mode skips rewriting but still requires Groq for transcription.
- Windows encrypts the saved key using Windows DPAPI.
- macOS and Linux keep the entered key in memory for the session.
- Local preferences, dictionary entries, snippets and supported history are stored on your device.
- Keep API keys, personal configuration, snippets and transcripts out of public GitHub repositories.
- Review Groq's service terms and privacy practices before transmitting sensitive information.

---

# Troubleshooting

| Problem | What to do |
| --- | --- |
| Invalid key / HTTP 401 | Check and re-enter your Groq API key. |
| Rate limit / HTTP 429 | Check your Groq account limits and wait before retrying. |
| No speech detected | Check microphone permission, input level and device. Try a longer recording. |
| Incorrect language | Select the spoken language explicitly. |
| Windows shortcut fails | Check Pause Vibra, shortcut settings and conflicts with other programs. |
| macOS or Linux shortcut fails | Focus Vibra or use Record and Finish. |
| Windows paste fails | Copy the transcript from History and paste it manually. |
| macOS libraries missing | Install GTK 3 and PortAudio with Homebrew. |
| Linux package dependencies missing | Install the correct .deb using APT or resolve the listed libraries. |
| Network or transcription error | Check internet access and Groq availability. |
| Startup fails | Verify the Start with setting and system login permissions. |

---

# How Vibra works

## Native C and performance

- Written in C11 with platform-specific backends.
- Windows uses Win32, GDI, WinMM and WinHTTP.
- macOS and Linux use GTK 3, GLib, Cairo, PortAudio and libcurl.
- Audio capture uses an in-memory recording buffer.
- Windows supports recordings up to 10 minutes.
- macOS and Linux limit recordings to 10 minutes or 12 million samples, whichever comes first.
- A background worker handles transcription and rewriting to keep the interface responsive.
- Animation updates stop when idle to reduce background CPU use.
- No Electron or bundled browser engine.

## AI models

| Task | Model |
| --- | --- |
| English speech recognition | `whisper-large-v3-turbo` |
| Other languages and Auto-detect | `whisper-large-v3` |
| Optional AI rewriting | `openai/gpt-oss-20b` |

All three models are accessed through Groq.

---

# Release status

- **Windows x64** — Compiled. Offline text checks and installer extraction passed.
- **macOS Intel & Apple Silicon** — Cross-compiled into a universal application. Native installation and runtime testing remain.
- **Linux x64 & ARM64** — Cross-compiled into native executables and packaged. Native installation and runtime testing remain.

These are test releases without publisher certificates.

Microphone capture, live Groq transcription, automatic startup and copy/paste behavior still require testing on each target system. Offline self-tests check selected text processing behavior only.

If reporting a bug, include your operating system, CPU architecture, steps to reproduce and any error message. Remove your API key and private transcripts before sharing logs.
