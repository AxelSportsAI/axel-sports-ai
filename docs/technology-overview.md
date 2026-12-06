# Technology overview

This page explains **what** our technology does, not how it is implemented. Axel's source code, models and analysis algorithms are proprietary.

## Architecture at a glance

```
 ┌──────────────────────────┐        ┌───────────────────────────────┐
 │  Mobile app (iOS/Android)│        │  Cloud services                │
 │  • one codebase (Flutter)│  ───►  │  • social graph, feed, posts   │
 │  • on-device pose        │  ◄───  │  • AI Companion (language,     │
 │    estimation            │        │    voice, sports knowledge)    │
 │  • video capture/replay  │        │  • video catalogue & ranking   │
 └──────────────────────────┘        │  • daily news generation       │
                                     └───────────────────────────────┘
```

## Building blocks

- **Cross-platform mobile app.** One Flutter codebase for iPhone and Android, in 10 languages.
- **On-device movement analysis.** Body landmarks are detected on the phone from a normal video. Our own analysis layer turns them into sport-specific measurements, finds the key moments of a movement and compares them with reference movements.
- **AI Companion.** Large language models and speech technology, grounded in a curated sports knowledge base (sports-science articles and coaching material) so that Axel's answers stay about sport and stay useful.
- **Video understanding at scale.** A catalogue of sports videos, classified by sport and language, refreshed continuously, so every sport gets its own Feed.
- **Daily news.** Sports news gathered, checked and told in the user's language.
- **Cloud infrastructure.** Managed, serverless services that scale with usage.

## Privacy and security

- Players can delete their own analyses and their account at any time.
- No keys, credentials or user data are ever published in our public repositories.
- To report a security issue: hello@tennisai.net (subject « Security »).

## Open source from the team

We publish small, general-purpose tools that help the community, for example [pose-angles](https://github.com/AxelSportsAI/pose-angles) (joint angles from MediaPipe landmarks). They are written separately from Axel's proprietary code.
