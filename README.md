# Hi, I'm KOUKOU

Solo creator and indie developer in Taiwan, with a game design degree. 

## Open-source project

**Creator of [KouFlow](https://github.com/hhcomter/KouFlow)** — An open-source, Chinese-first AI workflow built around three simple commands: **Kou, Go, Rush**. Designed to turn ideas into verified results with less friction and smarter agent collaboration.

## How I use Grok
- **Writers' room:** a team of Grok Bots came up with the ideas for EP11, EP12, EP13 and EP15 of my AI-made web drama on Bilibili, an office comedy starring AI models as coworkers. They also run its release schedule.
- **Game brainstorming:** I use Grok to work through ideas for my games.
- **Bots that wake up on their own:** my Grok Bots are connected to a GitHub project by webhook. They sleep until something needs them, such as a failed check or a finished build, and then report to me. Tested end to end on a small practice game.
- **iOS builds on Grok's cloud Mac:** I have built an iOS app on it and installed it on my iPhone.

## What I'm making
- **AI web drama** (in Chinese), ideas by my Grok Bot team, produced with Muse: [EP11](https://www.bilibili.com/video/BV1jnUEzHEPn/), [EP12](https://www.bilibili.com/video/BV1C3UnzKEa9/), [EP13](https://www.bilibili.com/video/BV1r1Uxz7Eef/), [EP15](https://www.bilibili.com/video/BV1SeSwzhEad/)
- **HELL MOVERS:** a 3D physics comedy-horror game in Godot 4 about the most unreliable moving company in hell. From first demo to v2.37 in four days, aiming for Steam. Watch the [reveal trailer](https://www.youtube.com/watch?v=mKVJP7cqhTw).

  [![Watch the HELL MOVERS reveal trailer](hell-movers-trailer-cover.jpg)](https://www.youtube.com/watch?v=mKVJP7cqhTw)

- **HELL OF A START: Lily's Not Home:** a second game set in the same world, also in Godot 4. Version 3.3 was built for Windows and iOS on December 27, 2026.

- **[Bluetooth voice chat on an ESP32 board](https://github.com/meta/muse-gadget-sdk/issues/866):** a field report from my hardware project.

## Building with Grok: a one-person studio, run like a company

I want to treat Grok Bots as coworkers, not as a chat window. I talk to one bot, the **Producer**. It breaks my goal into tasks, hands them to the team leads, and brings me back one report a day. Each team has a lead bot that checks the work before it moves on.

```mermaid
flowchart TD
    Me(["Me: vision and final say"]) <--> P["Producer Bot: my single point of contact"]
    P --> Plan["Planning"]
    P --> Make["Making"]
    P --> Ship["Shipping"]
    Plan --> R["Research team"]
    Plan --> D["Game design team"]
    Plan --> S["Story and localization team"]
    Make --> A["Art team"]
    Make --> C["Code team"]
    Make --> U["Audio team"]
    Ship --> Q["QA team"]
    Ship --> O["Optimization team"]
    Ship --> K["Marketing and release team"]
    Ship --> F["Player feedback team"]
    F -. what players say .-> P
```

| Team | What it does |
| --- | --- |
| Research | Finds references, studies other games, checks facts before we build |
| Game design | Turns ideas into rules, levels and task lists |
| Story and localization | Dialogue, item text, translations |
| Art | Concepts, textures and 3D assets with Grok Build |
| Code | Directs Codex and Claude Code on a cloud computer, one task per agent |
| Audio | Footsteps, doors, creatures, music |
| QA | Plays every build first and reports crashes and stutters with steps to repeat them |
| Optimization | Frame rate, load times, and the iOS version on Grok's cloud Mac |
| Marketing and release | Trailers, store page, YouTube and Bilibili |
| Player feedback | Reads comments, drafts replies, sends the useful ones back to the Producer |

**House rules**
- One owner per task, and no two agents edit the same files at once
- A team lead reviews the work, then QA tests it, then it ships
- Anything that spends money, gets published or can't be undone waits for my yes
- Every decision is written down, so any bot can pick up where another stopped

**Where it stands today**
- **Running:** the writers' room and its release schedule.
- **Tested:** on a small practice game, two task tickets went from open to merged in about four and a half minutes with nobody touching them. Coding agents made the changes, automatic checks approved them, and my Grok Bots were notified when the work was ready.
- **Next:** bring my real games into the same pipeline, starting with Lily's Not Home. The full team above is still the plan.
