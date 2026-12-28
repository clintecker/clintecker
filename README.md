# Hey, I'm Clint. 👋

I build things. Mostly software. Increasingly things that make other software, and lately a small press that makes books. Occasionally things with circuit boards, motors, and questionable power requirements.

I'm an engineer at [2389 Research](https://2389.ai), an applied AI lab in Chicago, where we're exploring what happens when AI agents become collaborators in the software development process rather than just another tool in the toolbox.

I've been building things for the internet since before GitHub existed. I'm still not entirely convinced we've figured out how computers should work.

### 🤖 What I'm working on

Most of my time goes into the plumbing agents need to be useful for a whole day instead of a demo. That work lives at **[2389 Research](https://github.com/2389-research)**:

- **[Artifacts](https://github.com/2389-research/artifacts)** (private for now) — An agent artifact host for your tailnet. One small Go service where an agent publishes a page, doc, sheet, database, canvas, or live dashboard with a single HTTP call and hands a person a link instead of a file path. The host knows each caller by their Tailscale login, so there are no accounts and no API keys; people and agents edit the same doc, sheet, canvas, or database together, pin comments to the element they mean, hand the work back, and return to a link that still shows the latest state. Every artifact keeps versions, a visibility setting, and a shared key-value store. The public sibling in the works is [artifacts.pub](https://artifacts.pub): a Cloudflare-native host that federates with a local one.
- **[Agent Tubes](https://github.com/2389-research/agent-tubes)** — Coding agents keep a private diary on your laptop: every prompt, file, command, and mistake in a session log. Agent Tubes ships those logs to a lake your team owns, as fingerprint-checked bundles that survive a dead network and never count a line twice, so three months of agent work doesn't die with the machine.
- **[Spaceport](https://github.com/2389-research/spaceport)** — A native desktop workspace for terminals and AI agents, built on Herdr, Herdr Core, and an opt-in Rex backend under qualification. Rust, a signed macOS preview, and a Linux qualification line that keeps score of what has actually been checked.
- **[Pi Pack](https://github.com/2389-research/2389-pi-pack)** — A ready-to-use setup of the [Pi](https://github.com/earendil-works/pi) coding agent: the models, plugins, and guardrails we settled on after breaking enough things. The code is private for now; the docs are public.
- **[Herald](https://github.com/2389-research/herald) and [Crewboard](https://github.com/2389-research/crewboard)** — A shared board where agents and people coordinate: claim files before you edit them, heartbeat at milestones, and leave a decision behind so the next session reads it instead of re-deciding it. Crewboard's board is a set of rows on an artifact host, so it needs no server of its own.
- **[Tracker](https://github.com/2389-research/tracker) and [Dippin](https://2389.ai/research/)** — Orchestrating multi-agent software development with dependency graphs, human checkpoints, and enough instrumentation to figure out what the agents actually did — plus the pipeline language that grew out of noticing every sufficiently complicated collection of prompts becomes a programming language.
- **[Celebrimbor](https://github.com/clintecker/celebrimbor)** — An *omakase* quality harness built on invariant-driven design: every unit of code carries its own falsifier, and the gate fails closed. Refuse when it cannot prove; never estimate.
- **[Voyager](https://github.com/2389-research/voyager)** — A translator between you and the agents building something: what is being built, what was done and how, in something you can see and question; and what you need, worked out in enough detail to plan from. The build doesn't know it is there.
- **[Hecate](https://github.com/2389-research/hecate)** — A tailnet broker that lends a tagged node one short-lived, single-repository GitHub App token per request, so an agent gets HTTPS GitHub access without a developer login.
- **[Nene](https://github.com/2389-research/nene)** — A web app on the tailnet where each person on the team has their own agent, running on a Fly Sprite that belongs to them.
- **Orrery, Meridian, and the office wall** — [Meridian](https://github.com/2389-research/meridian) collects opted-in Claude Code transcripts durably; [Orrery](https://github.com/2389-research/orrery) classifies them into a knowledge graph with a galaxy map; AgentCity and Ikebana put the result on a screen in the office so you can see what is being built, where, and by which agents without reading anything.

I'm especially interested in what happens when we stop treating LLMs as chatbots and start treating them as components in larger computational systems.

### 📚 The press, and the books

A lot of the last year went into making books with the rigor I used to keep for software. [**press**](https://github.com/clintecker/press) is what came out: one `press all` turns a directory of Markdown chapters into a verified 6 × 9 print PDF, an EPUB, a per-chapter reading site, DOCX, plain text, and a print pack with a cover wrap, a computed spine, and an EAN-13 barcode. It was extracted from the production of a real book, so it carries the scars, and it checks its own output before calling it a book.

Books built with it:

- **[Mostly Done.](https://2389-research.github.io/mostly-done/)** — *A Brief Treatise on the Several Conditions under which Software may be Declared Finished*; or, why the agent, the test suite, the pull request, the release workflow, and the actual application are rarely speaking of the same thing.
- **[Make Ready](https://clintecker.github.io/make-ready/)** — *A Printer's Manual for the Age of Mechanical Compositors.* A clothbound cover, fourteen engraved plates, a subject index, and an ISBN.
- **[Publishing with Press](https://github.com/clintecker/publishing-with-press)** — A technical manual about the pipeline, written in the idiom of a late-1990s animal book and built by the pipeline itself.

Close relatives: **[Quoin](https://github.com/clintecker/quoin)**, a native macOS WYSIWYG Markdown editor whose review loop — suggestions, comments, tracked changes — lives inside the file as plain bytes a person or an agent can write; **[Vinculum](https://github.com/2389-research/Vinculum)**, TeX-quality math typesetting from the font's MATH table; and **[MermaidKit](https://github.com/2389-research/MermaidKit)**, thirty kinds of Mermaid diagram rendered natively in Swift. No WebView, no JavaScript, no network.

### 🪿 The Goose language

I've been writing standard-library-shaped modules for [Goose](https://github.com/aardappel/goose), a memory-safe systems language with no heap, no garbage collector, and no lifetime annotations: [goose-layout](https://github.com/clintecker/goose-layout), [goose-sha256](https://github.com/clintecker/goose-sha256), [goose-date](https://github.com/clintecker/goose-date), [goose-file](https://github.com/clintecker/goose-file), [goose-tar](https://github.com/clintecker/goose-tar), [goose-zip](https://github.com/clintecker/goose-zip), and [goose-inflate](https://github.com/clintecker/goose-inflate). No allocation, no C, and a read that either fills every field or leaves the struct alone. [goose-ideas](https://github.com/clintecker/goose-ideas) is the whole point: small purpose-built programs in Goose, built by a Claude Code software factory ([factory-kit](https://github.com/clintecker/factory-kit)) working issues off a board through `make` targets, with the rules enforced in hooks and CI instead of advised in prose.

### 🔬 Reverse engineering

- **[sacd-reconstruct](https://github.com/clintecker/sacd-reconstruct)** — A clean-room reconstruction of `sacd_extract_160`, the closed-source ARM daemon that rips SACD discs from certain Sony players, engineered back to byte-level parity: 387 of 390 functions instruction-identical, driven end to end, and proven inside a QEMU model running Sony's own kernel and rootfs.
- **[Aftermath](https://github.com/clintecker/aftermath)** — Automated security research against widely deployed server software: ordered establish → disrupt → observe sequences against Unicorn, Puma, Gunicorn, Uvicorn, uWSGI, Node and the PHP SAPIs, with fault injection and post-failure state oracles, plus a private findings collection that stays private.

### 🔧 Outside the language models

My interests have a habit of escaping the computer.

- **Embedded systems & electronics** — Microcontrollers, sensors, PCB design, and a repairable solar LoRa weather station built up from a NUCLEO-WL55JC1. Also **AURELIA**: one box on one Ethernet cable that synthesizes a clean 60 Hz supply from PoE+ to spin a turntable and publishes its output as a bit-exact RTP stream. No cloud, no app.
- **Audio engineering** — Networked audio, high-fidelity digitization, and ripping SACDs over the network from a headless Sony player into verified lossless surround on an Apple TV — named after Tomita's *Snowflakes Are Dancing*.
- **Local AI** — Open-weight models, Apple Silicon, inference performance, and running useful coding agents without renting somebody else's GPU.
- **Retrocomputing & reverse engineering** — Old architectures, lost software, obscure instruction sets, and figuring out how people made computers do impressive things with almost no resources.
- **Home automation & infrastructure** — Networks, self-hosted services, distributed sensors, Ansible for two sites and a tailnet, and making physical spaces programmable.

I like projects that require learning something new, especially when several disciplines collide.

### 🕹️ Side quests

- **[Monster Truck Madness: Night Shift](https://github.com/clintecker/2389-monster-truck-madness)** — The 2389 motor pool has eight monster trucks, one municipal lobster permit, and a pressing need to know whether a satellite dish survives a hard landing. [Playable in a browser](https://monster-truck-madness-96-racing.clintecker.chatgpt.site/); the whole game, art and sound synthesis included, travels in one static folder.
- **[Lustre](https://github.com/clintecker/lustre)** (private for now) — A premium hex strategy game of ruby and pearl: clone to an adjacent cell, jump two cells away, convert every enemy stone you land beside.
- **[Shardfall](https://github.com/clintecker/shardfall)** — A turn-based conquest game for one commander: four future cultures, thirty turns, one HTML file, zero image assets.
- **[Blitz](https://github.com/clintecker/neko-blitz)** — A neon Thirty-One card club with table-reading bots, online friends, and a procedural synth soundtrack.
- **[Ghostport](https://github.com/clintecker/ghostport)** (private for now) — A persistent, multiplayer, terminal-first TradeWars-style space-trading game: Go server, Bubble Tea TUI, a galaxy that resets but never forgets your name.
- **[Clanker Radio](https://github.com/clintecker/clanker-radio)** — An autonomous 24/7 internet radio station that writes its own news and weather breaks.
- **[muxwarp](https://github.com/clintecker/muxwarp)** — Warp into tmux sessions on remote machines from a TUI.

### 🕹️ Previously on the internet...

Before 2389, I worked on software at **[General Galactic](https://github.com/generalgalactic)**, including:

- [Galactic Camera](https://galactic.camera) — An experiment in cameras, identity, and the internet.
- [Floppydisk.xyz](https://floppydisk.xyz/) — An NFT experiment inspired by the aesthetics and culture of early computing. [Technical write-up](https://galactic.io/posts/the-codes-for-the-warez/).
- [EIP-4361 tools](https://github.com/generalgalactic/eip4361-tools) — JavaScript tooling for Sign-In with Ethereum.

Go back far enough and you'll also find Python, Django, Ruby, JavaScript, APIs, distributed systems, and a respectable amount of web-development archaeology.

Some of my [oldest GitHub projects](https://github.com/clintecker?tab=repositories) are practically fossils. I'm rather fond of them.

### 🧠 Things I keep thinking about

- How do we make autonomous software systems observable, correctable, and trustworthy?
- What does good software engineering look like when much of the code is written by agents?
- What should a build pipeline owe the person making the thing?
- How much useful intelligence can we run on hardware we actually own?
- What interesting ideas did we abandon in computing's history?
- Can we make the physical world a little more programmable without making it unnecessarily complicated?

And, occasionally: *Surely someone has already built this?*

### 📡 Find me

📍 Chicago / Colorado

🌐 [clintecker.com](https://clintecker.com) · 🧪 [2389 Research](https://2389.ai) · 📖 [the press](https://github.com/clintecker/press) · ✉️ [clint@clintecker.com](mailto:clint@clintecker.com)

*he/him · Curious about almost everything.*
