# Changelog

## 0.4.0

### New features

- **Wake word sensitivity**, on a new **Settings** page in Voice Support:
  **Fewer false wakes**, **Balanced** (the default) or **Fewer misses**, for
  a home where satellites wake up when nobody called them, or don't answer
  often enough. It moves only close calls. A recording's details say which
  sensitivity it was checked at.
- "Okay Nabu" is checked more closely. A wake word the first check refused
  because it sounded more like "okay now" (or another near miss) now gets
  the second opinion too, and the second opinion can now reject a wake word
  the first check accepted when it is sure that was not it; the page says
  **Second opinion rejected what Kaldi accepted**. Of 1,868 real wake words
  recorded on Voice PEs, 91.9% are accepted instead of 87.7%. Of 4,732
  stretches of speech, music and television, 8 are accepted instead of 39.
- "Hey Jarvis" gets the same two checks. Of 120 Hey Jarvis recordings one
  household sent us, 116 are now right instead of 109.
- Wake word debugging, **Keep wake word audio** and the recordings it kept,
  moved to their own **Debug** page.

### Bug fixes

- After a wake word the second opinion let through, speech-to-text no
  longer starts inside the wake word and hears "Abu, turn on the light". It
  starts no more than 0.3 s before the wake word was detected.

### Other changes

- The app is built on Home Assistant's base image `trixie-2026.11.1`.

## 0.3.1

### New features

- The log says when a wake word was let through without being checked:
  `accepted without a check` when the app has no checker for it, and
  `not checked` when the satellite sent no wake word audio. A false wake-up
  that came through this way can now be told apart from one the app checked.
  With **Keep wake word audio** on, the Voice Support page keeps the first
  kind too.
- The app is ready for satellites that name a wake word with more words
  around it, such as the Linux Voice Assistant's `Internal - MWW - Okay Nabu`.
  They are checked once Home Assistant sends such names to the app, which it
  doesn't yet.

### Bug fixes

- Fewer false wake-ups from phrases that sound like "Okay Nabu", such as
  "okay nebula". Since 0.2.2 the app could stop comparing a phrase with a
  sound-alike before the sound-alike had won; it now always finishes. A check
  takes a little longer: about 60 ms more on a Home Assistant Green.

## 0.3.0

### New features

- A **Voice Support** page in the sidebar, for finding out why a wake word
  was refused or let through. Turn on **Keep wake word audio** and every wake
  word a satellite asks the app to check is kept, so you can play it, see
  what the app made of it, and tag whether the wake word was really there.
  **Download** makes a zip to attach to an issue. The newest 500 are kept,
  and they are not put in backups.

### Bug fixes

- A command that does not start with a spoken wake word, such as a follow-up
  question or a Voice PE woken by its button, ends when you stop speaking
  instead of after 15 seconds.
- The app starts again on x86 processors older than x86-64-v2, such as a
  Proxmox virtual machine with CPU type `kvm64`. A future version will need
  x86-64-v2, and the log now says so; in a virtual machine, changing the CPU
  type to `host` is enough.
- A wake word whose checker fails to start is no longer offered to Home
  Assistant. Before, every wake word for it was accepted without a check.
- The app no longer sends telemetry to Microsoft from the speech model
  library it uses.
- The app reports its real version instead of 0.1.0.

## 0.2.2

### New features

- When more than one voice satellite hears the same wake word, the one that
  heard you best answers and the others go back to listening, instead of
  whichever was checked first.
- Wake words are checked faster on slower machines: typically 0.8 seconds
  instead of 1.3 on a Home Assistant Green. A satellite is far less likely
  to give up waiting for the check and ignore a real wake word.

### Bug fixes

- "Okay Nabu" said as "NAH-boo" or "nuh-BOO", as many British, Australian
  and New Zealand speakers say it, is no longer refused.
- When a satellite stopped listening while its wake word was still being
  checked, the next satellite's check could be slowed down and miss its
  deadline.

## 0.2.1

### Bug fixes

- The app now starts on x86-64 computers whose processor lacks AVX2, such as
  the Dell Optiplex 990. It used to stop at startup with an illegal
  instruction error.
- When a wake word is refused because it sounded more like a similar word,
  the log now names that word.

## 0.2.0

### New features

- Wake words that the first check refuses now get a second opinion from a
  larger speech model, so far fewer real wake words are ignored. The model
  (about 174 MB) is downloaded the first time the app starts.
- Speech-to-text now starts where the wake word ends, so a command said
  straight after the wake word keeps its first word more often.

### Bug fixes

- Fix wake word verdicts getting out of step after a run ended while its
  wake word was still being checked.

## 0.1.1

### Bug fixes

- Allow installation on Home Assistant 2026.12 development and beta builds.

## 0.1.0

- Initial release.
