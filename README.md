# A.L.A.N releases

*Autonomous Logic & Assistance Network*

**A voice-first personal assistant for macOS, with a live wall of panels across your displays.**

This repo holds the signed installers only. The source code is kept private.

![A.L.A.N across three displays](docs/wall.jpg)

*Screenshots use sample data.*

---

## Download

Get the latest **A.L.A.N-Setup-x.y.z.dmg** from the [Releases page](../../releases/latest).

Every DMG is signed with a Developer ID and notarised by Apple. It opens normally, with no security warnings.

## Install

1. Open the DMG and drag **A.L.A.N Setup** to Applications.
2. Open A.L.A.N Setup. The wizard takes about five minutes:
   - **About you:** your name, how Alan addresses you, and your city.
   - **AI brain:** Claude or OpenAI. Paste your API key.
   - **Voice:** paste your ElevenLabs key and pick a voice.
   - **Microphone:** pick your mic and check the level meter.
   - **Displays:** accept the suggested layout or drag panels around.
   - **Permissions:** what macOS will ask for, and why.
3. Alan installs his engine and opens the wall.

Keys go into your Keychain. They never leave your Mac in a file.

## Upgrade

A running A.L.A.N checks this repo every hour.

When a newer release is out, you get:

- an **"Update x.y.z available"** pill in the Core top bar, and
- one macOS notification per version.

Both wait until you are off any Teams or Zoom call.

From 0.1.30, click the pill to upgrade. A.L.A.N downloads the new DMG, checks its checksum and Apple signature, then opens Setup. Click **Upgrade now** to finish.

On older versions, download the new DMG and run A.L.A.N Setup again. It keeps your settings, keys and speech models. It replaces the apps, then restarts Alan. This usually takes a minute or two.

You can also check by hand: open A.L.A.N Setup and press **Check for updates**.

## You will need

- A Mac on macOS 14 or later. Apple silicon is recommended for fast local speech-to-text.
- An API key from [Anthropic](https://console.anthropic.com/settings/keys) or [OpenAI](https://platform.openai.com/api-keys).
- An [ElevenLabs](https://elevenlabs.io/app/settings/api-keys) key.
- A microphone. A close dynamic mic works best in a noisy room.

## Verify a download

Each release lists the SHA-256 of its DMG. Check yours in Terminal:

```bash
shasum -a 256 ~/Downloads/A.L.A.N-Setup-*.dmg
```

To confirm Apple's notarisation:

```bash
spctl -a -t open --context context:primary-signature -vv ~/Downloads/A.L.A.N-Setup-*.dmg
```

It should say `accepted` and `source=Notarized Developer ID`.

## Privacy

- **Your data stays on your Mac.** Alan's bridge listens only on 127.0.0.1.
- **Keys live in the Keychain.** Never in files.
- **Meeting guard.** While Teams or Zoom is on a call, Alan will not listen, speak or send anything.
- **WhatsApp is read-only.** Alan only sends text you type and press Send on.
- **Bookings need your yes.** Alan never pays, enters a card or creates accounts.
- **Original voice only.** Alan never imitates a real person's voice.

The update check sends one anonymous request to the GitHub API. It carries no personal data.

## Help

- Installer log: `~/Library/Logs/A.L.A.N/install.log`
- Settings: `~/Library/Application Support/A.L.A.N/config.json`
- Re-running Setup is always safe.
