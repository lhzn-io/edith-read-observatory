# Edith G. Read Coastal Observatory: Agent Context

Public design repository for a small coastal observatory on Long Island Sound, a project of Long Horizon Observatory. Documents and drawings only; there is no code to build.

## Layout

* `README.md`: overview and links to the documents.
* `docs/src/architecture.md`: systems, radio links, shore station, bluff point, weather siting, permissions, winter plan, open questions.
* `docs/src/bluff-build.md`: bluff point mast, foundation, enclosure, wiring, energy budget, parts list, install sequence.
* `docs/src/figures/*.svg`: six standalone drawings, embedded in the Markdown. They are SVG because GitHub renders Markdown and SVG but not HTML. All use one light theme on their own paper background and do not follow the browser theme. Keep text in the SVGs as `<text>` elements and colors in the embedded `<style>` block. All six share one stylesheet: change a color or type size in every file, not one.
* `docs/src/figures/OFL-JosefinSans.txt`: license for the font embedded in the drawings, a Josefin Sans subset. The license reserves that name, so the subset is named "LHO Plate"; keep the new name and this file. The subset holds ASCII and `° ² ³ × · − ±` only.

The root holds only `README.md`, `AGENTS.md`, `LICENSE` and an optional `CONTRIBUTING.md`; other documents go under `docs/src/`.

## Public Repository Rules

* Never add site coordinates (latitude and longitude), hostnames, IP addresses, internal repository names or internal paths. Distances and bearings between site features are allowed.
* Ephemeral planning files (`task.md`, `implementation_plan.md`, `walkthrough.md`) are not committed here; `.gitignore` lists them.
* Vendors and products: state measurements and specifications, not verdicts. A product that was not chosen is "not selected", with the facts that decided it.
* Nothing is installed until Westchester County Parks approves; keep the status lines accurate.

## Style

* Plain scientific voice: what a thing is or does, with numbers where they exist, in the fewest words. No marketing language.
* American English (color, meters, gray, center).
* No em dashes and no emojis. Use parentheses, colons, semicolons or separate sentences.
* The organization is Long Horizon Observatory.

## Git

* Conventional commits (`docs:`, `fix:`, `chore:`).
* Commits are authored as the human contributor; no `Co-Authored-By:` trailers. Agents may note their harness and model as plain text in the commit body.
* Show the diff and commit message to the maintainer before committing; never push without the maintainer's go-ahead.
