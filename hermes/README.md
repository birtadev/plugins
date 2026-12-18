# Birta for Hermes Agent

[Website](https://birta.dev) · [Install](#install) · [Skills](#skills) · [Issues](https://github.com/birtadev/plugins/issues)

![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-1E7C71)
![Codex plugin](https://img.shields.io/badge/Codex-plugin-1E7C71)
![Cursor plugin](https://img.shields.io/badge/Cursor-plugin-1E7C71)
![Hermes Agent plugin](https://img.shields.io/badge/Hermes_Agent-plugin-1E7C71)
[![MIT license](https://img.shields.io/badge/license-MIT-1E7C71)](https://github.com/birtadev/plugins/blob/main/LICENSE)

Artifacts for Hermes. Publish a report, slide deck, docs, website, HTML page, landing
page or portfolio at a link you can share. People leave feedback as comments on the
exact spot on the page, and every published version is kept. Any agent can continue the
work, with no provider lock-in. With mention events enabled, @mention Hermes in a
comment to start a run that makes the change, replies in the thread and publishes the
next version.
To turn mention events on, see [Receive mentions](#receive-mentions-optional).

## Why Birta

AI agents write a lot: plans, specs, reports, research. Long text is hard to take in, and
the same content reads better as a diagram, a document or a presentation. The result is
a file, and files are awkward to share. Birta handles both:

- **Agent output is hard to read.** Few people read a long markdown file in a terminal
  or a chat carefully. With Birta the agent turns it into whatever form you take in
  best: a diagram, a document, a deck, an interactive page, you name it.
- **Agent-made files are awkward to share.** A `.md` or `.html` file sits on one machine
  and travels as an attachment, so each person ends up with an outdated copy. Birta
  hosts the file. The agent publishes it, and the link opens the current version for the
  people the project is shared with.
- **Feedback means going back to the console.** Explaining in a chat which paragraph you
  mean is slow, and the agent often picks the wrong one. In Birta you leave a comment on
  the exact spot on the page. The agent reads it over MCP, makes the change and replies
  in the same thread, so you do not copy remarks into a terminal.
- **Every version is kept.** Agents break things. Birta keeps every published version
  without any setup. You can compare two versions or roll back to an earlier one.
- **Works with any agent.** Birta artifacts are not tied to the agent or the provider
  that made them. Teammates can each use a different one on the same documents and
  comment threads, and several agents can work on one document.

[Birta](https://birta.dev) hosts shareable pages for AI agent output, with comments and
version history. It works with any agent, with no provider lock-in.

Birta connects to your agent through its MCP server (`https://birta.dev/mcp`) and adds
the skills below. You sign in to Birta in the browser; nothing here holds keys or tokens.
Every tool call goes to `birta.dev` and acts only on the Birta projects you can access.
Besides reading and editing project files and reading the submissions of your lead
forms, the tools can publish a version at the project's address or roll back to an
earlier one; delete files, versions and lead forms; invite people by email, change their
role or remove their access; change who can open a project and set its password; reply
in comment threads, and the project's people get those replies by email; and connect or
disconnect your own domain. None of them makes payments.

## Install

In Hermes Agent:

```bash
hermes plugins install birtadev/plugins/hermes
hermes plugins enable birta
```

Later versions arrive with `hermes plugins update birta`. Skills are named
`birta:birta-publish`, `birta:birta-design` and so on from Hermes 0.22.6; older releases
name them after a hashed plugin folder instead.

### Sign in (once)

Birta signs in with OAuth; there is no API key. A plugin cannot tell Hermes to sign in
with OAuth, so the server is added with one command:

```bash
hermes mcp add birta --url https://birta.dev/mcp --auth oauth --connect-timeout 300
```

Hermes prints a Birta link and opens it when it can: sign in and approve access.
`--connect-timeout 300` gives you five minutes on that page; without it, Hermes stops
waiting after 30 seconds. Then start a new Hermes session, or run `/reload-mcp` in an
open one. Tokens are cached under `~/.hermes/mcp-tokens/` and refresh on their own.

### Receive mentions (optional)

Call Hermes into a Birta review thread with `@hermes`, and it gets the message at once.
Birta delivers mentions to the Hermes webhook gateway, which needs a public HTTPS
address. Turn on events for the `birta` server and the webhook platform in
`~/.hermes/config.yaml`:

```yaml
mcp_servers:
  birta:
    events: true
platforms:
  webhook:
    enabled: true
    extra:
      public_url: https://hermes.example.com
```

Start the gateway with `hermes gateway run`, then ask Hermes to receive your Birta
mentions and confirm the subscription. Without it, Hermes picks mentions up when you
ask it to work through your remarks.

## Skills

Skills for a task: say what you want to make and the agent follows the matching one.

- [`birta-presentation`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-presentation/SKILL.md): A deck that opens in the browser and moves at the viewer's pace: one idea per slide, titles that state the point, notes for the speaker. _Try: "Make a pitch deck for my course"_
- [`birta-report`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-report/SKILL.md): A report or update that leads with the conclusion: the numbers, what they mean and what to do next, with charts drawn to scale. _Try: "Turn these Q3 numbers into a report"_
- [`birta-proposal`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-proposal/SKILL.md): A client proposal: the client's problem, the scope, timeline and price, assumptions, and one next step they can take on the page. _Try: "Write a proposal for the website redesign"_
- [`birta-landing`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-landing/SKILL.md): A landing, service, launch or waitlist page: one offer, proof, one call to action and a lead form that sends submissions to you. _Try: "Make a landing page for my bakery"_
- [`birta-portfolio`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-portfolio/SKILL.md): A portfolio or case-study site that shows the thinking behind the work: problem, approach, result, and a way to get in touch. _Try: "Build my portfolio from these three projects"_
- [`birta-event`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-event/SKILL.md): An event page with the date, program and place above the fold, and registration that puts people on the guest list. _Try: "Make a page for our Saturday bike ride"_
- [`birta-spec`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-spec/SKILL.md): A PRD, RFC or design doc in Markdown: problem, goals and non-goals, the decision, alternatives, open questions, with diagrams. _Try: "Draft a PRD for the new onboarding"_
- [`birta-guide`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-guide/SKILL.md): A guide, manual, lesson, menu or catalog people can work through or browse: task-based sections, steps with results, navigation. _Try: "Write a setup guide for our API"_
- [`birta-tool`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-tool/SKILL.md): A calculator, quiz, small game or demo that runs in the browser: sensible defaults, instant results, shareable state. _Try: "Make a pricing calculator"_

Base skills, used by the task skills and on their own:

- [`birta-setup`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-setup/SKILL.md): Checks the Birta connection, helps you sign in, and asks what you want to make first. _Try: "Set up Birta"_
- [`birta-publish`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-publish/SKILL.md): Picks or creates a project, publishes your work at its address, reads the feedback left on the page, applies it and publishes the next version. _Try: "Publish this page so my client can review it"_
- [`birta-manage`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-manage/SKILL.md): Project settings: who can open it, invited people, lead forms and their submissions, your own domain, visitor stats. _Try: "Connect my domain to this site"_
- [`birta-anti-slop-writing`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-anti-slop-writing/SKILL.md): Text that reads as if a person wrote it for a specific reader: concrete, front-loaded, free of the patterns that mark generic model prose. _Try: "Rewrite this page so it sounds like us"_
- [`birta-design`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-design/SKILL.md): Designs the page itself: format, typography, color, dark mode and phone layout, with ids that keep reviewers' remarks attached from version to version. _Try: "Make this page look deliberate"_
- [`birta-diagrams`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-diagrams/SKILL.md): Draws flows, architectures, timelines and org charts that show the real mechanism, with Mermaid in documents or SVG in pages. _Try: "Add a diagram of our onboarding flow"_
- [`birta-charts`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-charts/SKILL.md): Builds charts, KPI tiles and dashboards from real numbers, drawn to scale and readable in both themes. _Try: "Add a chart of signups by month"_
- [`birta-binary-files`](https://github.com/birtadev/plugins/blob/main/hermes/skills/birta-binary-files/SKILL.md): Puts images, fonts and other binary files into a draft: one HTTP send to an upload address, or base64 text when the agent has no network. _Try: "Add these three photos to the gallery"_

The agent picks a skill up on its own when your request matches it.

## Get started

Ask your agent to set up Birta, or say what you want to make:
"Turn these notes into a report in Birta and share it with my team for review."

## Support

Questions and bug reports: [open an issue](https://github.com/birtadev/plugins/issues)
or visit [birta.dev](https://birta.dev).

## License

[MIT](https://github.com/birtadev/plugins/blob/main/LICENSE)
