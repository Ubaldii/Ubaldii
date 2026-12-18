# Hi, I'm Cristian 👋

**Software Developer** · web apps with **C# / .NET** and JavaScript · game dev with **Unity**

I like small, well-finished tools: clear architecture, tested logic, a README that explains the *why*.
I work every day with AI as a pair programmer, with rules I write myself.

📍 Bologna, Italy · 💼 **Open to new opportunities** · 🇮🇹 Italian / 🇬🇧 English

---

## 🧰 Stack

**Backend** · C# · ASP.NET Core MVC · EF Core · .NET · Python · SQLite · xUnit

**Frontend** · JavaScript (vanilla) · HTML / CSS · SVG · Tailwind CSS · React · Angular · jQuery 

**Games** · Unity 6 (URP) · C# · Netcode for GameObjects

**Tooling** · Git / Git LFS · GitHub Actions · Claude Code · trunk-based workflow with small PRs

---

## 🤖 How I work

I build with **[Claude Code](https://claude.com/claude-code)** every day, as a pair programmer rather than a code generator. What I bring is the design, the rules and the review; Claude helps me move faster inside them.

- **Context lives in the repo.** Every project has a `CLAUDE.md` with the stack, a map of the files, conventions and known traps, so each session starts from the same ground truth.
- **Rules the AI has to follow.** Architecture, Git and comment rules are written down in `.claude/rules/`. When a request goes against a rule, the rule wins, and it changes only through a PR.
- **Decisions are written, not remembered.** Design notes, decisions and roadmaps sit in `docs/` or an Obsidian vault, and new decisions get written back there.
- **Guard rails around the AI too.** Git hooks, CI checks on every PR, tests on the pure logic, small PRs that I read before merging.
- **My setup is public:** [claude-setup](https://github.com/Ubaldii/claude-setup) holds my agents for web development (implementation, review, issue writing, docs research), the skills that coordinate them and my global rules. Small changes stay in the main session; large ones go to one agent per vertical slice, then an independent reviewer.

---

## ⭐ Featured projects

### 🎯 [Radial Menu](https://github.com/Ubaldii/radial-menu) · [live demo](https://Ubaldii.github.io/radial-menu/)
A radial navigation menu in **SVG, CSS and vanilla JavaScript**, with zero dependencies.
Three themes (Dark Glass, Neon, Liquid Glass), 3 to 8 slices, full keyboard and ARIA support, theming through CSS custom properties.
Ships with wrappers for **React, Angular and jQuery** and a partial for **ASP.NET Core MVC**.

### 📈 [FinManager](https://github.com/Ubaldii/finmanager)
A local web app to track an ETF portfolio and plan a monthly **PAC** (dollar-cost averaging). I use it every month for my own investing.
It downloads prices from JustETF, computes P&L, and splits each new contribution so the portfolio moves back to its target weights without selling.
**ASP.NET Core 10 MVC · EF Core + SQLite · Tailwind · xUnit · GitHub Actions CI**, packaged as a single-file Windows exe.

### 🎮 WallBreakers *(in development, private repo)*
A **2v2 online ball game in Unity**, built with a second developer.
Two teams, one half-court each: you score by hitting the wall behind your opponents, while the ball never stops.
The game logic lives in its own assembly, separate from graphics and input and covered by EditMode tests, so it can later run on an authoritative server.
We work with milestones, issue templates, git hooks and CI checks on every PR.

<details>
<summary>Other projects</summary>

- **Levada Race**: an arcade boat racer in Unity, set along the water channels of Madeira (prototype).
- **Menu Settimanale**: an offline PWA to plan weekly meals and the shopping list, with no backend and no account (IndexedDB, service worker).

</details>

---

<details>
<summary>🇮🇹 In italiano</summary>

Ciao, sono Cristian, **Software Developer** a Bologna. Sviluppo web app in **C# / .NET** e JavaScript e videogiochi in **Unity**.
Mi piacciono gli strumenti piccoli e curati: architettura chiara, logica testata, un README che spiega il *perché*.
Lavoro ogni giorno con Claude Code come pair programmer, dentro regole che scrivo io: le trovi in [claude-setup](https://github.com/Ubaldii/claude-setup).

Progetti in evidenza: [Radial Menu](https://github.com/Ubaldii/radial-menu), [FinManager](https://github.com/Ubaldii/finmanager) e WallBreakers, un gioco 2v2 online in Unity che sto sviluppando con un altro dev.

💼 **Aperto a nuove opportunità**: scrivimi su LinkedIn o via email.

</details>

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cristian-ubbiali-3b7729248/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:cristianubbi@gmail.com)
