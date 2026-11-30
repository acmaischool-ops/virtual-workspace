# Virtual Workspace

**A 3D virtual office where a full marketing team of AI agents works alongside your staff.**

Walk through the office, step into a room, and give a task to the AI agent who works there. Each agent is a 3D character with its own role, skills and "brain", trained with an open professional knowledge library. Staff manage the whole team, connections and results from one place.

**▶ Live demo: [acmaischool-ops.github.io/virtual-workspace](https://acmaischool-ops.github.io/virtual-workspace/)**. It runs in the browser as a single file, with no install needed. Best on desktop Chrome; the on-screen joystick works on mobile.

![Lobby](docs/screenshots/lobby.jpg)

## What it does

- **3D office you can walk around.** Rooms for Studio, Edit Suite, Script, Social Media, Content, Growth Ops, a Meeting Room and a Coffee Lounge. Move with WASD or the on-screen joystick on mobile, jump between rooms with the room bar, and use the minimap.
- **An AI marketing team.** 11 staff characters, each with a role and a skill brain:

  | Agent | Role | Room |
  |---|---|---|
  | Aria | Receptionist & Agency Guide | Reception |
  | Leo | Studio Producer | Studio |
  | Vex | Video Editor | Edit Suite |
  | Kavi | Script Writer | Script Room |
  | Hook | Content Strategist | Script Room |
  | Nova | Social Media Manager | Social Media |
  | Amaya | Content Writer | Content |
  | Pixel | Designer | Growth Ops |
  | Ravi | Leads & WhatsApp | Growth Ops |
  | Atlas | Analytics Lead | Growth Ops |
  | Bean | Barista | Coffee Lounge |

- **Give tasks in plain language.** Walk up to an agent, press **E** (or tap), and type a task. You can attach a video or image link, or use the quick-action chips.
- **Team meetings.** Call agents into the Meeting Room. They walk in, take their seats and each contribute to the topic.
- **Results wall.** A live Facebook results screen in the lobby shows followers, reach, engagement and top posts for connected pages.
- **Admin panel.** Add, edit, remove or visit staff agents, customise your own avatar, switch office themes, connect Facebook pages, and plug in AI and automation webhooks.
- **Bring your own AI brain.** Out of the box, agents answer from a built-in local brain. Connect a webhook (for example an n8n workflow calling Claude or Gemini) in **Admin → AI & Webhooks** for full AI answers and real actions, either one shared brain or one per agent.
- **Real-life touches.** Staff walk between rooms, take real coffee breaks in the lounge and sit in the meeting chairs. There's also a cinematic camera mode and several office themes.

![Giving a task to an agent](docs/screenshots/agent-task.jpg)

| | |
|---|---|
| ![Admin panel](docs/screenshots/admin-team.jpg) | ![Meeting room](docs/screenshots/meeting-room.jpg) |
| ![Results wall](docs/screenshots/results-wall.jpg) | ![Coffee lounge](docs/screenshots/coffee-lounge.jpg) |

## The knowledge library

The agents are only as good as what they know. [`virtual-office-knowledge-library/`](virtual-office-knowledge-library/) is an open, modular set of professional training documents, one skill per file, that any AI agent can load into its knowledge base:

| ID | Module |
|---|---|
| VE-01 | Retention Editing for Short-Form Video |
| VE-02 | Export Settings and Platform Video Specs |
| CW-01 | Hook Writing System (English, Sinhala, Tamil) |
| CW-02 | Captions, CTAs and Platform Copy Rules |
| CW-03 | Video and Ad Script Frameworks |
| SM-01 | Platform Algorithms and Ranking Signals |
| SM-02 | Content Strategy, Pillars and Calendar System |
| DM-01 | Meta Ads: Campaign Structure and Creative Testing |
| DM-02 | Lead Generation Funnels and WhatsApp Follow-Up |
| AI-01 | AI Video Prompting and Consistency |
| DS-01 | Social Media Design Fundamentals |
| OPS-01 | Brief Interpretation, Approval and Quality Control |

Every module includes principles, beginner to advanced techniques, workflows, templates, checklists, common mistakes, troubleshooting and sources, plus a `last_verified` date and a volatility level so agents know which facts may change. The full roadmap (about 60 modules across 9 domains) is in [`00-INDEX.md`](virtual-office-knowledge-library/00-INDEX.md).

## Why this exists

AI agent tools today are chat boxes and node graphs built for developers. Small agencies and businesses, especially in South Asia and the Gulf, need something their whole team can see, understand and use. Virtual Workspace turns an AI team into a place: you can see who is working on what, walk over and give them a task, and keep everything in one office. The knowledge library gives those agents real agency-grade skills, including Sinhala and Tamil content and WhatsApp-first workflows that global tools ignore.

It is used day to day for real client work at a licensed recruitment agency and a digital marketing agency in Sri Lanka.

## Tech

- Single-file web app: HTML, CSS and JavaScript with **Three.js** (r160) for 3D, post-processing bloom and reflections
- Works on desktop and mobile (touch joystick)
- Integrations: Facebook Graph API (pages and results), webhooks for AI brains and automations (n8n, Make, or your own backend)
- No API keys are stored in the code. Tokens are entered by the user in the Admin panel at runtime.

## Getting started

**Want the agents to work for real?** Follow [`setup/SETUP.md`](setup/SETUP.md): import one n8n workflow and every 3D agent thinks with Claude and its own knowledge modules.


1. Download or clone the repo.
2. Open `index.html` in Chrome, Edge or Safari.
3. Open **Admin** to rename staff, set themes and connect pages.
4. Optional: add an AI webhook in **Admin → AI & Webhooks** for full AI answers.

## Roadmap

- [ ] Multi-user staff logins and a shared live office
- [ ] Task board with status, assignees and approval flow
- [ ] Publish approved posts to Facebook, Instagram and TikTok from the office
- [ ] WhatsApp lead desk connected to the Leads agent
- [ ] Knowledge library Phase 2 (Sinhala and Tamil writing guides, sound design, conversion tracking, YouTube packaging)
- [ ] VR mode (Meta Quest / Apple Vision Pro)

## Contributing

Ideas, bug reports, new agent skills, knowledge modules and translations are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

- App code (`index.html`): [MIT](LICENSE-CODE)
- Knowledge library content: [CC BY 4.0](LICENSE). Free to use, share and adapt with credit.

Built by [Dawaheer Ahmad](https://www.linkedin.com/in/dawaheerahmad).
