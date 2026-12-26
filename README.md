# Zaqueu Nilton

I build tools for working with coding agents, editing audio, and making ebooks. I study computer science at UERN in Brazil.

<img src="assets/pixel-workbench.gif" alt="Pixel art of a night desk with a blinking terminal, a steaming mug, and a cat resting beside a lamp." width="100%">

## Start with Glint

[**Glint**](https://github.com/archydre/glint) gives coding agents a way to drive and debug Chromium browsers. Each agent works in its own tab group, and you can watch or pause it from the sidebar.

Glint recorded the test below. It finds buttons by their accessible names, checks the cart count after each click, and verifies that the cart is empty after clearing it.

[Quick start](https://github.com/archydre/glint#quick-start) · [Report an issue](https://github.com/archydre/glint/issues)

<details>
<summary>Watch the browser test</summary>

![Glint adds two items to a test cart, then clears it. The page shows each cart count as it changes.](assets/glint-browser-demo.gif)

</details>

## More tools to try

**[Loci](https://github.com/archydre/loci)** shares local Markdown notes across coding agents and recalls them when a relevant command, path, or topic comes up.

<details>
<summary>See a memory triggered by a command</summary>

Save a reminder for the next time an agent reaches for npm.

```sh
loci remember "Always use pnpm in this project" --why "npm breaks the lockfile" --anchor "command:npm *"
```

[Set up Loci](https://github.com/archydre/loci#quick-start)

</details>

**[Agent DAW](https://github.com/archydre/agent-daw)** is a local digital audio workstation exposed through MCP. It supports sample-accurate edits, audio analysis, mixing, mastering, and a viewer for listening and comparing versions.

<details>
<summary>Run a demo with synthetic stems</summary>

From the repository, run the demo to analyze, mix, and master synthetic stems without an MCP client.

```sh
uv run python scripts/demo_session.py --keep
```

[Demo instructions](https://github.com/archydre/agent-daw#try-it-without-an-mcp-client)

</details>

**[Colophon](https://github.com/archydre/colophon)** rebuilds PDFs and ebooks into typeset editions for EPUB, Kindle, Kobo, and PDF, with an offline Android app and a CLI.

<details>
<summary>Compare a source PDF with the rebuilt edition</summary>

The sample shows what Colophon does with page layout and typography when it rebuilds a book.

[See the before and after](https://github.com/archydre/colophon/blob/main/docs/images/before-after.png) · [Try the release](https://github.com/archydre/colophon/releases/latest)

</details>

**[Lowdeep](https://github.com/archydre/lowdeep)** turns responses from OpenAI-compatible chat models into validated TypeScript objects. It uses Zod to check the response and retries with validation feedback when the response fails.

<details>
<summary>See how output validation works</summary>

Define the output shape with Zod and pass it to the chat request. The validated result uses the type inferred from that schema.

[Structured-output example](https://github.com/archydre/lowdeep#example-2-structured-output-output-schema-only)

</details>

**[Isthor](https://github.com/archydre/isthor)** gives React a mutable store backed by JavaScript proxies and validated with Zod.

<details>
<summary>See a state update in React</summary>

Create a store and its React hook. Components read through the hook, while event handlers update the store directly.

[Store and component examples](https://github.com/archydre/isthor#1-define-your-store)

</details>

## Other projects

- [What-Tac-Toe](https://github.com/archydre/what-tac-toe) — Tic-tac-toe engine in C with a Node.js server.
- [Dotfiles](https://github.com/archydre/dotfiles) — My Arch Linux and Hyprland setup, including dynamic workspaces.
- [Automatos](https://github.com/archydre/automatos) — An interactive Turing machine simulator with browser and terminal interfaces.

[Browse all repositories](https://github.com/archydre?tab=repositories) · [Find me on Mastodon](https://mastodon.social/@zaqueu)

If you try one of these tools and hit a snag, open an issue in its repository with what you ran and what happened.
