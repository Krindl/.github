<p align="center">
  <a href="https://krindel.team">
    <img src="./Banner.png" alt="Krindel: See the cost before you hit send." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://krindel.team"><img alt="Website" src="https://img.shields.io/badge/krindel.team-080b18?style=for-the-badge&logo=googlechrome&logoColor=5091f5"></a>
  <a href="https://chat.krindel.team"><img alt="Krindel Chat" src="https://img.shields.io/badge/Krindel_Chat-try_it-1f6bff?style=for-the-badge&labelColor=080b18"></a>
  <img alt="Status" src="https://img.shields.io/badge/status-private_beta-3fc3ff?style=for-the-badge&labelColor=080b18">
</p>

<h3 align="center">Cost visibility, routing and governance for every AI prompt.</h3>

<p align="center">
  Krindel sits in your browser, watches your AI prompts and shows what they will cost <em>before</em> you send them.<br>
  Token estimates, side-by-side model pricing, pre-send checks and team memory, with analysis running on your device by default.
</p>

---

## ✦ What we build

| Product | What it does |
| --- | --- |
| 🧩 **Krindel extension** | A browser extension for Chrome, Edge and Brave that estimates prompt cost in ChatGPT, Claude and Gemini, and flags secrets, personal data and prompt-injection patterns before you send. **In private beta.** |
| 💬 **Krindel Chat** | A web chat that needs no account. Anonymous chats stay in the browser, and signed-in history is opt-in and encrypted. Try it at [chat.krindel.team](https://chat.krindel.team). |
| 🎨 **Creative Studio** | Generates images, video, audio and graphics, then saves what worked as reusable recipes scoped to each project. |
| 🛡️ **Governed agents** | Agent runs with server-side budget ceilings, per-step limits and a tamper-evident audit trail. |

## ✦ Inside Krindel Chat

- **A router that picks the model for you.** The Standard Router chooses one concrete model per request from your access and what you asked for, and every reply names the model that actually answered.
- **Numbers under every reply.** Paid users see time to first token, speed, token counts and cost on each answer, and a plain line when a fallback model stepped in.
- **Honest failures.** A stopped reply stays visibly stopped, a reply that hit the length cap says so, and a failed turn explains why in one sentence with buttons to retry.
- **Team controls (beta).** Workspaces, budgets with hard stops, spend views and policies that mask, block, route or cap what a team sends to models.
- **Screening on every message.** The server checks each message for secrets, personal data and prompt-injection patterns.

## ✦ Observability, end to end

Krindel Chat now reports traces, logs and metrics over **OpenTelemetry**, from the browser through the edge to the model call:

- 🧵 **Traces** follow each chat request through the Worker, the model call and background work, with orchestrator runs recorded when they settle.
- 🌐 **Browser telemetry** sends page performance (Web Vitals), client error types and chat request timings, linked to the matching server trace. It carries no message text and is described in our [privacy policy](https://chat.krindel.team/privacy).
- 📈 **Metrics** for chat requests flow through the same OTLP pipeline, next to per-request analytics.
- 📜 **Structured logs** travel with their traces, so one request reads as one story.
- 🔎 **An in-app trace viewer** lets operators browse exported traces from the admin console, without a third-party dashboard.

Telemetry lands in our own collector on Cloudflare Workers and is kept for 90 days.

## ✦ Open source

| Repo | What it is |
| --- | --- |
| [**ComfyUI**](https://github.com/Krindl/ComfyUI) | Our fork of [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI), the node-based diffusion engine |

## ✦ Built with

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white">
  <img alt="WebAssembly" src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-0B1120?style=flat-square&logo=tailwindcss&logoColor=38BDF8">
  <img alt="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white">
  <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white">
  <img alt="Chrome Extension" src="https://img.shields.io/badge/Chrome-Manifest_V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white">
</p>

## ✦ Say hi

<img align="right" src="./mascot.png" width="160" alt="Krindel's fennec fox mascot, waving">

Krindel is in **private beta**. Want to see what your prompts really cost? Come say hi.

<p>
  <a href="https://krindel.team"><img alt="Join the beta" src="https://img.shields.io/badge/Join_the_beta-krindel.team-1f6bff?style=for-the-badge&labelColor=0b1a3a"></a>
</p>

- 🌐 **Website:** [krindel.team](https://krindel.team)
- 💬 **Try Krindel Chat:** [chat.krindel.team](https://chat.krindel.team)
- ✉️ **Contact:** [admin@krindel.team](mailto:admin@krindel.team)

<br clear="right">

<p align="center"><sub>Because every prompt has a cost.</sub></p>
