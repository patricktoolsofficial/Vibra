VIBRA | Desktop voice dictation
================================

Speak into your microphone and turn your words into messages, notes, emails or prompts. Vibra is a native C11 desktop app. Groq handles speech recognition and optional rewriting. You need a microphone, internet access and your own Groq API key. Vibra does not transcribe offline.
Choose your system below. Common features and troubleshooting follow the three platform guides.

WINDOWS GUIDE
=============
Download and install: Choose Vibra-Setup-x64.exe for Windows x64. These are test builds without publisher certificates; Windows may show a warning.
Quit any running copy from the system tray. Run the setup file and confirm installation for your user account. Open Vibra from Start or the tray icon. No separate runtime is needed.
Set up: Create a Groq API key at https://console.groq.com/keys. Open Settings, paste the key and click Save key. Choose your language and a style; try Clean first. Allow microphone access when prompted.
Dictate: Click the destination text field, hold Ctrl + Alt while speaking, then release to finish and paste. For hands-free recording, double-tap the shortcut and tap once to finish. Keep the field focused until the result appears.
Settings: Change the global shortcut or microphone, pause Vibra during a call, and enable Restore clipboard if desired. "Press enter" can submit a pasted message immediately; disable it to review before sending.
History and data: Search, copy or remove up to 500 past dictations. Windows protects the saved key with DPAPI; history, preferences and rules are under %LOCALAPPDATA%\Vibra.
Startup: Enabled during a fresh installation; switch Start with Windows on or off in Settings. Vibra starts in the tray. Signing in does not start recording.
Build: Extract Vibra-C-Source.zip and keep VibraDesktop.c, login.h and platform folders together. Install x64 MinGW-w64 with gcc and windres on PATH; run windows\build.cmd. Offline check: dist\Vibra.exe --self-test
Uninstall: Quit Vibra from the tray, then choose Uninstall under Settings > Apps > Installed apps. Personal settings and data may remain; back up desired rules or history before removing them.

macOS GUIDE
===========
Download Vibra-macOS-Universal.zip for Intel or Apple Silicon. The app targets macOS 12 or later and requires supported Homebrew packages. The test app is not notarized and macOS may show a warning.
Install: Install native Homebrew from https://brew.sh if needed: /opt/homebrew on Apple Silicon or /usr/local on Intel. Extract the entire ZIP and open Install-Vibra.command. Enter y to install GTK 3 and PortAudio and copy Vibra.app into ~/Applications. Keep both libraries installed.
To update, quit Vibra and move the old app bundle to Trash first. If libraries are missing, run brew install gtk+3 portaudio.
Set up: Create a Groq key at https://console.groq.com/keys. Enter it in Settings each session or provide GROQ_API_KEY. Choose a language and style; try Clean first. Allow microphone access when prompted.
Dictate: Click Record, then Finish; or press F8 to start and F8 again to finish while Vibra is focused. Some Mac keyboards require Fn + F8. Click Copy transcript and paste it into your destination app.
Data: Vibra uses the system default microphone. Session history keeps up to 100 entries and clears on exit. Language, style, custom instructions, dictionary and snippets are saved in preferences.ini; the API key is separate and is not saved there.
Startup: Enabled on first launch; change Start with macOS in Settings. Vibra requests a hidden launch through a per-user LaunchAgent. After moving the app, toggle startup off and on at its new location; check login permissions if needed.
Build: Extract Vibra-C-Source.zip, keeping VibraDesktop.c, login.h and platform folders together. Install Xcode Command Line Tools and Homebrew; run bash macos/build.sh. Copy dist/Vibra.app into Applications before opening it.
Offline check: dist/Vibra.app/Contents/MacOS/Vibra --self-test. To uninstall, turn off login startup, quit Vibra and move Vibra.app to Trash. Back up any settings or data you want to keep first.

