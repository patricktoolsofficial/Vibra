VIBRA  |  Desktop voice dictation
=================================

Speak into your microphone and turn your words into messages, notes,
emails or prompts. Vibra runs as a native C11 desktop app on Windows,
macOS and Linux. Groq handles speech recognition and optional rewriting.

You need a microphone, internet access and your own Groq API key.
Vibra does not transcribe offline.


01  CHOOSE YOUR DOWNLOAD
------------------------

- Windows x64                 Vibra-Setup-x64.exe
- macOS Intel and Apple Silicon
                              Vibra-macOS-Universal.zip
- Debian / Ubuntu x64         Vibra-amd64.deb
- Debian / Ubuntu ARM64       Vibra-arm64.deb
- Other glibc Linux desktops  Vibra-Linux.tar.gz
- Source and build scripts    Vibra-C-Source.zip

These are test builds without publisher certificates. Windows and macOS
may show a warning. The Mac app is not notarized.


02  INSTALL
-----------

Windows
- Quit any running copy of Vibra from the system tray.
- Run the setup file and confirm installation for your user account.
- Open Vibra from Start or the tray icon. No separate runtime is needed.

macOS
- The app targets macOS 12 or later. Your Mac must also support the
  required Homebrew packages.
- Install native Homebrew from https://brew.sh if needed.
- Use /opt/homebrew on Apple Silicon or /usr/local on Intel.
- Extract the entire ZIP and open Install-Vibra.command.
- Enter y to install GTK 3 and PortAudio and copy Vibra.app into
  ~/Applications. Keep both libraries installed.
- To update, quit Vibra and move the old app bundle to Trash first.

Debian or Ubuntu
- Run dpkg --print-architecture to check your CPU architecture.
- In the download folder, run the matching command.

  amd64    sudo apt install ./Vibra-amd64.deb
  arm64    sudo apt install ./Vibra-arm64.deb

Other Linux desktops
- Install GTK 3.22+, GLib 2.40+, Cairo, PortAudio 19, libcurl 7.56+
  and system CA certificates through your package manager.
- Extract the tarball. In the extracted Vibra folder, run sh install.sh
  as your regular user. The script selects x64 or ARM64 automatically.
- Open Vibra from your applications menu.


03  YOUR FIRST DICTATION
------------------------

1. Create a Groq API key at https://console.groq.com/keys
2. Open Settings and paste the key. On Windows, click Save key.
3. Choose your language and a writing style. Try Clean first.
4. Allow microphone access when prompted.
5. Say "Meet at two, no, at three." A possible result is "Meet at three."

Windows
- Click in the text field where you want the result.
- Hold Ctrl + Alt while speaking. Release to finish and paste.
- For hands-free recording, double-tap the shortcut. Tap once to finish.
- Keep the intended text field focused until the result appears.

macOS and Linux
- Click Record, then Finish. Alternatively, press F8 to start and
  press F8 again to finish while Vibra is focused.
- Some Mac keyboards require Fn + F8.
- Click Copy transcript and paste the result into your destination app.

All platforms
- Press Esc while recording to discard the audio.
- The waveform shows microphone activity. The moving pencil indicates
  processing. Wait for the result before starting another recording.


04  WRITING STYLES
------------------

- Clean       Remove filler words and apply spoken corrections.
- Email       Format a message with a greeting and paragraphs.
- Chat        Keep messages short and conversational.
- AI prompt   Turn a spoken request into a clear prompt for an AI tool.
- Notes       Organize ideas into short bullet points.
- Custom      Follow your own instructions, such as "Use British spelling."
- Raw         Skip AI rewriting. Local word and snippet rules can still
              change the transcript.

Use the built-in examples to compare styles. Review names, dates and
numbers before sending a message.


05  LANGUAGES, DICTIONARY AND SNIPPETS
--------------------------------------

- Choose from 99 languages or Auto-detect. English is the default.
- Examples include Telugu, Hindi, Tamil, Kannada, Spanish and French.
- Select a specific language if automatic detection is unreliable.

Dictionary
- Correct repeated recognition errors or enforce a preferred spelling.
- Set Heard to "git hub" and Write to "GitHub".
- Save up to 256 word or phrase replacements.

Snippets
- Expand a short spoken trigger into reusable text.
- Set the trigger to "my email" and the text to "alex@example.com".
- Say "insert my email" to use the saved address.
- Save up to 128 snippets for replies, links, addresses or signatures.


06  PLATFORM FEATURES
---------------------

Windows
- Change the global dictation shortcut and select a microphone.
- Pause Vibra to disable the shortcut during a call.
- Enable Restore clipboard to bring back previous clipboard text.
- With the "Press enter" command enabled, ending a dictation with
  "press enter" can submit the pasted message immediately. Disable
  this option if you prefer to review messages before sending.
- Search, copy or remove past dictations. History stores up to 500
  entries with writing style, word count and recording duration.

