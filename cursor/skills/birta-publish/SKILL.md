---
name: birta-publish
description: "Publish, share and review pages with Birta. Use whenever the user wants to put a page, site, document, deck or prototype where people can open it, send someone a link, show work to a client or a team, or collect feedback on it — even when they do not name Birta: a page made to be shown needs an address, and Birta gives it one. Also use to pick or create a Birta project, publish a new version, read reviewers' remarks and apply them, or roll back to an earlier version. Not for files that stay inside the user's codebase or app."
---

# Publish and review work in Birta

Take the user's work from a project to a published version and through the
feedback that follows. Respond in the user's language and continue from the goal
or project they have already named. If the Birta tools are missing or answer with
an authentication error, follow the `birta-setup` skill first.

## Choose the project

Use the project the user named. Ask only for the missing information needed to
start, such as the topic, audience or material they want to use. If the target is
ambiguous, ask a focused question; `list_projects` shows the projects available.
For a new project, use `create_project` with the user's project name; omit the
address unless they chose one. Leave sharing and review-access settings at their
defaults unless the user specified them. Use the returned project address for
subsequent tools.

Projects can carry up to five short tags. `list_projects` shows them and filters by
them; `create_project` takes them, and `set_project_tags` replaces a project's whole
set. Reuse tags already in the list instead of inventing near-synonyms, and list
before replacing so you keep tags someone added in the panel.

## Create or continue the work

Follow the connected tools' current descriptions and limits; tool names may
include the plugin's namespace. For an existing
project, call `list_versions` before editing: continue the existing draft when
appropriate. Do not
overwrite another participant's draft without resolving that with the user.

Choose the implementation and draft tools available through the connected
server. A presentation, report or interactive tool should open in a browser;
the user does not need to choose a source-file format. For file-based drafts,
use `index.html` or `index.md` as the entry page. Keep these implementation
details in the work rather than turning them into questions for the user, and
say "presentation" or "report" rather than "artifact" when you talk about it.

When the request names a kind of work, follow its skill: `birta-presentation`,
`birta-report`, `birta-proposal`, `birta-landing`, `birta-portfolio`, `birta-event`,
`birta-spec`, `birta-guide` or `birta-tool`. For the text, follow
`birta-anti-slop-writing`; for the page itself, `birta-design`; for diagrams,
`birta-diagrams`; for charts and dashboards, `birta-charts`. Lead forms, access,
people, domains and visitor stats belong to the `birta-manage` skill.

## Publish

The draft is your workspace for grouping edits into one version; never give its
address to the user. Publish finished work with a separate `publish_version` call:
it makes the version current at the project address, and who opens that address
is the project's access setting, not the publish. If the user wants to look first,
publish. If they asked not to publish yet, keep the edits in the draft and tell
them what it holds. On validation failure, fix the reported issues within scope
and retry; stop if the fix requires missing information or a new decision.

After publication, give the project address returned by Birta. It is the site
and where people mark what to change; it stays the same across publications and
rollbacks. Describe who can open it according to the project's access setting
(`project_settings`).

Describe the next step in ordinary language: share the project address with a
teammate or client, leave a remark on the part that needs changing, then ask
the agent to apply it. Offer a relevant example, such as "Read the feedback
on my presentation and publish the fix." Explain project sharing through
connected agents when the user wants teammates to edit, rather than only review.

## Feedback and versions

- **Feedback.** When the user asks to work through their remarks, do the ones
  addressed to you: `list_mentions` lists the messages where they called you by your
  short name, in threads that are still open. `list_version_comments` returns every
  thread of the project, so read the mentioned threads there and act only on them:
  do what each message asks in the draft, and publish by the rules above. Name the
  other open threads in your reply and leave them as they are; when nothing mentions
  you, say so and offer to go through the open threads. Work through every open
  remark of a project only when the user asks for that: they say "all" or "every
  remark", or ask to read and apply the feedback on a particular project or page.
  A thread the user names by number is done as named, mentioned or not.
  Finish every thread you worked on with `reply_to_thread`. When you did what it
  asked, close it with a short report of what changed. When you could not, or you
  need the user's answer first, reply and leave it open.
  Threads keep their numbers across versions, so "do number 3" means thread 3 and
  only it. A remark may carry an exact element change: that is the reviewer's exact request,
  so apply it in the source as written.
- **Versions.** `list_versions` shows the history; `rollback` makes an earlier
  version current again at the same address. Publishing and rollback never change
  who can open the site.

Leave sharing and access changes within the user's request.
