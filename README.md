# Zaqueu Nilton

I build tools for working with coding agents, editing audio, and making ebooks. I study computer science at UERN in Brazil.

<img src="assets/pixel-workbench.gif" alt="Pixel art of a night desk with a blinking terminal, a steaming mug, and a cat resting beside a lamp." width="100%">

## Start with Glint

[**Glint**](https://github.com/archydre/glint) gives coding agents a way to drive and debug Chromium browsers. Each agent works in its own tab group, and you can watch or pause it from the sidebar.

The demo runs a six-step cart test in a real browser tab.

[Quick start](https://github.com/archydre/glint#quick-start) · [Report an issue](https://github.com/archydre/glint/issues)

<details>
<summary>Watch the browser test</summary>

![Glint adds two items to a test cart, then clears it. The page shows each cart count as it changes.](assets/glint-browser-demo.gif)

The test sends three clicks and three assertions in one `browser_batch`. Glint finds the buttons by their accessible names and checks the text the page displays after each action.

| Action | Expected page text |
| --- | --- |
| Click **Add to cart** | `1 item in cart` |
| Click **Add to cart** again | `2 items in cart` |
| Click **Clear cart** | `Cart is empty` |

The recording shows where Glint clicked. The assertions check that each click produced the expected result.

</details>

## More tools to try

**[Loci](https://github.com/archydre/loci)** shares local Markdown notes across coding agents and recalls them when a relevant command, path, or topic comes up.

<details>
<summary>See a memory triggered by a command</summary>

Suppose an agent keeps reaching for npm in a pnpm project. After setting up Loci, save the correction with a command anchor and look it up directly.

```sh
loci remember "Always use pnpm in this project" --why "npm breaks the lockfile" --anchor "command:npm *"
loci recall "pnpm" --cmd "npm install"
```

The record includes both the rule and its reason. In clients with the relevant tool hook, a matching command can surface the same record during a session. The Markdown record stays local, so you can inspect what was saved.

[Set up Loci](https://github.com/archydre/loci#quick-start)

</details>

**[Agent DAW](https://github.com/archydre/agent-daw)** is a local digital audio workstation exposed through MCP. It supports sample-accurate edits, audio analysis, mixing, mastering, and a viewer for listening and comparing versions.

<details>
<summary>Run a demo with synthetic stems</summary>

From the repository, run this demo to start with three synthetic tracks (drums, bass, and a vocal-like lead).

```sh
uv run python scripts/demo_session.py --keep
```

The script analyzes the tracks, saves a snapshot called `raw`, then applies a mix and master and runs delivery checks. Open the viewer URL printed in the terminal and compare **Mix** with **raw** at the same point in the timeline. The `--keep` flag leaves the viewer open for that comparison.

[Demo instructions](https://github.com/archydre/agent-daw#try-it-without-an-mcp-client)

</details>

**[Colophon](https://github.com/archydre/colophon)** rebuilds PDFs and ebooks into typeset editions for EPUB, Kindle, Kobo, and PDF, with an offline Android app and a CLI.

<details>
<summary>Compare a source PDF with the rebuilt edition</summary>

![Side-by-side comparison of the source PDF and the PDF rebuilt by Colophon.](https://raw.githubusercontent.com/archydre/colophon/main/docs/images/before-after.png)

Colophon extracts the book's structure from the source and typesets it again. For example, it removes repeated running headers and page numbers, joins words broken across lines, and uses bookmarks or page layout to find chapters.

The rebuilt PDF adds a linked table of contents and lays out the chapters for the new edition. Colophon can also export that structure to EPUB, Kindle, and Kobo formats. The CLI writes a `book.json` that you can edit and rebuild without processing the source again.

[Open the full-size comparison](https://github.com/archydre/colophon/blob/main/docs/images/before-after.png) · [Try the release](https://github.com/archydre/colophon/releases/latest)

</details>

**[Lowdeep](https://github.com/archydre/lowdeep)** turns responses from OpenAI-compatible chat models into validated TypeScript objects. It uses Zod to check the response and retries with validation feedback when the response fails.

<details>
<summary>See how output validation works</summary>

Suppose an app needs a task title and a positive, whole-number estimate. Pass that contract as a Zod schema.

```ts
import lowdeep from "lowdeep";
import { z } from "zod";

const Task = z.object({
  title: z.string(),
  minutes: z.number().int().positive(),
});

const ai = lowdeep()
  .key(process.env.OPENAI_API_KEY!)
  .model("gpt-4o-mini")
  .schema(Task)
  .retry(3);

const task = await ai.chat("Suggest one TypeScript exercise with a time estimate.");
console.log(task.title, task.minutes);
```

An illustrative valid response is `{"title":"Narrow a union type","minutes":15}`. If the model returns `"15 min"` for `minutes`, Zod rejects the string and Lowdeep sends the validation error back to the model for another attempt. When validation succeeds, `task.minutes` is typed as a number. If the retry limit is exhausted, Lowdeep throws `LowdeepMaxRetriesError`.

[Full structured-output example](https://github.com/archydre/lowdeep#example-2-structured-output-output-schema-only)

</details>

**[Isthor](https://github.com/archydre/isthor)** gives React a mutable store backed by JavaScript proxies and validated with Zod.

<details>
<summary>See a state update in React</summary>

This counter starts at zero. Isthor returns a proxy for writes and a hook for rendering the current value in React.

```tsx
import isthor from "isthor";
import { z } from "zod";

const [counter, useCounter] = isthor(
  z.object({ count: z.number().int().nonnegative() }),
  { count: 0 },
);

export function Counter() {
  const { count } = useCounter();
  return (
    <button onClick={() => { counter.count += 1; }}>
      Count: {count}
    </button>
  );
}
```

The button starts at **Count: 0**. Clicking it updates the proxy, and the hook re-renders the label as **Count: 1**. The same schema validates writes to the store at runtime.

[Store and component examples](https://github.com/archydre/isthor#1-define-your-store)

</details>

## Other projects

- [What-Tac-Toe](https://github.com/archydre/what-tac-toe) — Tic-tac-toe engine in C with a Node.js server.
- [Dotfiles](https://github.com/archydre/dotfiles) — My Arch Linux and Hyprland setup, including dynamic workspaces.
- [Automatos](https://github.com/archydre/automatos) — An interactive Turing machine simulator with browser and terminal interfaces.

[Browse all repositories](https://github.com/archydre?tab=repositories) · [Find me on Mastodon](https://mastodon.social/@zaqueu)

If you try one of these tools and hit a snag, open an issue in its repository with what you ran and what happened.