LINUX GUIDE
===========
Downloads: Debian or Ubuntu x64 uses Vibra-amd64.deb; ARM64 uses Vibra-arm64.deb. Other glibc Linux desktops use Vibra-Linux.tar.gz. Run dpkg --print-architecture to check your CPU architecture.
Debian/Ubuntu install: In the download folder, run sudo apt install ./Vibra-amd64.deb for amd64 or sudo apt install ./Vibra-arm64.deb for arm64.
Other Linux desktops: Install GTK 3.22+, GLib 2.40+, Cairo, PortAudio 19, libcurl 7.56+ and system CA certificates. Extract the tarball and run sh install.sh as your regular user in the extracted Vibra folder. Open Vibra from the applications menu.
Set up: Create a Groq key at https://console.groq.com/keys. Enter it in Settings each session or provide GROQ_API_KEY. Choose a language and style; try Clean first. Allow microphone access when prompted.
Dictate: Click Record, then Finish; or press F8 to start and F8 again to finish while Vibra is focused. Click Copy transcript and paste the result into your destination app.
Data: Vibra uses the system default microphone. Session history keeps up to 100 entries and clears on exit. Language, style, custom instructions, dictionary and snippets are saved in preferences.ini under the user configuration directory, normally ~/.config/vibra. The key is not saved there.
Startup: Enabled on first launch; change Start with Linux in Settings. Vibra requests a minimized window through XDG autostart, though the desktop may override this. Signing in does not start recording.
Build: Extract Vibra-C-Source.zip and keep VibraDesktop.c, login.h and platform folders together. On Debian/Ubuntu install build-essential, pkg-config, libgtk-3-dev, portaudio19-dev, libcurl4-openssl-dev and dpkg-dev; run sh linux/build.sh.
Check after .deb install: /usr/bin/vibra --self-test. To uninstall a .deb, turn off startup and run sudo apt remove vibra-desktop. For the tarball, remove ~/.local/bin/vibra and the applications/vibra.desktop and icons/hicolor/256x256/apps/vibra.png files under ~/.local/share.

COMMON FEATURES
===============
Try saying "Meet at two, no, at three." A possible result is "Meet at three." Press Esc while recording to discard audio. The waveform shows microphone activity; the moving pencil indicates processing. Wait for the result before starting another recording.
Writing styles: Clean removes filler and applies spoken corrections; Email formats a message; Chat is short and conversational; AI prompt turns a request into a prompt; Notes makes bullets; Custom follows your instructions; Raw skips AI rewriting but local rules can still change the transcript.
Use built-in examples to compare styles. Review names, dates and numbers before sending. Choose from 99 languages or Auto-detect; English is the default. Select a specific language if detection is unreliable.
Dictionary: Correct repeated recognition errors or enforce preferred spelling. Set Heard to "git hub" and Write to "GitHub", for example. Save up to 256 word or phrase replacements.
Snippets: Expand a spoken trigger into reusable text. For example, set "my email" to an address and say "insert my email". Save up to 128 snippets for replies, links, addresses or signatures.
Privacy: Finishing a recording sends microphone audio to Groq over HTTPS. Rewriting can also send the transcript and custom instructions. Raw still uses Groq for speech recognition. Keep API keys, history and personal configuration out of GitHub; treat transcripts and snippets as private.
Troubleshooting: HTTP 401 or invalid key: check and re-enter the Groq key. HTTP 429: check account limits and wait. No speech: check microphone permission, level and device; try a longer recording. Wrong language: select it explicitly.
If a shortcut fails on Windows, check Pause Vibra and shortcut conflicts. On macOS or Linux, focus Vibra or click Record. If paste fails, copy the result from History manually. For Linux .deb dependency errors, use apt; for connection errors, check internet and Groq availability.
Release status: Windows offline checks and installer extraction passed. macOS and Linux packages were cross-compiled and inspected for architecture and package structure, but still need native installation and runtime testing. Verify microphone capture, live transcription, copy or paste, and sign-in on each target.
How it works: Vibra is written in C11 without Electron or an embedded browser. Windows uses Win32, GDI, WinMM and WinHTTP; macOS and Linux use GTK 3, GLib, Cairo, PortAudio and libcurl. A worker handles transcription while the interface responds.
Recording uses an in-memory buffer. Windows supports up to 10 minutes; GTK is limited to 10 minutes or 12 million samples, whichever comes first. English uses whisper-large-v3-turbo; other languages and Auto-detect use whisper-large-v3. AI rewriting uses openai/gpt-oss-20b through Groq.
