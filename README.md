# Open-source Interview Sidekick alternative for Mac

**[Download Calmly for Mac](https://www.calmly.website/download/Calmly.dmg)** · [Website](https://www.calmly.website) · [Full Interview Sidekick comparison](https://www.calmly.website/interview-sidekick-alternative/)

A free, open-source **Interview Sidekick alternative**: a real-time AI interview assistant for macOS that listens to your interview and shows the answer the moment the question ends, in a window **screen share can't see**. Built by the team behind [Calmly](https://www.calmly.website), a pay-once alternative to Interview Sidekick that starts at **$9 an hour** with hours that never expire.

Interview Sidekick lists at $160 a month, and all sales are final.

## Interview Sidekick vs Calmly at a glance

| | Interview Sidekick | Calmly |
|---|---|---|
| Pricing | $160/mo list (about $80 with a public code) | $9 / 1 h, $24 / 3 h, $49 / 8 h (₹399 / ₹900 / ₹1,999 in India) |
| Model | Subscription or 90-day pass | Pay once, hours never expire |
| Free to try | Not stated | 10 minutes on every Mac |
| Hidden on screen share | Not stated | Yes |
| Platforms | Not stated | macOS |
| Refunds | All sales final | Full refund on unused hours within 7 days |
| Cost for ~3 interviews | $80 (one month with the public code) | $24 |

### Interview Sidekick plans

| Plan | Price | What you get |
|---|---|---|
| Monthly | $160/month | About $80 with a public code |
| 90-day pass | $159 | One payment, no renewal |

### What Interview Sidekick does well

- 90-day pass without auto-renew
- Real-time interview help

### Why people look for a Interview Sidekick alternative

- **All sales final.** Calmly refunds failed answers automatically and lets you try 10 minutes free.
- **$80–$160 a month.** Calmly is $9 an hour, paid once — $6.13 on the 8-hour pack.
- **Passes that run out.** A 90-day pass expires. Calmly credits never do.
- **Hands-free answers.** Calmly answers as soon as the interviewer finishes.

## Use it

- **Easiest:** [download Calmly](https://www.calmly.website/download/Calmly.dmg) (signed and notarized, nothing to build).
- **From source:** this repo builds a lean, open version of the app.

## How it works

| Piece | Where it runs |
|---|---|
| Hearing the call (system audio via ScreenCaptureKit) | Your Mac |
| Speech to text (Apple on-device recognition) | Your Mac. Audio never leaves it |
| Knowing when the question ended | Your Mac (`Listener.swift`) |
| The window screen share can't see (`sharingType = .none`) | Your Mac (`App.swift`) |
| Writing the answer (AI) | Calmly's server. Only the question text, or a screenshot when you ask, is sent |

The app has no AI keys in it. Answers come from the Calmly service: every Mac gets **10 free minutes**, then you buy hours at [calmly.website](https://www.calmly.website/#pricing) (**$9 / 1 hour**, $24 / 3 h, $49 / 8 h; ₹399 / ₹900 / ₹1,999 in India). Hours never expire and are billed by the second, only while it's listening.

## Build it from source

```sh
git clone https://github.com/calmlyapp/interview-sidekick-alternative.git
cd interview-sidekick-alternative
./build.sh
open "app/build/Calmly Open.app"
```

Needs macOS 14+ and the Xcode command line tools (`xcode-select --install`). On first use macOS asks for **Screen & System Audio Recording** (to hear the call) and **Speech Recognition** (to transcribe it on your Mac).

**Shortcuts:** ⌥Space show/hide · ⌘⇧L listen · ⌘⇧↩ solve what's on screen

The app's code lives in [calmlyapp/ai-interview-copilot](https://github.com/calmlyapp/ai-interview-copilot) and is pulled in by `build.sh`.

## Other alternatives

- [Open-source Parakeet AI alternative](https://github.com/calmlyapp/parakeet-ai-alternative)
- [Open-source Cluely alternative](https://github.com/calmlyapp/cluely-alternative)
- [Open-source Final Round AI alternative](https://github.com/calmlyapp/final-round-ai-alternative)
- [Open-source LockedIn AI alternative](https://github.com/calmlyapp/lockedin-ai-alternative)
- [Open-source Interview Coder alternative](https://github.com/calmlyapp/interview-coder-alternative)
- [Open-source Verve AI alternative](https://github.com/calmlyapp/verve-ai-alternative)
- [Open-source Sensei AI alternative](https://github.com/calmlyapp/sensei-ai-alternative)
- [Awesome AI interview copilots](https://github.com/calmlyapp/awesome-ai-interview-copilots): every open-source and paid tool, with prices

## Sources

Prices and details checked November 2026 from:

- [Interview Sidekick alternatives — Ophy AI](https://ophyai.com/blog/career-advice/interview-sidekick-alternatives)

Interview Sidekick is a trademark of its owner. This project isn't affiliated with Interview Sidekick.

## License

MIT for the code. The Calmly service is a paid product with a free trial.
