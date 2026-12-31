# Glossary

What each word means in this project. An entry defines a word; rules and limits live in the code or the docs it points to.

This is not the [guide's glossary](../glossary.md), which explains software terms to readers.

## Guide content

| Term | Meaning here | Where it lives |
| --- | --- | --- |
| Pick | The one tool the guide recommends for a job. An alternative may be mentioned next to it, but it is not a second pick | The "Pick" column of each stack table |
| Slot | A job that needs a tool, such as styling or auth. Called "Job" in Buy, Don't Build | The first column of each stack table |
| Stack page | A page with the default picks for one kind of project | `web.md`, `mobile.md`, `backend.md`, `ai-apps.md` |
| Universal toolbelt | The picks every project needs, whatever its stack | `universal-toolbelt.md` |
| Buy or glue | The rule above every pick: use a hosted service, or connect a few, before building something | `buy-dont-build.md` |
| Don't bother yet | Tools a beginner can ignore for now, each with a reason. Not a list of bad tools | The end of each stack page |
| Level | One step of the learning path, with a goal and a free resource | `learning-path.md` |

## Repository

| Term | Meaning here | Where it lives |
| --- | --- | --- |
| `main` | The content branch: Markdown only. Pull requests go here, and it does not publish the site | Branch `main` |
| `docs` branch | The site branch: the content plus the VitePress site. A push to it publishes | Branch `docs` |
| `docs/` folder | Documentation about this project. Not the `docs` branch, and not part of the site | `docs/` |
