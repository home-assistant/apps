# Changelog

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
