## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Adding a project

Each project is one Markdown file in `src/content/projects/`. The schema is in `src/content.config.ts`, and the build fails if the frontmatter doesn't match it. Projects are listed newest first, by `date`.

- **Filename:** `<slug>.md`, in kebab-case. The filename becomes the URL, `/projects/<slug>/`.
- **Frontmatter:**
  - `title`: the display name.
  - `summary`: one sentence, shown on the project cards.
  - `stack`: an array of the main technologies, for example `[Kubernetes, ArgoCD, Bash]`.
  - `date`: `YYYY-MM-DD`. Use the date of the project's last real commit.
  - `repo` / `url`: optional, and must be full `https://` URLs.
  - `featured: true` puts the project under "Selected", on the home page and at the top of `/projects/`. Every other project goes under "Other" (`/projects/#other`).
  - `draft: true` hides it.
- **Featured:** keep about 4. Reviewers read the first few and skim the rest. Right now they are icmp_chat, home-lab, webserv and inception-of-things.
- **Curation:** keep the whole list to roughly 8–12 projects. Depth beats count, so leave out basic exercises and unfinished work.
- **Body:**
  - Write in the first person, about the decisions and problems the project really had: what broke, what you chose and why, the trade-offs. A list of README features is not enough.
  - Start with `## What it is`: 2–3 sentences that make sense on their own, because many readers stop there.
  - Then add a few short `##` sections. A `## Where it stands` section can state known limits or unfinished parts honestly.
  - Aim for roughly 200–400 words. If a project has no real story, keep the page short rather than inventing one.
- **Accuracy:**
  - Base everything on the project's code and commit history, and treat the README as a claim to check. Leave out anything the code doesn't back. For example, the inception-of-things README mentions cert-manager and an in-cluster CI/registry that the repo doesn't implement.
  - Never invent features, motives or numbers. Use a number only if it was measured.
  - If it was a team project, say so and credit the other contributors.
- **Source:** locally, projects live in sibling folders (`../<name>`). Cloud and phone sessions don't have these, so work from the repo URL or from text the user pastes. If neither is available, ask.
- **Check:** run `npx astro build` and make sure it passes before committing.
