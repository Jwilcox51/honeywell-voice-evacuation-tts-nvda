# Honeywell Voice Evacuation TTS

Version 0.1.0, by Johnathon Wilcox.

Separate NVDA add-on for Honeywell voice evacuation only, filtered from
playlist https://youtube.com/playlist?list=PLhScs1BKwr93dUMBfyfpmjp3mqQUsgobk
Sample from test 29, Honeywell Fire Alarms (Wheelock MT Horn Strobes) (https://youtu.be/6QtQU7ww1jg), system voice only about 17:43-17:57.
HONEST LABEL: test 29 fire signals are Wheelock MT horn/strobes; the only system voice found is the carbon-monoxide voice message at about 17:43. That CO voice sample is included; a Honeywell fire voice-evacuation sample is still pending.

- **NVDA+Alt+H** — Honeywell
- **NVDA+Alt+0** — stop

Goal synthesizer Ctrl+Insert+S, voice only no fallback. Prototype sample
player, not a full synthesizer yet, never a real alarm. Not tested in NVDA
on Windows yet.

## Credits
Built with Muse from Meta (Angie), working with Johnathon Wilcox. Copilot not used as of 0.1.0.

## AI disclosure for NV Access review

Built with Muse from Meta (Angie), working with Johnathon Wilcox. GitHub collaboration has been requested; GitHub Copilot had not been used as of this version. This disclosure is included so NV Access can verify how the add-on was created before release.

## Python compatibility

Compatible with current Python version used by NVDA 2026 and later: Python 3.13, 64-bit. Pure Python, no native DLLs; compatible with both 64-bit NVDA 2026+ (Python 3.13) and older 32-bit NVDA, subject to API/testing.

