<a href="https://genclass.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Mehar Khanna. Co-founder and CTO of GenClass. See what breaks. Fix it live." src="assets/banner-light.svg" width="100%">
  </picture>
</a>

I'm the co-founder and CTO of [GenClass](https://genclass.dev), CTO of Daybot, and a Computer Science student at the University of Waterloo.

## Now building: GenClass

GenClass catches the bugs your users hit that error trackers miss: responses that land over newer data, double submits and failure storms. It reports each one with the evidence, and fixes them once you turn that on.

It started at Daybot. Every app we shipped had the same kinds of runtime bugs, and I wanted one tool any developer could add instead of patching them one project at a time. I work on the runtime, the model, testing and integrations.

How it's built:

- **A model on the device.** About 10 MB, running in the user's browser in a Web Worker on WebGPU or WASM. Every report comes with its evidence.
- **Report first, fix when asked.** By default it only watches: it never holds, delays or changes a request. Guard mode is opt-in.
- **Open source.** [`@genclass/runtime`](https://github.com/genclass-dev/GenClass) is Apache-2.0 and runs in React, Next.js, Vue, SvelteKit, Angular, Solid and plain HTML apps.
- **Made for coding agents.** A plugin for Claude Code, Codex, Cursor and Gemini CLI lets an agent see the race, replay it and prove the fix.

```bash
npx genclass
```

[genclass.dev](https://genclass.dev) · [GitHub](https://github.com/genclass-dev/GenClass) · [Discord](https://discord.gg/KyKbg6HR76)

## Other projects

| Project | What it is |
| --- | --- |
| [Tarazoo](https://github.com/MeharPro/Tarazoo) | Hack the North 2025 winner. A point-of-sale system with computer-vision product recognition and an MINLP inventory optimizer. |
| [Tutor-Tron](https://github.com/MeharPro/Tutor-Tron) | AI learning platform used by 500+ students. |
| [CS 135 Predicted Finals](https://github.com/MeharPro/cs135-predicted-finals) | Nine practice finals for Waterloo's CS 135, with solutions, marking schemes and tested Racket code. |
| [Spatial Head Tracking Audio](https://github.com/MeharPro/Spatial-Head-Tracking-Audio) | Head-tracked spatial audio for any headphones, using a webcam. |
| [Edgar AI](https://github.com/MeharPro/Edgar-AI) | VS Code extension for coding with AI. |
| [PropagandAI](https://github.com/MeharPro/PropagandAI) | A local model trained on propaganda, to show how easily single-source data biases an AI. |

**Stack:** TypeScript, Python, React, Next.js, Node.js, Cloudflare Workers, Firebase, Supabase, Java, C++, Power BI.

[meharkhanna.me](https://meharkhanna.me) · [LinkedIn](https://linkedin.com/in/mehar-khanna-90854b21a) · [Devpost](https://devpost.com/meharpro)
