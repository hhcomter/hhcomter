# Hi, I'm KOUKOU

I'm a game designer and solo creator from Taiwan. I design, build and playtest games in Godot with the help of AI agents.

<p align="center"><a href="https://x.com/hhcom4516/status/2139163637055095168"><strong>Game demos</strong></a> &nbsp;·&nbsp; <a href="https://github.com/hhcomter/KouFlow"><strong>KouFlow</strong></a> &nbsp;·&nbsp; <a href="https://x.com/hhcom4516"><strong>Find me on X</strong></a></p>

## Featured games

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=mKVJP7cqhTw"><img src="hell-movers-trailer-cover.jpg" alt="HELL MOVERS official reveal trailer" width="100%"></a>
<h3>HELL MOVERS</h3>
<p><strong>Physics-based comedy horror</strong></p>
<p>You're an employee of the most unreliable moving company in hell. Move furniture, work with unpredictable coworkers, and discover what's really going on behind the job.</p>
<p>Godot 4 · 3D · PC · Steam planned</p>
<a href="https://www.youtube.com/watch?v=mKVJP7cqhTw"><strong>▶ Watch the official reveal trailer</strong></a>
</td>
<td width="50%" valign="top">
<a href="https://x.com/hhcom4516/status/2139153819900826105"><img src="portfolio/lily-gameplay.png" alt="Lily and a creature in the game, with its AI monitor" width="100%"></a>
<h3>HELL OF A START: Lily's Not Home</h3>
<p><strong>AI-driven horror sandbox</strong></p>
<p>Watch Lily and the creatures around her make their own decisions in a procedurally generated house. Experiment with their behavior, physics and real-time destruction.</p>
<p>Godot 4 · 3D · Windows and iOS builds</p>
<a href="https://x.com/hhcom4516/status/2139153819900826105"><strong>▶ Watch actual gameplay</strong></a>
</td>
</tr>
</table>

Both games are playable works in progress. I'm responsible for their design, creative direction and playtesting. My agents help with code, art, research, debugging and iteration.

## Inside HELL MOVERS

The comedy gradually gives way to horror. These are actual shots from the game.

<p align="center">
<img src="portfolio/hell-movers-gameplay.png" alt="Lily playing HELL MOVERS on a television" width="49%">
<img src="portfolio/hell-movers-hallway.png" alt="Lily in the candlelit hallway" width="49%">
</p>

<a href="https://www.youtube.com/watch?v=mKVJP7cqhTw"><img src="portfolio/hell-movers-lighting.jpg" alt="Four real in-game shots of the living room and dark corridors" width="100%"></a>

**[▶ Watch the full PV on YouTube](https://www.youtube.com/watch?v=mKVJP7cqhTw)**

## Inside Lily's Not Home

A little girl, a house that changes, and creatures with their own behavior. The interface lets you watch, change cameras and interact with the simulation.

<p align="center">
<img src="portfolio/lily-01.jpg" alt="Lily in the dark corridor" width="49%">
<img src="portfolio/lily-04.jpg" alt="Lily carries a lantern through the house" width="49%">
<img src="portfolio/lily-physics.jpg" alt="Lily and physical objects in the house" width="49%">
<img src="portfolio/lily-creature.jpg" alt="A creature encounters Lily in the hallway" width="49%">
<img src="portfolio/lily-02.jpg" alt="Lily's close-up character and clothing design" width="49%">
<img src="portfolio/lily-03.jpg" alt="Lily's reaction in the simulation" width="49%">
</p>

<details open>
<summary><strong>Character selection, camera modes, direct control and settings</strong></summary>

<img src="portfolio/lily-interface.jpg" alt="Six actual interface screens: gameplay, character selection, camera modes, direct control, settings and tutorial" width="100%">

</details>

**[▶ Watch Lily's actual gameplay](https://x.com/hhcom4516/status/2139153819900826105)** · **[Watch both games in action](https://x.com/hhcom4516/status/2139163637055095168)**

## KouFlow — my open-source agent workflow

**[github.com/hhcomter/KouFlow](https://github.com/hhcomter/KouFlow)**

KouFlow started because I wanted agents to stop repeating work, wasting tokens and claiming success without testing. Three simple commands — **Kou, Go, Rush** — help them understand the goal, choose the right workflow, collaborate and verify the result.

It's Chinese-first and designed to work across different AI coding tools.

## What I'm testing with AI agents

- **Game development:** I want to try Grok 5 on my actual projects, especially rendering, physics, autonomous NPCs, optimization and long-running coding tasks.
- **A small agent team:** GitHub webhooks wake my Grok Bots when a check fails or a build finishes. On a practice project, two tasks went from open to merged in about 4.5 minutes without manual coding.
- **Cloud Mac:** I built an iOS app using Grok's cloud Mac and installed it on my iPhone.
- **AI web drama:** Grok Bots help run a writers' room and release schedule; produced with Muse. Watch [EP11](https://www.bilibili.com/video/BV1jnUEzHEPn/), [EP12](https://www.bilibili.com/video/BV1C3UnzKEa9/), [EP13](https://www.bilibili.com/video/BV1r1Uxz7Eef/) and [EP15](https://www.bilibili.com/video/BV1SeSwzhEad/).
- **Hardware:** [Bluetooth voice chat on an ESP32 board](https://github.com/meta/muse-gadget-sdk/issues/866).

<details>
<summary><strong>My longer-term plan: a one-person studio, run like a company</strong></summary>

I want to treat agents as coworkers. I talk to one producer, who turns my goals into work for the teams and brings back results. Each team has a lead that reviews work before it ships. The diagram is the plan, not a claim that all ten teams are already live.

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

</details>

---

## 中文介紹

我是 KOUKOU，來自台灣的遊戲企劃與獨立創作者。我負責遊戲設計、創意方向及實際試玩，透過多個 AI agent 協作完成開發。

- **[地獄搬家王｜HELL MOVERS](https://www.youtube.com/watch?v=mKVJP7cqhTw)**：3D 物理搬家與喜劇恐怖遊戲。玩家加入地獄最不靠譜的搬家公司，與同事一起搬運、探索背後的故事。
- **[天崩開局：莉莉不在家｜Lily's Not Home](https://x.com/hhcom4516/status/2139153819900826105)**：恐怖沙盒，莉莉與怪物具備自主行為，搭配程序生成房屋、物理互動與即時破壞。
- **[KouFlow｜KOU 流](https://github.com/hhcomter/KouFlow)**：我開源的 AI 工作流程，目標是減少無效工作和 Token 消耗，讓 agent 更有效率地協作、驗證成果。

我希望用 Grok 5 接手後續開發，讓它在真正的遊戲專案中面對渲染、效能、物理、NPC 與長任務的挑戰。如果你也在研究這些方向，歡迎在 [X](https://x.com/hhcom4516) 私訊交流。我可以提供更多遊戲影片、試玩版本及設計文件。