macOS and Linux
- Use the system's default microphone and the in-app F8 shortcut.
- Copy results manually. Session history keeps up to 100 entries
  and clears when the app exits.
- Save the language, style, custom instructions, dictionary and snippets
  in preferences.ini. The API key is separate.


07  START AT SIGN-IN
--------------------

- Startup is enabled during a fresh Windows installation or on the
  first launch on macOS and Linux. Signing in does not start recording.
- In Settings, switch Start with Windows, Start with macOS or
  Start with Linux on or off.
- Windows starts in the tray. macOS requests a hidden launch through
  a per-user LaunchAgent. Linux requests a minimized window through
  XDG autostart. The desktop may override this behavior.
- If you move the Mac app, turn startup off and back on at its new
  location. Check system login permissions if it still fails to open.


08  PRIVACY AND DATA
--------------------

- Finishing a recording sends microphone audio to Groq over HTTPS.
- Rewriting can also send the transcript and custom instructions.
- Raw mode still uses Groq for speech recognition.
- Windows protects the saved key with Windows DPAPI. Local history,
  preferences and rules are stored under %LOCALAPPDATA%\Vibra.
- On macOS and Linux, enter the key each session or supply it through
  GROQ_API_KEY. Vibra does not save it in preferences.ini.
- GTK preferences live in the vibra folder under the user's configuration
  directory, normally ~/.config/vibra on Linux.
- Keep API keys, history and personal configuration out of GitHub.
  Treat saved transcripts and snippets as private data.


09  TROUBLESHOOTING
-------------------

- Invalid key or HTTP 401 — Check the Groq key and enter it again.
- HTTP 429 — Check account limits and wait before retrying.
- No speech — Check microphone permission, input level and selected
  device. Try a longer recording.
- Wrong language — Select the spoken language explicitly.
- Shortcut fails — Check Pause Vibra and shortcut conflicts on Windows.
  On macOS and Linux, focus Vibra or click Record.
- Paste fails — Copy the result from History and paste it manually.
- Missing Mac libraries — Run brew install gtk+3 portaudio.
- Linux dependency error — Use apt for the matching .deb package.
- Connection error — Check internet access and Groq availability.


10  HOW IT WORKS
----------------

- The desktop app is written in C11. It uses no Electron or embedded
  browser. Separate scripts handle building and installation.
- Windows uses Win32, GDI, WinMM and WinHTTP.
- macOS and Linux use GTK 3, GLib, Cairo, PortAudio and libcurl.
- Recording uses an in-memory audio buffer. Windows supports up to
  10 minutes. The GTK limit is 10 minutes or 12 million samples,
  whichever comes first. Higher input rates shorten that limit.
- A worker thread handles transcription while the interface responds.
  Animation updates stop when idle to reduce background CPU use.
- English transcription uses whisper-large-v3-turbo. Other languages
  and Auto-detect use whisper-large-v3.
- AI rewriting uses openai/gpt-oss-20b through Groq.


11  BUILD AND TEST
------------------

Extract the source archive and run commands from the Vibra directory.
Keep VibraDesktop.c, login.h and the platform folders together.

Windows
- Install x64 MinGW-w64 with gcc and windres on PATH.
- Run windows\build.cmd to create the app and installer in dist.

macOS
- Install Xcode Command Line Tools and Homebrew.
- Run bash macos/build.sh to build for the current Mac.
- Copy dist/Vibra.app into Applications before opening it.

Debian or Ubuntu
- Install build-essential, pkg-config, libgtk-3-dev, portaudio19-dev,
  libcurl4-openssl-dev and dpkg-dev.
- Run sh linux/build.sh to create a .deb for the current architecture.

Offline checks
- Windows       dist\Vibra.exe --self-test
- macOS         dist/Vibra.app/Contents/MacOS/Vibra --self-test
- Linux         /usr/bin/vibra --self-test  (after .deb installation)

Release status
- Windows offline checks and installer extraction passed.
- The macOS and Linux packages were cross-compiled on Windows and
  inspected for architecture and package structure. They still need
  native installation and runtime testing.
- Verify microphone capture, live transcription, copy or paste, and
  sign-in behavior on each target system. Offline checks do not
  cover these features.


12  UNINSTALL
-------------

- Windows — Quit Vibra from the tray. Open Settings > Apps >
  Installed apps, select Vibra and choose Uninstall.
- macOS — Turn off login startup, quit Vibra and move Vibra.app to Trash.
- Debian / Ubuntu — Turn off startup and run sudo apt remove vibra-desktop.
- Linux tarball — Turn off startup and remove ~/.local/bin/vibra.
  Remove applications/vibra.desktop and icons/hicolor/256x256/apps/vibra.png
  from your data directory, normally ~/.local/share.
- Uninstalling can leave personal settings and saved data behind.
  Back up any rules or history you want before removing those files.
