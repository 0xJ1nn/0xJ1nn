<div align="center">

# I ship consumer apps. Solo.

**An emulator, a keyboard, a chat app, a trading workstation, and whatever's next. One person, no committee.**

[![ezCORE](https://img.shields.io/badge/ezCORE-emulator-007BFF?style=for-the-badge&labelColor=0F1825)](https://github.com/0xJ1nn/ezcore)
[![KliKey](https://img.shields.io/badge/KliKey-keyboard-111111?style=for-the-badge&labelColor=0F1825)](https://0xj1nn.github.io/klikey-legal/)
[![ezCHAIN](https://img.shields.io/badge/ezCHAIN-trading-16A34A?style=for-the-badge&labelColor=0F1825)](https://github.com/0xJ1nn/ezchain)
[![Sponsor](https://img.shields.io/badge/sponsor-%E2%99%A5-FF4D8D?style=for-the-badge&labelColor=0F1825)](https://github.com/sponsors/0xJ1nn)

</div>

I build these on my own. Most of them keep your data on your device: your saves, your keys, your typing.
The exception is FlashChat, a chat app — it needs a server to work at all, so it is the only thing here that has one.
I would rather say that plainly than pretend a social app is local-first.

Some are live products with real users. Some are works in progress, and the table says which is which.

## What I'm building

| Project | What it is | Status |
|---|---|---|
| **[ezCORE](https://github.com/0xJ1nn/ezcore)** | One emulator app for NES, SNES, GB/GBC, GBA, N64, PS1, DS, DOS and more. Each system is a core you add or remove like an app. | **WIP** · GPL-3.0 · Linux + Android builds out, macOS/Windows/iOS build from source |
| **KliKey** | iOS + Android keyboard. 34 themes, 28 voices, 73 languages, a keyboard you build yourself. | **Live** · App Store + Google Play · no data collected |
| **[ezCHAIN](https://github.com/0xJ1nn/ezchain)** | Self-hostable, multi-chain trading workstation. Real append-only ledger, plugin strategies, agent/MCP surface. | **WIP** · paper trading today · live execution only once the readiness gate passes |
| **FlashChat** | Global friendship chat: rooms, voice notes, calls, translation. | **Live** · Google Play + App Store · 18+ |
| **[Solana Python libs](https://github.com/0xJ1nn?tab=repositories&q=solana+pump+dexscreener+jupiter)** | RPC client with circuit breaking, DexScreener, Jupiter, pump.fun and PumpSwap clients, a trade firehose. | **Live** on PyPI |

## How I work

- **Design first, then code.** Screens are designed before they are built, and the build is checked against the design pixel by pixel.
- **No claimed number without a file behind it.** If a README says a thing works, there is a test, a recording or a release attached.
- **Ship small.** One issue, one branch, one pull request, checks, merge. Never a big-bang branch.

## Help wanted

I'm one person and the queue is longer than the week.

- **ezCORE** — test a build on Windows, macOS, iOS or an Android device and tell me what booted, what drew a
  frame, what fell over. That report is worth more than a star.
- **ezCHAIN** — strategy plugin authors and people who have reconciled a trading ledger before. Read
  [`docs/PRODUCTION-READINESS.md`](https://github.com/0xJ1nn/ezchain/blob/main/docs/PRODUCTION-READINESS.md)
  and tell me what is missing.
- **Both** — issues with steps to reproduce. I read every one.

If you want to fund the time instead:
**[GitHub Sponsors ♥](https://github.com/sponsors/0xJ1nn)** — it buys hours, not equity, and nothing here is an
investment.

<div align="center">

*Work in progress, in public. That is the whole strategy.*

</div>
