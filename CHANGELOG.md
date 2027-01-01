# Changelog

All notable changes to `mzizi-docs`, the Mintlify site at
[docs.mzizi.dev](https://docs.mzizi.dev), are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The docs deploy on every merge to `main` and have no versioned releases, so
sections are dated by the day the change merged (UTC), newest first. Within a
section, entries sit under Added, Changed, Deprecated, Removed, Fixed or
Security, and a moved or removed page is marked **Breaking** unless a redirect
keeps its old URL working.

**The rule (owner, 2026-09-30):** every pull request that changes a page, a
documented fact, the navigation, a redirect or a default adds an entry under
`## [Unreleased]` in the same pull request, saying what a reader of the docs
will find differently. The `changelog / entry required` check fails a pull
request that doesn't. Pull requests that touch only `.github/`, lockfiles or
lint config pass without one, and pure CI, lint or typo pull requests can carry
the `no-changelog` label instead. When a dated section is cut, the Unreleased
entries move under it. Mintlify does not publish this file.

## [Unreleased]

### Changed — components are found by family, and eight nodes hold them all (2027-01-01)

Refs mzizi-dev/mzizi-registry#974. Lands with registry version 5.

- **[The helix](/architecture/overview):** says what a family is and lists the 22, gives each node's new count, and says that the rungs N9 to N13 hold no components now.
- **[Placing a component](/architecture/nodes):** N2 is for general components, N3 for those made for one brand or one job, and N6 for whole pages only. A new step chooses the family.
- **[API gateway](/platform/api-gateway):** `?family=commerce` on `/v1/search` and `/v1/ui`, and what an old node number such as `?node=13` answers.
- **[Contracts](/registry/contracts), [Discover Standard](/patterns/discover-standard), [Discover detail](/patterns/discover-detail), [Kweli address](/patterns/kweli-address) and [Profile and settings](/patterns/profile-and-settings):** each component's new node.

### Changed — a client can sign in to the MCP server without registering first (2027-01-01)

Refs mzizi-dev/agent-tools#520.

- **[Connect your client](/toolchain/connect):** says that a client can identify itself with its own client ID metadata document or register automatically, and that the sign-in page shows which site the document came from. The "Unknown client_id" entry says why a newer connection no longer meets it.

### Changed — `mz add` is the first way to add a component on every page (2027-01-01)

Refs #181, mzizi-dev/agent-tools#523.

- **[Consuming the registry](/registry/consuming):** opens with `mz add`, which picks the build from what your project is, and says when to use the `@bundu/ui` package instead. The shadcn CLI is a short section for projects that already use it.
- **Every pattern, block and foundation page** that gave a `shadcn add` command gives `npx @nyuchi/mzizi-cli add` with the same components. Each name was tried with `mz` 0.19.1.
- **[The CLI](/toolchain/cli):** says what happens in a project with both a `Cargo.toml` and a `package.json`, and in Swift and Android projects.
- **Versions:** the MCP server `0.37.0` (`react.install` is now the `mz add` line, and `react.shadcn` the shadcn one) and the skills `0.40.0`.
- **Counts:** 741 components and 110 component contracts, from registry 4.87.0.

### Added — `mz chaos run` and whole libraries in one word, and the newest versions (2027-01-01)

Refs mzizi-dev/mzizi-cli#1.

- **[The CLI](/toolchain/cli):** the page describes `0.19.0` and `0.19.1`: a section on `mz chaos run`, and `mz add resilience`, `chaos` and `harness`.
- **Versions:** the MCP server `0.36.0`, the skills `0.39.0` and Mzizi Roots `0.29.0`.
- **The language:** the pages follow `v0.37.0`. Tracker rows T10 (a published `mz`) and K1 (a component as a library) are partly built.

### Security — the checks run on pinned actions (2026-12-29)

Refs mzizi-dev/mzizi-docs#46. Nothing on the published pages changes.

- **CI:** every action the workflows use is pinned to the exact commit it was reviewed at.
- **For contributors:** `pre-commit install` turns on the shared checks at commit time: no secret, and no new Semgrep finding, in what is about to be committed.

### Changed — the pages describe registry 4.84.0 (2026-12-29)

Refs mzizi-dev/mzizi-registry#913.

- **[Dashboard Standard](/patterns/dashboard-standard):** a new section on the menu on a phone: the page that moves aside, one button and a swipe, a search button at the top, and a sidebar a quarter of the screen wide. The newest `@bundu/ui` is 2.10.0, built from registry 4.84.
- **[One shell for every product](/patterns/product-shell):** pages that fold under their place, and the address of each brand's mark as a picture.
- **[Contracts](/registry/contracts):** 105 component contracts, 57 of them for the Dashboard Standard. `icon-picker` and `copy-button` are new.
- **Counts:** 734 items in the registry.

### Changed — the pages describe registry 4.83.0 (2026-12-29)

Refs mzizi-dev/mzizi-registry#940.

- **[Mzizi Roots](/roots/overview):** the crates are at 0.27.0. The page says what that breaks in `mzizi-resilience`, and what `mzizi-discovery` can now write into a page's head.
- **[Contracts](/registry/contracts):** nine library contracts (was seven): a set of circuit breakers and a store for the last good answer are new.
- **[Dashboard Standard](/patterns/dashboard-standard):** the newest `@bundu/ui` is 2.9.0, built from registry 4.83.
- **[One shell for every product](/patterns/product-shell):** how to give the header, the sidebar and the phone menu your framework's own link, and how to show a place that a person can't open.
- **[Doctrine](/foundations/doctrine):** the API serves the seven engineering constraints at `/v1/engineering-constraints`. The page said it had no such route.
- **[Status](/status):** the language's newest release is `v0.36.0`.
- **Tools:** the [MCP server](/toolchain/mcp) is 0.35.0, whose contrast check takes what the colour is for, and the [skills](/toolchain/skills) are 0.38.0.

### Fixed — two more pages say modules are partly built (2026-12-29)

Refs mzizi-dev/mzizi#110.

- **[Status](/status) and [RFC-0014](/rfcs):** they still said modules are not built, and that the newest release is `v0.28.0`. A program's files can import each other since `v0.35.0`.

### Changed — the pages describe registry 4.82.0, and modules in a program (2026-12-29)

Refs mzizi-dev/mzizi-registry#935, mzizi-dev/mzizi#110.

- **Counts:** 732 items in the registry, and 103 component contracts, 55 of them for the Dashboard Standard. The [contracts page](/registry/contracts) lists all 55, with the header, the profile and settings parts, and the parts of a workspace and a chat.
- **[Mzizi Roots](/roots/overview):** the crates are at 0.26.0. Fifteen components render unstyled from `mzizi-roots`, among them the parts of a pay page: the order summary, the ways to pay, the payment's status and the receipt. The page says what 0.22.0 breaks in the footer.
- **[Dashboard Standard](/patterns/dashboard-standard):** the newest `@bundu/ui` is 2.8.0, built from registry 4.82.
- **Modules:** a program can span files that import each other, since the language's v0.35.0 on 28 December ([Status](/status#released-to-main-on-28-december-2026)). The pages said Mzizi has no modules. Tracker rows P1 and P5 are 🟡. There is still no standard library and no concurrency.
- **Tools:** the [CLI](/toolchain/cli) is 0.18.0 and the [skills](/toolchain/skills) are 0.36.0.

### Changed — the Discover card and the card deck as they are in registry 4.71.0 (2026-12-28)

Refs mzizi-dev/mzizi-registry#866.

- **[Discover Standard](/patterns/discover-standard):** beside a square picture, a card's facts stand under its title. On a phone, a deck's two buttons stand on the picture, and a swipe can start on one.
- **[Dashboard Standard](/patterns/dashboard-standard):** the newest `@bundu/ui` is 1.9.0, built from the registry just after 4.71.0.

### Changed — Bundu SDK repository references (2026-12-27, #171)

Updated the active SDK repository links in the contract and standard guides to
`mzizi-dev/bundu-sdk`. Historical pull request citations remain unchanged.

### Changed — the pages describe registry 4.69.0 (2026-12-26)

Refs mzizi-dev/mzizi-registry#866, mzizi-dev/mzizi#122.

- **Counts:** 711 items in the registry, 415 of them in N2.
- **[Dashboard Standard](/patterns/dashboard-standard):** the newest `@bundu/ui` is 1.7.0, built from registry 4.70.
- **[Tracker](/tracker):** four designs join Tier 2, from RFC-0016: the container, bare-metal and Workers targets, and connectivity (P13 to P16). None is built.
- **Compiler size:** 35,331 lines on `main`. The other measured figures stay at `v0.24.0`.

### Changed — the phone menu holds five places evenly (2026-12-26)

Refs mzizi-dev/mzizi-registry#901.

- **The product shell** and **Mobile first:** up to five places share the phone menu's pill evenly, each with its icon and its name. A place stands outside as a round button only when it has `aside: true`. The pages say when to use four places, when five, and what larger text does.
- **The product shell:** the header's icons are plain on one capsule, each can be left out, and a product's own mark is 33px, with a `logo` slot in Astro.

### Added — a place card with a photo, its credit and facts with an icon (2026-12-26)

Refs mzizi-dev/mzizi-registry#866, mzizi-dev/mzizi-registry#894.

- **A deck of cards:** the same page says when to use `card-deck`, how, and what to use on a page without scripts (mzizi-dev/mzizi-registry#897).
- **The Discover Standard:** the page says how to draw a city or a place with `DiscoverCard`: a photo across the top or in a square on the right, the photographer's credit inside it, and facts with an icon, one to a line. It has an example.

### Fixed — the connectivity bar example uses the 45px touch floor (2026-12-26, #137)

- **[Syntax](/syntax):** the Retry button in the example is `min-h-[45px]`, not 48px. It was the last page that still showed the old floor.

### Changed — the newest `@bundu/ui` is 1.5.0 (2026-12-26)

Refs mzizi-dev/mzizi-registry#866.

- **[Dashboard Standard](/patterns/dashboard-standard):** the newest `@bundu/ui` is 1.5.0, built from registry 4.68. It gives the Profile and Settings pages and the update prompt a little more room, and removes nothing.

### Changed — the CLI is at 0.17.0 (2026-12-26)

- **Changed, `/toolchain/cli`:** the latest published version is 0.17.0, on npm and crates.io, and the version table says what it brings: `mz plan` and `mz chat` plan with skills 0.33.0.

### Changed — the language is at v0.28.0, with the owner's first decisions on modules (2026-12-26)

Refs mzizi-dev/mzizi#110.

- **[Status](/status):** a section for the releases of 25 December, `v0.25.0` to `v0.28.0`. One line of the compiler changed, so the measured figures stay at `v0.24.0`.
- **[RFCs](/rfcs):** RFC-0014 lists the seven questions that the owner decided, on modules and on Rust crates. None of it is built.
- **Roadmap and Ecosystem:** `mzizi-roadmap` is superseded. Both pages said that it is archived, and GitHub says that it is not.

### Changed — the pages describe Mzizi 4.67.0 (2026-12-26)

Refs mzizi-dev/mzizi-registry#866.

- **Component registry:** 710 components, 28 of them in the shell node, and 89 component contracts, 45 of them for the Dashboard Standard.
- **Product shell, Profile and settings:** a site with no React can use the same header, phone menu, Profile and Settings, from `@bundu/ui`. The pages name the components and the first version of each.
- **Product shell:** in Astro, each place in the phone menu can say for itself whether it is the current one.
- **Dashboard Standard:** the newest `@bundu/ui` is 1.4.0, and app buttons, one-line fields and the quick search are pills.
- **Mzizi Roots:** the crates are at 0.20.0. That release is breaking for Rust code that builds a `BottomNavItem`, and the page says what to change.
- **MCP server, skills and API:** the MCP server is at 0.33.0, and npm, the MCP server and the API all serve skills 0.33.0.
- **Icons on these pages** are drawn from registry 4.67.0. None changed its shape.

### Added — what to do when a ChatGPT sign-in stops (2026-12-25)

- **[Connect a client](/toolchain/connect#chatgpt):** the ChatGPT section says what "Unknown client_id" and "Missing OAuth callback data" mean, and what to do about each.

### Changed — the phone menu holds four places in its pill, with a fifth as a round button beside it (2026-12-25)

Refs mzizi-dev/mzizi-registry#890.

- **The product shell and Mobile first:** they describe the new menu: four places in equal slots of a pill, a fifth as a round button to its right showing its icon only, on a solid strip in the page's own colour, 62px tall, 18px from the sides (8px under 360px) and 16px off the bottom.

### Fixed — which version each copy of the skills serves (2026-12-25)

Refs mzizi-dev/mzizi-registry#838.

- **Skills:** npm and the MCP server serve 0.32.0. The API still serves 0.31.0 until the next registry release.
- **Tokens:** the values are from brand version 4.2.0.

### Changed — the helix tables read on a phone (2026-12-25)

Refs mzizi-dev/mzizi-registry#838.

- **The helix:** the node and rung tables have fewer columns, so that each covenant shows on a phone. On a phone the covenant started off the screen. No fact changed.
- **Product shell and Television:** two code samples are whole components that you can paste.

### Added — the product shell, reading page, profile and settings, and television pages (2026-12-25)

Refs mzizi-dev/mzizi-registry#838. Registry 4.56 to 4.62 gave every product one header, one phone menu and one Profile and Settings page, and no page here showed how to use them.

- **[Product shell](/patterns/product-shell):** the header, the sidebar, the floating phone menu and the layout that holds them, with a page to copy.
- **[Reading page](/patterns/reading-page):** one page shape for guides, support, privacy and forms.
- **[Profile and settings](/patterns/profile-and-settings):** N13 identity: the card, the tabs, the parts, and the rules for who can see a profile.
- **[Television](/patterns/television):** the menu, settings and focus for a remote.
- **Icons:** the page icons `circle-user` and `monitor` are Mzizi's own.

### Changed — the docs follow registry 4.62 (2026-12-25)

Refs mzizi-dev/mzizi-registry#838.

- **The helix:** five rungs, with N13 identity, and the new number of components in each node. The placing guide says where a person's own pages go.
- **Counts:** 706 items in the registry (was 698), with a fourth hook, and 247 of Mzizi's own icons (was 212). The semantic icons gain an Economy group.
- **Tokens:** `/v1/brand` publishes ink for `--primary` and `--ring`, not tanzanite and cobalt. Bundu Family joins the brands, in baobab.
- **Mzizi Roots:** the crates are at 0.19.0, and the page says what each release since 0.15.0 carried.
- **Skills and the MCP server:** 0.32.0.
- **Mobile-first:** the phone menu places itself, so the example no longer wraps it in a fixed box, and each item has its `id`.

### Fixed — the Connect page names everything that needs sign-in (2026-12-24)

Refs mzizi-dev/mzizi-registry#838.

- **Connect:** docs reports and the docs file search (`docs_query_docs_filesystem_mzizi`) need sign-in with a free account. The page named only `fundi` and issue reports.

### Changed — tables that read on a phone (2026-12-24)

Refs mzizi-dev/mzizi-registry#838.

- **Kweli Address, Discover detail, Doctrine and Pilots:** the tables with a long last column have fewer columns. On a phone, that column started off the screen, so the rows looked empty. No fact changed.

### Fixed — every page checked against what is live, and the CLI's 0.16.0 (2026-12-24)

Refs mzizi-dev/mzizi-registry#838. All 79 pages were compared with registry 4.55.0, the npm and crates.io packages, the MCP server's own `describe`, the published standards and the language at `v0.24.0`.

- **Dashboard Standard:** 35 components, not 31. `@bundu/ui` 0.3.0 and later are on npm (the page said to wait for them), every component has a React build, and the density table gives the live heights: 33px on a mouse and 45px on touch for rows and menus. No control is under the Bundu floor any more.
- **Discover Standard:** the components are on npm since `@bundu/ui` 0.3.0, the React builds exist, and the links' real heights replace the note not to copy them.
- **Component contracts:** 79 contracts in four families (`app/`, `discover/`, `site/`, `ui/`) and seven library contracts in `lib/`. The three hit-region gaps are closed.
- **Kweli Address:** live on the API and in `@bundu/ui` 0.6.0 and later; its links are 45px on touch, not 44.
- **The MCP server:** docs feedback and reading the docs' files need sign-in with a free account. The page, the toolchain overview and the ecosystem page said they did not.
- **Mzizi Roots:** sixteen crates, not fourteen; `mzizi-resilience` and `mzizi-chaos-engine` were missing. The Astro Markdown renderer is on npm, and `/v1/rs/markdown-renderer` names `mzizi-roots`.
- **The CLI:** the latest version is 0.16.0, with Homebrew among the ways to install it. The ecosystem page lists `mzizi-cli` and `mzizi-plugin`, and no longer says the CLI is built in a private repository.
- **Server layers:** `@bundu/server` 0.2.0 is on npm.
- **The Bundu floor:** the published standard is at 1.1.1, and the number rule links its own standard, the Bundu Order 5.1.0.
- **Counts, sizes and dates:** the item types on the schema page, the components per node on the helix page, the API bundle's size, the page edge on the standards comparison (17 to 42px), and the read dates on the token and type pages.

### Fixed — the Discover Standard example names Mukoko Circles with a capital (2026-12-23)

- **Changed:** on the Discover Standard page, the Astro example's brand slot and home label read `Mukoko Circles` (were `mukoko circles`), as every brand wordmark takes an initial capital (owner, 2026-11-23). The registry's discover-shell contract example and doc comment got the same fix in mzizi-registry#862, merged on 2026-12-23.

### Added — headings for websites, and registry 4.55 (2026-12-23)

Refs mzizi-dev/mzizi-registry#838.

- **Typography:** a new section, Website headings, gives the bigger heading sizes a website turns on with `data-mzizi-headings="site"`, beside the app sizes.
- **Every page:** the page title and the headings in the text take those sizes, as on mzizi.dev: the title is 48px on a desktop and 35px on a phone.
- **Versions:** `@nyuchi/mzizi-skills` 0.31.0, `@nyuchi/mzizi-mcp` 0.31.0 and the Mzizi Roots crates 0.15.0.
- **Icons page:** the 212 glyphs are in registry release 4.55.

### Changed — the last seven borrowed page icons are Mzizi's own (2026-12-22)

Refs mzizi-dev/mzizi-registry#839.

- **Icons:** the brain, chef's hat, chip, DNA, flask, ruler and scale on these pages are Mzizi's drawings. Only the GitHub, Apple and Google marks come from elsewhere.
- **Icons page:** it says 212 glyphs; it said 205.

### Fixed — the cookie notice's buttons and links in notes (2026-12-22)

Refs mzizi-dev/mzizi-registry#838.

- **The cookie notice's buttons** are drawn as pills. Mintlify's own styles override a plain corner rule, so `style.css` sets the variables the corner is drawn from and clips the button.
- **Links inside a note, tip or warning** are cobalt, like the links in the rest of the page.

### Changed — language figures measured at v0.24.0, Mzizi's own icons, and mzizi.dev's link colour (2026-12-22)

Refs mzizi-dev/mzizi-registry#838.

- **The language's figures** come from a build of `v0.24.0` (`52cc7c0`), run on 22 December 2026: 742 tests in the compiler and benchmark harness crates, 199 language harness entries with 81 diagnostic codes, twelve primitives with 67 contract clauses, and the IR's sharing over 14 files. They were `v0.12.0` and `v0.13.0` figures.
- **The compiler, language harness and cookbook pages** use the released `mz` in their commands. The `cargo run --bin mz` commands stopped working when the binary moved to the Mzizi CLI.
- **The benchmark pages** say every backend arm exists and none has run.
- **Added:** RFC-0017 (rendering) and RFC-0018 (function values) in the RFC index, `MZ0977` in the compiler's code table, and what changed in the language since 14 November on Status.
- **Icons:** 23 more page icons are Mzizi's own. Seven have no Mzizi drawing yet and stay Lucide's.
- **Links in a page's text** are cobalt, as on mzizi.dev, and the cookie notice's buttons are pills.

### Changed — the CLI, skills and Roots pages state today's facts (2026-12-22)

- **Added, CLI:** a row for `0.15.0`, which carries the language commands in the same `mz` binary.
- **Changed, Mzizi Roots:** ten components render unstyled from `mzizi-roots`, not eight; docs-shell and site-icon are the new two.
- **Changed, Skills:** npm, the MCP server and the API all serve `0.29.0`, checked today. Refs mzizi-dev/mzizi-registry#838.

### Changed — registry 4.54.0: Tailwind's steps on the Bundu Order, and current versions (2026-12-22)

- **Changed, Design tokens:** Tailwind's numbered steps follow the Bundu Order from registry 4.54, so `p-4` is 17px. The page said they count in 4s.
- **Changed, versions:** crates 0.14.0, skills 0.29.0 and MCP 0.30.0. Refs mzizi-dev/mzizi-registry#838.

### Changed — content fills the page on a desktop (2026-12-22)

No issue: the owner asked (2026-12-22), "Why is content still half only".

- **Every page:** the content column is up to 959px wide, from 688px, so tables, code and cards use the space beside the menu. A line of text stops at 833px, as on mzizi.dev.
- **Overview:** it shows its contents list on the right, as every other page does.
- **Logo:** drawn at mzizi.dev's size.

### Changed — the docs look like mzizi.dev: the same menu, footer, logo, icons and button shapes (2026-12-22)

Refs mzizi-dev/mzizi-registry#838. The owner (2026-12-22): "The mzizi site and beta site need to be fully aligned", "Same as the docs site".

- **Menu:** the tabs read The language, CLI, Components, Platform (they were Language, Toolchain, Components, Platform), and the CLI tab opens on the CLI page. The header links to the org on GitHub and to the Registry API. No page moved, so every link still works.
- **Footer:** the site's three link columns (Explore, For agents, The org) and Contact, in place of two email addresses.
- **Look:** the tree mark and wordmark, the mineral strip down the left edge, pill buttons at 42px on touch and 36px on a desktop, 14px card corners, and Mzizi's own icons for 47 of the icon names these pages use (`icons.css`, written by `scripts/generate-icons.mjs`). An icon Mzizi has not drawn stays Lucide's.

### Changed — sizes, spacing and icons follow registry 4.53, and the versions are current (2026-12-22)

Refs mzizi-dev/mzizi-registry#838.

- `foundations/` states the Bundu Order sizes: the spacing ladder, the 5px smallest corner, page margins of 17, 28, 35 and 42px, controls at 42 / 45 / 49 / 56px on touch and 28 / 33 / 36 / 42 / 49px on a desktop, and Mzizi's own 205 icons.
- The registry's count is 698 on every page that states it (it was 693).
- The MCP server is 0.29.0, the skills bundle 0.28.0 and the Rust crates 0.13.0. `toolchain/overview` says twelve skills, as `toolchain/skills` does.
- The site description says that four pilots have run, as the pages do. It said two.

### Changed — the plugins install from mzizi-dev/mzizi-plugin, in Claude Code and Codex (2026-12-22)

`toolchain/skills` and `toolchain/connect` give the plugins' new repository and say what someone who installed from `mzizi-dev/mzizi-registry` should do. The Codex install is documented with the commands that were run, in place of the notes that said to wait for mzizi-registry#520. The top of `toolchain/connect` no longer says that no client was run: the plugin was, in both.

### Fixed — the Kweli lockup example writes Mukoko (2026-12-13)

On `patterns/kweli-address`, the `BrandMark` lockup example's tagline reads `Mukoko · Africa`, as the registry's `app/brand-mark` contract 1.4.0 does (mzizi-dev/mzizi-registry#793). It was the last lowercase wordmark on the site that the 2026-11-23 capitalisation pass left.

### Fixed — Published Roots and toolchain versions (2026-12-14)

Update the Roots installation examples to 0.12, the CLI to 0.15.0 and the skills bundle to 0.25.0.

### Added — Server layers page (2026-12-08)

A new page, **Platform → Server layers** (`platform/server-layers`). It explains how the Nyuchi and Mukoko servers are layered: data, workflows, agents, the servers API and surfaces. It uses the move of Kweli's place generation into Fundi Places as a worked example, and lists the `server-*` helpers, including the new `server-problem` and `server-m2m`, with a Worker example for checking a WorkOS machine caller.

### Changed — release docs describe trunk releases (2026-11-28)

The playbook change loop, the registry contributing page and `AGENTS.md` say every pull request targets `main` and every merge is a release, with no `staging` branch. Links to the registry's `staging` branch now point at `main`.

### Added — org-standard community files (2026-11-24)

No issue: bootstrap proposal from `nyuchi/.github`. Documentation files only; no package or code change, and nothing changes for a reader of the docs.

- Adds the org-standard `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md` and `.github/PULL_REQUEST_TEMPLATE.md` where they were absent.

- **Changed:** The CLI page and every command it names follow the Rust CLI (mzizi-cli 0.14.1, owner decisions 2026-11-17 to 2026-11-23). `toolchain/cli.mdx` now installs `mz` with `npx @nyuchi/mzizi-cli`, `npm i -g @nyuchi/mzizi-cli` or `cargo install mzizi-cli`, lists the commands as `mz add`, `mz floor`, `mz explore`, `mz plan`, `mz chat` and `mz login`, says `mzizi` and `fundi` are deprecated names, warns off `0.14.0` (its npm binaries were not executable), and drops the `createFundi()` library section (the package no longer exports it). `mzizi check` is `mz floor` on `foundations/spacing-layers`; `mzizi add` is `mz add` on `cookbook`, `registry/consuming`, `roots/overview`, `patterns/discover-standard` and `toolchain/overview`; `AGENTS.md` states the new version. Install commands were checked against the published packages: `npx @nyuchi/mzizi-cli --version` prints `0.14.1`.

- **Changed:** Write every brand wordmark with an initial capital (owner decision, 2026-11-23): Mukoko, Nyuchi, Shamwari, Bundu, Mzizi, Kweli. `AGENTS.md` no longer says the other wordmarks stay lowercase, and also records the same day's rulings that there are no "sister brands" (the ecosystem has pillars, initiatives, projects and Mukoko apps) and that Shamwari is open-weight AI, not "sovereign AI". `toolchain/skills.mdx` no longer describes the `mukoko-design` wordmark as always lowercase. The brand tables on `foundations/tokens` and `patterns/dashboard-standard`, the narrative spine and the closing lines on `ecosystem`, the image descriptions on `patterns/dashboard-standard` and `patterns/discover-standard`, and `patterns/kweli-address` write the brand names with a capital. The `patterns/kweli-address` heading is now "The Kweli mark and lockup", so its anchor is `#the-kweli-mark-and-lockup` as before. Code identifiers (package names, repository names, domains, slugs) are unchanged.

- **Fixed:** Say which account the sign-in uses. `console`, `toolchain/mcp` and `toolchain/connect` now say that the console and the MCP server's sign-in operations sign in with a Mukoko Account at `accounts.mukoko.com`, which offers to create one. `console` also says every console page needs sign-in and JavaScript, and that the same registry data is public on `mzizi.dev`, `api.mzizi.dev` and the MCP server.

- **Fixed:** Sync compiler size, standard kernel and UI tracker rows, and backend benchmark arm availability with language main. Detect benchmark arms from their manifests.

- **Fixed:** Document the published Roots 0.11.0 and API types crates. Reuse the MCP version matcher and keep historical changelog entries out of the current crate availability check.

- **Fixed:** Refresh the CLI, MCP and skills package versions on their toolchain pages and check the same version wording for all three.

### Added — design-system content moved in from Bundu Docs and Nyuchi Docs (2026-11-23)

docs.mzizi.dev is the one home of the design system's documentation. Bundu Docs is retiring its
old copy of the Mzizi pages, so the design-system facts it held that these pages did not are
now here, checked against the registry and the API on 23 November 2026. Nothing stale came
across: the five-mineral palette, six of the eight old status categories, the ten-node model and the
database-backed tokens stay retired.

- **`foundations/typography`:** the type scale `/v1/brand` publishes (Display 72px to Code
  14px, with weights and fonts), and the fluid sizes, letter spacing and `tabular-nums` the
  registry's brand source carries for it. `next/font/google` for loading the fonts.
- **`foundations/motion`:** the motion tokens: four duration tiers (100, 200, 350, 500ms), four
  easing curves, the list staggers, and how `mzizi-motion`'s `useMotion()` handles reduced
  motion. A `motion-reduce` example.
- **`foundations/tokens`:** the trust token families (`--assurance-*`, `--attestation-*` and
  the legacy `--tier-*`), which the warning there said were not defined; the spacing scale up
  to the 128px page hero; the toggle, checkbox, tabs, card and dialog specifications, and
  toggles in the pill-shaped rule; elevation and z-index tokens; `adopterType` on the
  ecosystem rows.
- **`foundations/icons`:** semantic icons (`<Icon name="success" />`) and their size presets
  from `mzizi-icons`, and the ecosystem's common icons.
- **`foundations/accessibility`:** why lightness survives colour-vision deficiency where hue
  does not, the registry's high-contrast values and their status, an APCA calculator, and how
  to turn the screen readers on.
- **`foundations/internationalization`:** Tifinagh and Bamum coverage, the CSS logical
  properties by name, and the `rtl-conformity-check` assurance component.
- **`foundations/bundu-floor`:** the published standard at `standards.bundu.org/bundu-floor`
  (1.1.0) and its `floor.json` data.
- **`patterns/architecture`:** the layer rules, and what a server page wrapper does.
- **`architecture/nodes`:** examples of the third-party marks that may carry their own hex, and
  semantic icon names.
- **Content style:** rainy and dry seasons and shared metaphors (`content/writing`), the
  population and economic-status wording (`content/inclusive-language`), and the `sonner`
  toast for non-blocking errors (`content/error-messages`).

### Changed — the Bundu floor moves to 45px and 24px, and spacing becomes layered (2026-11-19)

The owner's rulings of 19 November 2026 set the hit regions and the spacing. They ship with the registry release that carries these tokens. Touch is 45px, the desktop is 24px, and the layer values replace the 14px inset and 7px gaps.

- **Hit regions.** Touch goes from 49px to 45px (3 × 15, above WCAG 2.5.5 and Apple's 44). Desktop goes from 28px to 24px (3 × 8, WCAG 2.5.8). Every page that stated 49px or 28px now states the new values.
- **Spacing layers.** `foundations/spacing-floor` is now `foundations/spacing-layers` (the old URL redirects). It sets a default and a dense value for each layer: controls, chips, pills, cards, containers and layout, with the `--space-*` and `-dense` tokens. Both values are floors, and nothing goes below dense.
- **Density.** The spacing layers page explains density: white space where it serves the reader, dense where the content needs it. Dense controls keep the full hit region.
- **Label and sibling gaps.** `--space-label-gap` is 7px, dense 5px, the gap between a label and its field. Sibling items in a list, grid or toolbar take `--space-card-gap`: 14px, dense 7px.
- **Control heights.** `spacing-control-sm` rounds from 32 to 33, `spacing-control-lg` and `--touch-target-sm` from 40 to 41 (the nearest Mzizi number, 41 is prime), `spacing-control-dense` and `spacing-field-sm` from 32 to 33.
- **Pages updated for the new values:** `foundations/bundu-floor`, `foundations/spacing-layers`, `foundations/overview`, `foundations/accessibility`, `foundations/layout`, `foundations/tokens`, `foundations/icons`, `patterns/dashboard-standard`, `patterns/discover-standard`, `patterns/kweli-address` (its two 44px links are 45px), `patterns/mobile-first`, `registry/contracts`, `registry/contributing`, `architecture/nodes`, `content/writing`, `roots/overview`, `toolchain/cli` and `toolchain/skills`.

### Added — the standards comparison (2026-11-19)

- **Added: `foundations/standards-comparison`.** The Bundu floor beside WCAG 2.2, Apple's Human Interface Guidelines, Material 3 and Anthropic's brand guidelines: the numbers, the contrast of Anthropic's accents on its own backgrounds, each system's principles, and the sources. It is in the Foundations navigation.

### Changed — who Mzizi belongs to (2026-11-17)

- **The home page's Ownership section says Mzizi is a Bundu Foundation project, built by Nyuchi,
  and that Nyuchi runs its cyber section (the console and active cyber testing).** It said Mzizi
  owned and operated itself. The owner set this wording on 2026-11-17; mzizi.dev says the same.
  The console page says the same, and the charter page carries a note that this wording
  supersedes its owner line until `CHARTER.md` is amended.

### Fixed — the doctrine constraints are served over MCP 0.24.0; the MCP page lists the new topic (2026-11-17, Refs mzizi-dev/agent-tools#413)

- **`foundations/doctrine` now says the seven engineering constraints are served by `get_doctrine`** with `topic: "engineering-constraints"`, from MCP server 0.24.0. It said they were not served over MCP or the API. The HTTP API still has no constraints route (`/api/v1/doctrine` and the other doctrine paths return 404), so the page says so.
- **`toolchain/mcp` names 0.24.0** as the published version and lists `engineering-constraints` among the `get_doctrine` topics.
- **Two small corrections:** `toolchain/connect` says stdio has no `fundi` operation, not `mzizi_fundi`, and `roots/overview` links registry #710 at its issue page, not as a pull request.

### Added — the Ubuntu doctrine page; the organisation process (2026-11-17, refresh)

Refs mzizi-dev/agent-tools#413. The doctrine text comes from `content/doctrine/` in `mzizi-dev/mzizi-registry` at `staging`; the process text from `nyuchi/.github` at `main`.

- **Added: `foundations/doctrine`.** The five Ubuntu pillars (Family, Community, Society, Environment, Spirituality), the five Ubuntu principles (Survival, Solidarity, Compassion, Respect, Dignity) and the seven engineering constraints (Outdoor readability, Connectivity-gradient design, Multilingual parity, Shared-device awareness, Personal data sovereignty, No surveillance business model, The Bundu floor), in the registry's order and wording. The page is in the Foundations group. The four design pillars on `foundations/overview` are the design system's own and are not the Ubuntu pillars.
- **Added: "How Mzizi is built and released"** on `registry/contributing`: the versioning policy (a merge into `staging` is a PATCH, `staging` to `main` is a MINOR, a MAJOR only when a person runs it, and agents never release one), the squash-or-rebase merge rule, the all-green rule (nothing merges while any check is red or pending; making the gate required in every repository is still pending), and the tooling order as the owner's direction of 17 November 2026, not yet in any repository.

### Changed — the MCP surface is three tools; the runtime and the crates (2026-11-17, refresh)

- **Changed: `toolchain/mcp`.** The server exposes three tools: `mzizi_search`, `mzizi_execute` and `mzizi_feedback`. The page has a search-then-execute example and a table of the earlier names. Those names still work until 1.0.0. `@nyuchi/mzizi-mcp` is 0.23.0.
- **Changed: `toolchain/connect`, `toolchain/overview`, `toolchain/skills`, `toolchain/cli`, `foundations/accessibility`, `foundations/spacing-floor`, `patterns/dashboard-standard`.** Tool calls are written as `mzizi_execute` operations. `toolchain/cli` lists `0.11.0`, which calls `mzizi_execute`.
- **Changed: `platform/api-gateway`.** `api.mzizi.dev` is a Rust Worker (`workers-rs`) since 17 November 2026. It serves the same routes; strict parity was 1669 of 1669 responses identical against the TypeScript Worker. Shared types are in the `mzizi-api-types` crate, not yet on crates.io.
- **Changed: `roots/overview`.** The fourteen Roots crates are at `0.8.0`, and the Markdown renderer is in `mzizi-roots` from that release (install with `version = "0.8"`). `mzizi-tokens` exports `Family` and `FAMILIES`; `mzizi-discovery`'s `SeoConfig` takes a site's own identity. The core of `mzizi-roots` no longer depends on Dioxus. Eight components render unstyled from `mzizi-roots`. Removing Dioxus from the rest is ongoing, not finished. The page describes the unstyled pattern: `data-*` hooks, `tokens.css`, `floor.css` and an opt-in `mzizi-theme.css`. Tailwind is not yet removed from the other components.
- **Changed: `AGENTS.md`, `README.md`.** The API runtime is Rust; the MCP sign-in statement and the Roots version match the pages.
- **Changed: `ecosystem`.** Adds "The Bundu ecosystem": the narrative spine, the four pillars (Bundu Labs, Nyuchi Africa, Mukoko, Shamwari AI) from the ecosystem record, links to bundu.org's ecosystem page and newsroom, and `.cell` as a proposed Bundu Labs project (not adopted). The Mukoko tokens are stated as a proposed project, not on the current roadmap. `api.mzizi.dev` is a Rust Worker.
- **Changed: `registry/contributing`.** The tooling order reads "Rust first, then Deno or Vite+ (vp), never Node by default", labelled as owner direction of 17 November 2026.
- **Changed: `foundations/tokens`.** A banned phrase in foundations/tokens is replaced by 'the other brands'.
- **Not changed yet.** Nothing else is held back.

### Changed — Dependabot proposes no semver-major action updates; release actions at nyuchi/.github 0.9.0 (2026-11-14)

No issue: records the CI changes already on `staging` (`42e31e1`, `33ac0d7`), so the release that carries them has notes.

- `.github/dependabot.yml` ignores `version-update:semver-major` for the `github-actions` ecosystem, so a major bump arrives only when someone chooses it (owner, 2026-11-12). The ignore rule never blocks security updates. Dependabot reads its configuration from `main`, so the rule takes effect once this release lands.
- `main-release.yml` and `staging-version.yml` pin `nyuchi/.github`'s `next-version` action and `reusable-staging-release.yml` workflow at 0.9.0 (`755c937`), up from 0.7.0 (`c2e2506`); Dependabot's actions group.
- Nothing published changes: no page, navigation entry or redirect moves.

### Changed — `@nyuchi/mzizi-mcp` 0.20.0, registry 4.37.0 (2026-11-13, freshness)

No issue: a freshness update after registry 4.37.0 (`7c6449a`) and `@nyuchi/mzizi-mcp` 0.20.0.

- **Changed (`toolchain/mcp`):** the page says `@nyuchi/mzizi-mcp` is 0.20.0, read from npm on 13 November 2026 (was 0.19.0). The hosted server and the MCP Registry list the same version. The MCP's bundled brand data now carries the desktop tier of the Bundu floor beside the 49px touch target, which no page stated otherwise.

### Changed — the Bundu floor has two tiers; the plugin split; the 12 November package versions (2026-11-12, freshness)

No issue: a freshness update after registry 4.36.0 (`f94666b`), `@nyuchi/mzizi-skills` 0.20.0, `@nyuchi/mzizi-mcp` 0.19.0 and `@nyuchi/mzizi-cli` 0.10.0. Refs [mzizi-dev/mzizi-registry#660](https://github.com/mzizi-dev/mzizi-registry/issues/660).

- **Changed (`foundations/bundu-floor`):** the page states the owner's 12 November ruling ("yes do the device-based floor, desktop body 15px"). Touch (a coarse pointer, or under 64rem) keeps a 49px hit region and 17px body; a desktop (64rem and up, fine pointer, hover) has a 28px hit region, 15px body, 17px large body, fields at 36px (32px compact) and 14px captions. The "what the floor is", layers and migration tables, the build-failure rules and the Bundu Order bullet are rewritten to match. The spacing floor and contrast are unchanged.
- **Changed (`foundations/accessibility`, `foundations/typography`, `foundations/tokens`, `foundations/overview`, `foundations/layout`, `foundations/icons`, `patterns/dashboard-standard`, `patterns/discover-standard`, `patterns/mobile-first`, `registry/contracts`, `registry/contributing`, `architecture/nodes`, `toolchain/skills`):** every sentence that said "a 49px hit region on every device" or "17px body on every device" now names the tier. The accessibility size-role table gains a hit-region column per tier.
- **Changed (`toolchain/skills`):** the page describes two plugins from the same marketplace: `mzizi` (seven Markdown skills and the Mzizi MCP, no scripts or hooks, `1.10.0`) and `mzizi-dev` (five dev skills, their scripts and hooks, `0.1.0`), with `/plugin install mzizi@mzizi` and `/plugin install mzizi-dev@mzizi`. The bundle is `0.20.0`, up from `0.19.0`.
- **Changed (`toolchain/cli`, `toolchain/mcp`):** `@nyuchi/mzizi-cli` is `0.10.0` (a dependency refresh, a new row in the version table) and `@nyuchi/mzizi-mcp` is `0.19.0`.
- **Changed (`registry/overview`, `ecosystem`, `benchmark`, `ir`):** the registry holds 693 components, up from 690, read from `/v1/ui` on 12 November 2026; `registry:ui` is 504 and `registry:lib` 70.

### Changed — the agent guide states the owner's release rule (2026-11-12, [mzizi-dev/mzizi-registry#661](https://github.com/mzizi-dev/mzizi-registry/issues/661))

- `AGENTS.md` state the owner's release rule: the owner approves major releases only; minor and patch releases (the `staging` → `main` release PR, its tag and the sync-back into `staging`) and merges of green PRs that have passed review are done by agents following the repo's playbook, without asking the owner (owner, 2026-11-02). "Only the owner releases `staging` to `main`, or an agent the owner has authorised for that release" and the progress-report line (report ticks never publish, release, merge or deploy without the owner's approval) are replaced with it. Merge method, the merge gate, auto-merge and the changelog rules are unchanged. Nothing served or published changes.

### Changed — status.mdx states the full test run at language `main` (2026-11-12, freshness)

- `status.mdx` now states the result of a full `cargo test --workspace` run at language `main` (`f9bea2b`, Linux, 12 November 2026): 771 tests across 38 result blocks, 636 in the compiler crate, 770 passed, none failed, one ignored. The README's 765 in 29 suites stays beside it as the README's figure, and the page no longer says the suite was not re-run.

### Fixed — the API, the MCP server and the plugin all carry skills 0.19.0 (2026-11-12, freshness)

No issue: freshness update. Read on 12 November 2026 from `api.mzizi.dev/v1/skills/summary` (`meta.version` 0.19.0), `mcp.mzizi.dev/catalogue.json` (skills 0.19.0, registry `a64e57f`) and the plugin manifest on registry `main` (1.8.0).

- **Changed: `toolchain/skills`.** "Getting the skills" says npm, the MCP server and the API serve 0.19.0 and the plugin is 1.8.0 with the same twelve skills; the plugin section names 1.8.0 and 0.19.0. The earlier lines that said the API and the plugin still carried 0.18.0 are gone.

### Fixed — language pages re-checked at `main` `f9bea2b` (v0.13.0); vanished commit hashes replaced (2026-11-11, freshness)

No issue: freshness update. The language repository's history was rewritten, so `2b36c8f` (the commit `status.mdx` cited as checked) and every other release commit the docs named no longer exist. Read on 11 November 2026 from `mzizi-dev/mzizi`: `main` is `f9bea2b`, tag `v0.13.0` (the release of 1 November, mzizi#146); `v0.12.0` is now `9766929`. Between the two, `compiler/`, `examples/`, `primitives/`, `LANGUAGE-TRACKER.md`, `README.md` and `CHARTER.md` are identical, and so are the benchmark arms apart from a comment and a lockfile; so no tracker mark, test count, line count, diagnostic count or harness figure moved. The suite was not re-run: the counts are the README's at `f9bea2b`, and the harness figures were read at `v0.12.0`. Work on the language's `staging` and in open pull requests is not described as released.

- **Changed: `status`.** The checked commit is `f9bea2b`, and a new section "Released to `main` on 1 November 2026" says what that release carries (backend episodes scored by probes; backend development tasks B2 to B5) and that it adds no language construct. The 29 October section now names `9766929`.
- **Changed: `language-harness`, `compiler`, `programs`, `benchmark`, `cookbook`, `tracker`.** Each page's "checked at" or "measured at" commit is the live one: `f9bea2b` where it describes `main`, `9766929` where a figure was read from the `v0.12.0` source.
- **Fixed: `status`, `tracker`.** The release commits for `v0.4.0` to `v0.9.0` and `v0.11.0` are the hashes the tags point at now (`d1a8ea5`, `80e01c5`, `3928783`, `951e36c`, `550826a`, `effe7c7`, `fb26c23`). Hashes in `pilots` and `ir` that record where a measurement was taken (`ded425a`, `a9c928d`, `9a88e1d`) can no longer be resolved and are left as the historical record.

### Fixed — the CLI is 0.9.0 and the skills bundle 0.19.0 (2026-11-11, freshness)

No issue: freshness update. Read on 11 November 2026 from npm, `mcp.mzizi.dev/catalogue.json` and `api.mzizi.dev/v1/skills/summary`; `node scripts/check-freshness.mjs` reported these two drifts and now reports none.

- **Changed: `toolchain/cli`.** `@nyuchi/mzizi-cli` is 0.9.0 (was 0.8.0). A new row in the version table, and the `mzizi add` section now describes `--type` (`--target` is the same flag) and the five types it installs, `mzizi`, `tsx`, `astro`, `swift` and `kotlin` (`rust` and `typescript` are accepted spellings), and how the type is chosen from the project. Pages that show `--target astro` or `--target tsx` stay correct.
- **Changed: `toolchain/skills`, `toolchain/mcp`, `foundations/spacing-floor`.** `@nyuchi/mzizi-skills` is 0.19.0 (was 0.18.0), still twelve skills: 0.19.0 adds none and corrects facts in the release skills and in two language and component skills. npm and the MCP server serve 0.19.0 on 11 November 2026; the API and the plugin (`1.7.0`) still carry the twelve skills of 0.18.0, and the pages say so.

### Fixed — the registry's component count is 690 (2026-11-11, freshness)

No issue: freshness update. Read on 11 November 2026 from `GET https://api.mzizi.dev/v1/ui` (`meta.total` 690, registry v4.28.0 at `f673a91ff03d`).

- **Changed: `registry/overview`.** The table is dated 11 November 2026 and reads 503 `registry:ui` items (was 488) and 690 in total (was 675); the other types are unchanged. The page description says 690 items.
- **Changed: `ecosystem`, `benchmark`, `ir`, `patterns/observability`.** Each states 690 components where it said 675. The fifteen new items are the `react-*` React builds of the `@bundu/ui` primitives (mzizi-registry#640).

### Fixed — stated versions and counts brought back to their live sources (2026-11-04, freshness)

No issue: freshness update. Read on 4 November 2026 from npm, crates.io, `api.mzizi.dev` and `mcp.mzizi.dev`; `node scripts/check-freshness.mjs` reported 24 drifts and now reports none.

- **Changed: `toolchain/skills`.** The bundle is twelve skills (`@nyuchi/mzizi-skills` 0.18.0), not seven at 0.13.0: the table gains `mukoko-design`, `mzizi-architecture`, `ship-release`, `registry-propagation` and `pr-gates`, and the category table lists five `dev`, two `design`, one `language` and four `build` skills. `mukoko-design` is marked restored in 0.15.0. The spacing floor section says 0.17.0 carries it and 0.18.0 is the latest. "Getting the skills" says npm, the MCP server and the API all served 0.18.0, and the plugin (1.7.0) carried the same twelve; the "five skills of 0.8.5" and "waits on #520" prose is gone. The plugin paragraph keeps the Codex note, since the registry has no OpenAI manifest yet.
- **Changed: `toolchain/mcp`.** `@nyuchi/mzizi-mcp` is 0.17.0 (was 0.13.0), and the hosted server and the MCP Registry say the same. The floor tools (`mzizi_get_tokens` `family=floors`, `mzizi_get_doctrine` `topic=bundu-floor`, spacing inputs on `mzizi_check_accessibility`) are described as served, not "shipping with the next release". `mzizi_get_skills` serves twelve skills at 0.18.0, and the `dev` category lists all five.
- **Changed: `toolchain/cli`, `foundations/spacing-floor`.** `@nyuchi/mzizi-cli` is 0.8.0 (was 0.7.0), which adds `mzizi check [path...]`: a new row in the version table and the commands table, the "coming in" note is now a plain statement, and the spacing floor page says the check is on npm and that the API and the MCP server serve the floors. Its skills row says 0.17.0 carries the floor and 0.18.0 is the latest.
- **Changed: `toolchain/connect`.** The Claude Code plugin carries twelve skills (was seven); the skills package's `adapters/` folder is no longer "from its next release".
- **Changed: `roots/overview`.** The fourteen Roots crates are at 0.7.0 on crates.io (was 0.6.0; published 1 November 2026), in the description, the checked-on sentence, the release history, the `cargo add` text and the `Cargo.toml` example. The 0.7.0 crates still depend on the same crates the page already names; no Dioxus wording changed.
- **Changed: `registry/overview`, `ecosystem`, `benchmark`, `ir`, `patterns/observability`.** The registry holds 675 items (was 656): `registry:ui` 488, `registry:block` 105, `registry:lib` 68, `registry:item` 9, `registry:hook` 3, `registry:base` 1, `registry:theme` 1, read from `GET /v1/ui` on 4 November 2026. The `registry:item` row now says brand assets rather than only the Mzizi mark.
- **Changed: `AGENTS.md` (repository).** The CLI (0.8.0), skills (twelve, 0.18.0) and Roots crates (fourteen at 0.7.0) bullets match the pages.
- **Not changed:** the language pages are still checked at `2b36c8f` (`v0.12.0`). Language `main` has since taken one release, `cf3a44e` (1 November 2026), which changes the benchmark runner and backend benchmark tasks and no language construct; the tracker marks, test counts and arms still match. `mcp.mzizi.dev` is pinned at a registry commit older than the API's.

### Removed — Dioxus is out of the stack (2026-11-04, [mzizi-registry#635](https://github.com/mzizi-dev/mzizi-registry/issues/635))

Owner decisions: "dioxus is out!!!"; components and primitives are Mzizi first, then TypeScript, with native (Swift, Kotlin) where they exist.

- **Changed: `roots/overview`.** It no longer calls the Rust crates "for Dioxus" or shows a Dioxus usage example for `MarkdownRenderer`. It says the published `0.6.0` crates still depend on Dioxus, that removing it is tracked in registry#635, and that what renders the Rust components afterwards is not decided. The `dioxus-ssr` mention is gone from the contract-suite paragraph.
- **Changed: `playbook`, `registry/overview`, `registry/contracts`, `registry/consuming`, `ecosystem`, `console`, `charter`, `index`, `status`, `benchmark`, `pilots`.** Live claims that Dioxus is the Rust rendering layer, a "compatible rendering target", the near-term mobile engine or the console's islands now say Dioxus is out and give the owner's rule. `console` and `ecosystem` say the console's islands are Rust (WebAssembly) and that their replacement is not decided. `charter` gains a note that `CHARTER.md` upstream still names Dioxus and has not been amended; its UI-layer, native-mobile and Phase 1 summaries follow the decision.
- **Left as history, deliberately:** the `dioxus` arm in `benchmark` (the directory is still in `benchmarks/arms/`, which the freshness check compares), the pilot results and arm names on `pilots`, the benchmark's "against Dioxus" rows on `index`, `status` and `tracker` (which mirrors `LANGUAGE-TRACKER.md`), the charter's quoted benchmark wording, and the older changelog entries below.

### Changed — every release carries notes built from the changelog (2026-11-04, (repository), [mzizi-registry#619](https://github.com/mzizi-dev/mzizi-registry/issues/619))

- The `main-release.yml` minor release builds its notes (the `CHANGELOG.md` entries since the previous release plus a compare link) before it pushes the tag, so a release with no entries fails and tags nothing, and creates the release as a draft that is published once. GitHub's list of merged pull requests is no longer appended, and a manual re-run no longer rewrites a published release's notes (releases are immutable). No page changes.
- Staging patch tags (`v*`) no longer carry GitHub's auto text: `staging-version.yml` tags with the org workflow's `create-release: false` (it has no input for notes) and a new `release` job writes the pre-release with the `CHANGELOG.md` entries the merge added and a compare link. A merge the changelog gate exempts says so.
- The new `release notes` workflow tests the scripts and, on a `release/` pull request into `main`, fails when the release would have no changelog entries and prints the notes in the run summary. `AGENTS.md` gains "Release notes (hard rule)".

### Added — the spacing floor page, and the floor on the pages that quote sizes (2026-11-04, [mzizi-registry#617](https://github.com/mzizi-dev/mzizi-registry/issues/617))

- New page `foundations/spacing-floor` ("The spacing floor"), listed after "The Bundu floor" in the Components tab: the five floors (14px inset, 7px control, label and item gaps, 1.5 body line height) and their `--inset-floor`, `--gap-floor` and `--leading-floor` variables, why, how the base layer meets them, the `data-mzizi-sizes="legacy"` opt-out, the `mzizi-spacing-exempt: <reason>` exception comment, and where the same numbers are served. It separates what is on registry `main` (4.24.0: base-layer rules and the token test) from what is design intent (contract tests, the geometry guard).
- `foundations/bundu-floor`, `foundations/overview`, `foundations/accessibility` and `foundations/layout` link it; the layout page says `p-3` (12px) is under the inset floor for a text surface.
- `toolchain/cli`, `toolchain/mcp` and `toolchain/skills` say `mzizi check` (`@nyuchi/mzizi-cli` 0.8.0), the MCP floor tools and the `mzizi-design` skill's spacing floor (`@nyuchi/mzizi-skills` 0.17.0) ship with those packages' next releases: npm still has the CLI at 0.7.0.

### Changed — `AGENTS.md` states the new `staging` merge-queue rules (2026-11-03)

No issue: repository guidance only. No page a reader of docs.mzizi.dev sees changes.

- **Changed: Merge convention.** It now names the target `merge-queue-staging` configuration (`SQUASH`, no 5-minute wait, up to 5 entries, `ALLGREEN`) as the owner's to apply in the rulesets, says to read the live values with `gh api repos/mzizi-dev/<repo>/rulesets`, and keeps branches linear until they read `SQUASH` and `0`. It also says to enqueue as soon as the merge gate is met, to forward-port `main`-only commits to `staging` before cutting a release, to skip the sync-back when the trees already match, and that only a major release needs the owner.

### Changed — Connect a client re-checked against current vendor docs; Antigravity, Zed, Cline, Kiro and JetBrains added (2026-11-03, [#82](https://github.com/mzizi-dev/mzizi-docs/issues/82))

Refs #82; companion to the tooling repository's adapters and README fixes. Every format is documented by the vendor, read on 3 November 2026, and not run in the tool.

- **Changed: `toolchain/connect`** now says plainly that no client was run, and gives each section's check date. Two tables are new: a client-by-client "At a glance" with 18 rows, and "Skills, instructions and plugins by client" (where each reads `SKILL.md`, its instruction files and its plugin format), with the frontmatter limits that apply (1,024 characters; Claude Code truncates at 1,536; claude.ai uploads reject any key outside the Agent Skills set).
- **Added: sections** for Antigravity CLI and IDE (`serverUrl` in `~/.gemini/config/mcp_config.json`, no `add` command), Zed (`context_servers`), Cline (`streamableHttp` must be set), Kiro CLI (formerly Amazon Q Developer CLI), JetBrains AI Assistant and Junie, and "Check the server yourself" (the `curl` probes of `mcp.mzizi.dev/mcp`, including the spec deviation: any `https` Origin is accepted).
- **Changed: Gemini CLI and Windsurf.** Gemini CLI is now the enterprise product; free and Google AI Pro/Ultra users moved to Antigravity CLI on 2026-06-18. Windsurf's documentation is Devin Desktop's: servers in `.devin/mcp_config.json` with `url` and `transport`; the old `serverUrl` format is no longer on the page. The heading changes from "Windsurf" to "Devin Desktop (formerly Windsurf)", so `#windsurf` becomes `#devin-desktop-formerly-windsurf`.
- **Fixed: Codex.** The page said the CLI installs the plugin with `/plugins`; OpenAI's guide documents `codex plugin marketplace add` and installing from the ChatGPT desktop app, and no CLI install command. `toolchain/skills` said the plugin "installs" in Codex and ChatGPT from the registry's pull request; it now says there is no Codex plugin until mzizi-registry#520 reaches `main`, and what to do instead. The "What is not verified here" list is rewritten to match.
- **Changed: `toolchain/mcp`, `toolchain/skills`** list the new clients, and `toolchain/skills` says which clients read `.agents/skills/` (Cline and Kiro do not) and that every skill's frontmatter will be only `name` and `description` from the release after `0.17.0`.
- **Not changed, flagged:** `check-freshness.mjs` reports drift unrelated to this change (component count 656 against 675, `mzizi-activitypub` 0.6.0 against 0.7.0, `mzizi-mcp` 0.13.0 against 0.14.0, `@nyuchi/mzizi-skills` 0.13.0 against 0.16.0 on `toolchain/skills`); the freshness agent owns those.

### Changed — the docs state the Bundu floor: 17px body, 14px captions, a 49px hit region (2026-11-03, [#79](https://github.com/mzizi-dev/mzizi-docs/issues/79))

Follows mzizi-registry 4.23.0 and `@bundu/ui` 0.8.0 (owner rulings, 1 and 2 November 2026; mzizi-registry#597).

- **Added: `foundations/bundu-floor`**, in the Foundations group after Accessibility. It states the floor (17px body, 14px captions, a 49px hit region on every control, 28px smallest drawn control), how a desktop control keeps 49px (the `hit-area` rule and where it steps aside), the three layers, the contrast floors, a migration table from the 1 November sizes, the `data-mzizi-sizes="legacy"` alias (it restores the sizes from before 1 November and steps out of the floor), the `text-base` vs `--color-base` caution (write `text-body`), what fails the registry's build, and The Bundu Order (the 7px unit, primes, the owner's provenance sentence). It is linked from the Foundations overview.
- **Changed: `foundations/accessibility`** now states two contrast bars, WCAG 2 minimums (7:1 body, 4.5:1 non-body, 3:1 UI) beside APCA 3.0, and the five button-label roles that hold 4.5:1; it said "APCA, not WCAG". Touch targets are a 49px hit region (were 56px default and 48px minimum). It no longer says `mzizi_check_accessibility` simulates colour-vision deficiency or computes APCA: it computes the WCAG ratio only.
- **Changed:** `foundations/tokens` (component specs: button and input 49px, large button 56px), `foundations/typography` (body `text-body` 17px, footnote 14px), `foundations/layout`, `foundations/overview`, `foundations/icons`, `patterns/mobile-first`, `patterns/components`, `registry/contributing` and `architecture/nodes` say 49px, 17px and 14px instead of 56px, 48px, 16px and 12px; `nodes` and the README say contrast has two bars.
- **Changed: the Dashboard and Discover Standards.** The density table notes that every control needs a 49px hit region and that 38 contract rows that predate the floor are pinned in the registry as gaps (19 app, 13 Discover, 3 site, 3 `ui`); app text on touch is 17px. Discover no longer says its controls are the same size on every pointer. `registry/contracts` says 49px.
- **Not changed, flagged:** `toolchain/skills` still describes skills 0.13.0 (npm is at 0.16.0, 0.17.0 teaches the floor once released); `primitives`, `syntax`, `compiler` and `patterns/kweli-address` quote language-side `.mz` files and registry component descriptions that still carry 44, 48 and 56px.

### Fixed — release notes when the previous release has no `CHANGELOG.md` (2026-11-01)

- `release_notes.py` treats a previous release with no `CHANGELOG.md` as the first release, as its docstring says. It matched git's "does not exist" message, but in a checkout where the file exists on disk git says "exists on disk, but not in", so the first `main-release.yml` run that met such a tag stopped before tagging. It now asks git directly (`git cat-file -e`).

### Changed — GitHub releases carry the CHANGELOG entries they ship (2026-11-01)

- Owner, 2026-11-01: a release is not done until its tag and its GitHub release, with notes from `CHANGELOG.md`, exist on the merge commit on `main`. `main-release.yml` now opens each release's notes with every `CHANGELOG.md` entry added since the previous `main` release (`.github/scripts/release_notes.py`, adapted from `mzizi-dev/mzizi`), followed by GitHub's list of merged pull requests. Before, the notes were the pull-request list alone.
- A commit that already carries its minor tag but has no release gets one, and a manual run of the workflow on such a commit rewrites its notes from `CHANGELOG.md`, so an earlier release can be corrected.
- Nothing served changes; only the release pages do.

### Added — the Playbook and the Cookbook; the language pages at `v0.12.0` (2026-10-29)

Refs mzizi-dev/mzizi-docs#72.

- **New pages, `playbook` and `cookbook`, in a new "How we build" group in the Language tab.** The Playbook covers the vision, the mission, the goals, Phase 0 and the kill criterion (and why no claim is made before it is measured), openness, the four recurring loops (authoring, change, progress, freshness) and the practices that let an agent author safely: the content-addressed IR, contracts everywhere, the NDJSON protocol with `exact` fixes, RFC-first design, the tracker and the language harness, drift gates, upstream first, and how an agent's pull request is reviewed. The Cookbook has eight recipes: a component, a service, a container, a program, a diagnostic with its harness entry, an RFC, a benchmark episode and an issue. Its component, service and program snippets, the `MZ0923` and `MZ0910` output, and the eight example programs were run with `mz` built from language `main` at `2b36c8f`. The container recipe and the benchmark commands were **not** run, and the pages say so.
- **Pilots 3 and 4 (2026-10-29) are on `pilots`**, and every page that said "two pilots" now says four, with none showing an advantage. The two new pilots sat at the ceiling and separated nothing. `benchmark` says the React arm has run (pilots 3 and 4), and that there is no new Dioxus, Leptos or Yew work (owner, 2026-10-20).

### Changed — the language is at `v0.12.0` (`2b36c8f`, mzizi#140)

- `status`, `compiler`, `programs` and `language-harness` are re-checked at `2b36c8f`. `status` has a new "Released to `main` on 29 October 2026" section: `HOST` for a generated service, the slim release profile (a measurement of Rust's output through the lowering, not a Mzizi advantage), the `tokio` pin and the merge queue. The `compiler/src` line count is 33,540. The language harness definition is unchanged (same SHA-256). The test count is the language README's; the suite was not re-run.

### Fixed — stale component and package facts

- **`roots/overview` says fourteen crates at `0.6.0`**, not ten at `0.4.0`: the four added are `mzizi-harness`, `mzizi-data`, `mzizi-mongodb` and `mzizi-activitypub`, with the `0.5.0` `mzizi-mongodb` breaking change. `check-freshness.mjs` reported the drift.
- **`toolchain/skills` and `toolchain/mcp` say `@nyuchi/mzizi-skills` and the MCP server are at `0.13.0`.** The API still serves `0.8.5` and the plugin `1.2.3`. The page says the published `mzizi-language` skill still lists expressions and functions as unbuilt (agent-tools#280), and that the tracker wins.
- `patterns/observability` logs `itemCount: 656`, the registry's live total, not 575.

### Added — the Kweli Address page, the `xs` radius and the kweli mark (2026-10-24)

- **New page, `patterns/kweli-address`, in the Patterns group.** It covers the four Address primitives (`address-code`, `address-share-card` with its QR code, the "deliver to" `address-selector` and `address-private-row`), the `signals` and `title` props on `mzizi-trust-meter` for "Address trust", and the kweli mark, favicon and `BrandMark` lockup (`tagline="mukoko · Africa"`). They are on the registry's `staging` branch (mzizi-registry#544, #546), and the page says so. Refs mzizi-dev/mzizi-registry#543.
- **`foundations/tokens.mdx` radii:** five numbers. `xs` is 4px (the 7px unit less 3), and the page says `2xl` is 17px, not the 24px an older skill gave.
- **`registry/contracts.mdx`:** the BrandMark gap now says Nyuchi, Mukoko and Kweli ship. The page used to say only Nyuchi, which was already out of date for Mukoko.

### Added — Dependabot version updates target `staging` (2026-10-21)

- `.github/dependabot.yml` is new: weekly version updates for GitHub Actions, every entry with `target-branch: staging` (owner rule, 2026-10-21: "all dependabot should target staging not main.") and a seven-day cooldown before a new release is proposed.

### Fixed — the Roots crates are at 0.4.0 (2026-10-21)

- **`roots/overview.mdx` says the crates are on crates.io at `0.4.0`**, published on 20 October 2026 for registry release v4.9.0, not `0.3.0`. The install example uses `mzizi-roots = "0.4"`, and the page says `0.4.0` is breaking for code that builds or matches `Inline::Link` (links now carry a `title`) or `ListItem::children` (now `Vec<ListChild>`). `check-freshness.mjs` reported the drift. No page moved and no URL changed.

### Changed — merging is squash through the merge queue (2026-10-21)

### Changed — the language's release of 20 October 2026 (`v0.9.0`, mzizi#120): the status and programs pages name it

- **Read from `mzizi-dev/mzizi` `main` at `6f7b096`, tagged `v0.9.0`.** The status, programs, language-harness, compiler, roadmap and benchmark pages now name that commit. Measured there in a fresh worktree: `cargo test --workspace` gives 765 tests in 29 suites, all passing, 634 of them in the compiler crate; `compiler/src` is 33,518 lines; `mz harness definition` gives 197 entries, 79 distinct diagnostic codes (53 `MZ09xx`, 26 shared) and 49 pending codes; the eight example programs' `mz run` output matches their `.expected` files. Readers see the new figures in place of the 8 October ones.
- **Correction.** The 8 October pages said 80 diagnostic codes, with 27 shared. The definition does not reproduce that figure, and the release added and removed no code entry, so the pages now say 79 and 26.
- **New: RFC-0014 (Tier 2), a draft (mzizi#111).** The RFC index lists `design/RFC-0014-tier2.md`, and it says plainly that nothing in it is built: `mz check` does not accept `import`, `module`, `public` or `extern` today.
- **The C6 review follow-ups** on the status page: the `int` minimum literal under a unary minus (RFC-0013 §3.1), `MZ0710` on a `return`, and `MZ0962` naming another language's spelling as written. The 8 October and 20 October sections stay in the status page's history.

### Changed — the platform's repositories are renamed; the console's direction is stated (2026-10-20)

- **`mzizi-dev/mzizi-api` (formerly `mzizi-api-gateway`).** The API's repository is named in the ecosystem, the platform pages, the toolchain overview and the README. The host, `api.mzizi.dev`, does not change. The old name appears once, in brackets. The owner has renamed the repository; GitHub redirects the old name.
- **The console is standalone, and its direction is stated as decided, not built.** `console.mdx` and `platform/data.mdx` say what runs today (Astro with Dioxus islands, WorkOS sign-in, and no database of its own: the `mzizi-console` repository has no Supabase client, environment variable or migration). They also say what is decided in `mzizi-console#34`: one Rust Worker serving Astro's output, sign-in moved to the server, and Cloudflare D1 for any state it keeps. The ecosystem page, the data page and the README no longer say the console uses Supabase today. The ecosystem page follows the same wording.
- **Build targets.** `charter.mdx` now has a note, after the charter's table and before its phasing, that the owner decided three targets on 2026-10-20 (Cloudflare Workers, containers as a standard OCI image, bare metal). RFC-0016 (mzizi#123) designs them and is approved as design only (owner, 21 October 2026); the charter amendment and every build wave wait for the Phase 0 gate. The charter's own text is quoted unchanged. `compiler.mdx`, `language-harness.mdx` and `status.mdx` still say there is no Workers, Containers or WebAssembly target, because none is built.
- **Components render with Mzizi's own `render()`.** `roots/overview.mdx` has a note that the Roots components' render path is moving to Mzizi's own `render(props) -> String` (registry #506 and #510 are merged) and that Dioxus is still a dependency of `mzizi-ui`, `mzizi-brand`, `mzizi-shell`, `mzizi-docs` and `mzizi-roots` until the migration finishes. The registry overview and the component page no longer call the Rust source Dioxus.
- **Fixed on rebase (2026-10-21).** RFC-0014 is mzizi#111 (mzizi#110 is M2's tracking issue) on `rfcs.mdx` and `status.mdx`. The Roots note no longer names `0.3.0` as the published version. The console pages say it keeps no database of its own today.
- **Scripts.** `scripts/check-freshness.mjs` accepts either gateway name in the `x-mzizi-source` header, since the service may name itself `mzizi-api` after the rename.

### Changed — the earlier console app is named without a framework (2026-10-20)

- **`AGENTS.md` ("Merge convention") and `CLAUDE.md` now describe squash merging through the merge queue**, the org's convention since 2026-10-21: land with `gh pr merge <n> --squash --auto`, which adds the pull request to the queue once the merge gate is met. Rebase and merge commits are disabled in the repo settings and rulesets. The squash commit keeps every commit message in its body (`COMMIT_MESSAGES`). Updating a branch with its base is fine, and the merge queue tests each pull request against the latest base. This replaces the 2026-10-20 "rebase or squash, never auto-merge" entry below.
- **`platform/api-gateway.mdx`'s "Developing" section** now says the gateway's pull requests merge by squash through the merge queue. No page moved and no URL changed.

### Changed — the merge convention: rebase or squash, never auto-merge (2026-10-20)

- **`AGENTS.md` ("Merge convention") and `CLAUDE.md` no longer call this repository rebase-only or say to land with `gh pr merge <n> --rebase --auto`.** They now state the settings read off the GitHub API and rulesets on 2026-10-20: rebase and squash are allowed and merge commits are not (`allow_merge_commit: false`; the org and enterprise rulesets allow only `squash` and `rebase` and require linear history on `main` and `staging`). A linear branch is rebased; one carrying merge commits, including after "Update branch" (required checks are strict), is squashed. Auto-merge is never turned on, because it merges on green CI, before the org merge gate's runtime check and code review. Org admins can bypass the rulesets; agents never do, and nobody uses `--admin`.
- **Releases and sync-back are written down.** A merge into `main` deploys docs.mzizi.dev, so only the owner, or an agent the owner authorised, releases `staging` to `main`: a `release/` branch of `main` plus `staging`'s tree, squashed. After each release a sync PR into `staging` (a branch off `staging` with `main` merged in, squashed) makes the trees match again.
- **`platform/api-gateway.mdx` no longer calls the gateway rebase-only.** Its "Developing" section now says its pull requests merge by rebase or squash and that only the registry pin bot turns on auto-merge, for its own pull request. No page moved and no URL changed.

### Changed — `console.mdx` and `foundations/tokens.mdx` name the registry files they rely on

- **Both pages now name `mzizi-dev/mzizi-registry` where they said "the framework doctrine" or
  "the framework repository".** With the earlier app's framework no longer named, "the
  framework" had no referent.
- `console.mdx` names the `documentation-architecture-framework` doctrine, whose framework is
  "Astro + Vite+ (Capacitor shell)". It links the doctrine's file, `astro-vite-plus.mdx`, at
  registry commit `f10d802`, and quotes its three rules as they read there. The one long
  sentence that held all of this is now three.
- Both pages link `__tests__/tokens-seven-fold.test.ts` at the same commit. They say it guards
  the retired name "Five African Minerals" in the registry's own tracked files. `tokens.mdx`
  said the "five-mineral phrasing" was guarded against, but the test checks only that exact
  name.
- No claim about the console or the palette changed.

### Changed — the earlier console app is named without a framework

- **`console.mdx` and `registry/consuming.mdx` no longer name the framework the owner decided to
  remove from every repository** (owner decision, 2026-10-20, mzizi-dev/mzizi-registry#503).
- `console.mdx`: the earlier app is now "an earlier mini-app", "the earlier manifest" and "the
  earlier client", and the comparison table's first column is "Earlier app" (same rows).
- `registry/consuming.mdx`: an Astro component sits beside its `.tsx` and `.rs` "with no React
  or Vue under it". React and Vue are still named there.
- Removed: that framework's name, five times (four on `console.mdx`, one on
  `registry/consuming.mdx`), and its major version, 5, once ("a … 5 mini-app"). That change
  (#59) touched nothing else on either page.

### Added — Connect a client: the Mzizi MCP server and the skills in every major AI client (2026-10-20)

- **New page, `toolchain/connect.mdx`** ("Connect a client", in the Toolchain tab after Skills). For Claude.ai, Claude Desktop, Claude Code, the Claude API, ChatGPT, OpenAI Codex, the OpenAI API and Agents SDK, Z.ai's GLM Coding Plan, OpenCode, Cursor, VS Code and GitHub Copilot, Windsurf (Cascade) and Gemini CLI it gives the vendor's own config for `https://mcp.mzizi.dev/mcp`, each checked against that vendor's documentation on 20 October 2026 and linked. It says, per client, whether the skills arrive natively (the `mzizi` plugin, or `.agents/skills/` from npm) or over MCP (`mzizi_get_skills`), and how to reach the two tools that need sign-in (`mzizi_fundi`, `mzizi_report_issue`) through `https://mcp.mzizi.dev/mcp/signin`. A closing section lists what could not be verified: the Codex plugin in a live Codex install, per-server sign-in in the portable `mcp.json`, the Devin Local agent's MCP config, and the API snippets, which need account keys.
- **`toolchain/skills.mdx`.** "Getting the skills" is dated 20 October 2026: npm and the MCP server serve `0.11.0`, the API and the plugin still `0.8.5`, because the registry's `^0.8.1` range never takes `0.9` or later; mzizi-registry #520 waits on `@nyuchi/mzizi-skills` `0.12.0` and will move the range to `^0.12.0`, the next skills release, and make the plugin `1.3.0`. "From the MCP server" now says any MCP client can fetch the skills that way instead of installing the npm package. "From npm" names the clients that read `.agents/skills/`. "As a Claude Code plugin" adds that the same plugin installs in Codex and ChatGPT from #520 on.
- **`toolchain/mcp.mdx`.** "Connecting" links the new page, and "The skills" says a client can fetch the skills over MCP instead of npm.

### Changed — the language's fourth release of 8 October 2026: every Tier 1 row is ✅, so M1 is met

The language released `staging` to `main` (mzizi#109, merged as `1d5e578`, tagged `v0.8.0`). It
carries the rest of the text operations (C6, mzizi#106). Every number below was read at `1d5e578`,
not typed. Nothing here is measured against the charter's kill criterion, and no benchmark ran.

- **M1 is met on `main`.** `LANGUAGE-TRACKER.md` marks C6 ✅, so C1–C10 are all ✅ and M1 ("all of
  Tier 1 ✅", mzizi#69) holds. `tracker.mdx` mirrors every row's mark, and the one that moved is C6.
  The public suites stay blocked, by the standard library (P2) alone. `index.mdx`, `status.mdx`,
  `roadmap.mdx`, `tracker.mdx` and `AGENTS.md` say so, and `status.mdx` has a section on the release.
- **Text methods.** `programs.mdx` (Text methods, C6) documents `s[i]` and `s.slice(a, to = b)`
  (`option(text)`), `s.find(t)` (`option(int)`), `s.split(sep)` and `s.chars()` (`list(text)`), and
  `s.parse_int()` and `s.parse_float()` (`option(int)` and `option(float)`), with the `none` cases
  checked on the binary. Its `examples/text.mz` and output are quoted verbatim from `1d5e578`, and
  `mz run` reproduces `text.expected`. The "not built" lists no longer name these methods. Regular
  expressions, padding and number formatting are P2's.
- **Counts.** The workspace has 760 tests (was 744), 629 in the compiler crate (was 613), all
  passing, and 27 suites as the language README states. `compiler/src` is 33,438 lines (was
  33,138). These moved on `status.mdx`, `compiler.mdx` and `language-harness.mdx`.
- **The language harness.** `mz harness definition` has 197 entries (was 191), with 80 diagnostic
  codes (53 `MZ09xx`, 27 shared) and 49 pending codes, both unchanged. The per-entry counts on
  `language-harness.mdx` (depth, grammar, types, precedence, codes, examples) moved by the six new
  text methods, and `mz harness version` now reports definition SHA-256 `4e65c15d…`.
- **The MZ09xx table.** `compiler.mdx`'s table is regenerated from `mz harness definition` at
  `1d5e578`, and the commit it names moves. No code is added. `MZ0915` also reports a literal empty
  `split` separator, `MZ0919` no longer lists the text methods, and `MZ0962` reports `int(s)` and
  `float(s)` on text, with a guess to `parse_int` and `parse_float`.
- **RFC-0013 (`rfcs.mdx`).** Collections, records with methods and text operations are listed as
  built, and the design-only list names what is still not built. §20 Q20 is recorded as decided on
  8 October 2026: built-in methods with tests meet C6.
- **Honesty.** `AGENTS.md`'s "rule that overrides everything else" said text operations, maps, sets
  and methods on user types were missing. Those were C6 to C8, all ✅ now, so the sentence now says
  what is missing (modules, the standard library, concurrency). The rule is unchanged. The two
  pilots still showed no advantage, and only a `service` and a `program` lower.
- **Freshness check.** `scripts/check-freshness.mjs` expects "Mzizi has no modules, standard library
  or concurrency yet" on the three pages that carry it, with P1, P2 and P9 ❌, and no longer expects
  C6 🟡. It also flags a page that says text operations are partial.

### Fixed — the performance suite is on `main`, not in an open pull request

- `benchmark.mdx` said the performance suite (`benchmarks/perf/`) was built in an open pull request,
  mzizi#85. #85 merged on 7 October 2026, so the page now says it is on `main`. Its timings are still
  not committed, and they are not a result.

### Changed — the language's third release of 8 October 2026: collections, records and text methods are on `main`

The language released `staging` to `main` (mzizi#104, merged as `4d0cdc3`). It carries C6 (text
methods, mzizi#98), C7 (collections, mzizi#99), C8 (records and methods, mzizi#101 and mzizi#102)
and the language harness's prefix `not` level (mzizi#100). The pages no longer describe any of
it as staging-only, and the "On staging" sections are gone. The release is tagged `v0.7.0`, which is
`4d0cdc3`. Read at `4d0cdc3`: `cargo test --workspace` 744 tests in 27 suites (613 in the
compiler crate), all passing; `mz harness definition` 191 entries, 80 diagnostic codes and 49
pending codes; `compiler/src` 33,138 lines.

- **Programs** (Language tab): the sections **Text methods (C6)**, **Collections (C7)** and
  **Records and methods (C8)** document the released features. `examples/text.mz`,
  `examples/collections.mz` and `examples/records.mz` are quoted verbatim with the output in their
  `.expected` files; `mz check` accepts each, and `mz run` prints each output. The precedence table
  lists the ten levels the checker reads, with `otherwise` at 6, comparisons and `in` at 7, prefix
  `not` at 8, `and` at 9 and `or` at 10. The "What is not built" list drops the records and the
  staging items, and keeps `option(T)` as a type, the text methods that return an option or a list,
  `fn … changes self`, generics and interfaces (P12).
- **Compiler** (Toolchain tab): the test counts and the line count are re-read. The `MZ09xx` table is
  regenerated from `mz harness definition` at `4d0cdc3`: 53 codes, of which `MZ0960`, `MZ0961`,
  `MZ0963` and `MZ0964` are new. The table of staging codes is removed. The program codes reuse 27
  shared codes, now including `MZ0710` and `MZ0808`.
- **Language harness** and **Status**: the definition's counts at `4d0cdc3` (191 entries, 80 codes,
  49 pending, and the entry counts by field), the `mz harness version` output, and the status table
  rows for text methods (C6, partial) and for collections and records (C7 and C8, built). The
  "On staging" section of Status becomes **The third release** under the release section.
- **What still has to be built** (tracker): C6 is 🟡, C7 and C8 are ✅, and the table has the row P12
  (generics and interfaces, ❌) that the file added with C8's split in the third release. The summary paragraphs
  and the Warning no longer say that maps, sets or records are missing.
- **Index, Roadmap, Benchmark and this repository's `AGENTS.md`**: the sentence "no text operations,
  maps or sets, methods on user types" is replaced with the tracker's marks: no modules or standard
  library (P1 and P2 are ❌), partial text operations (C6 is 🟡), and maps, sets, lists and records
  with methods in a program. The roadmap's Wave 1 and Wave 2 states follow the file, and the public
  suites are still blocked, now on the standard library and the text operations.
- **Freshness check** (`scripts/check-freshness.mjs`): the sentence it requires on the three pages is
  the one above, and it reads the marks of P1, P2 and C6 rather than C6–C8. Its run at `4d0cdc3`
  passes.

These pages describe what is tested, and no benchmark has run on these features: nothing here says a
model writes Mzizi code better than another language. Phase 0 is not complete: the kill-criterion run
has not happened.

### Added — programs, `mz run` and the language harness, after the language's release of 8 October 2026

The language released `staging` to `main` (mzizi#91, merged as `be88017`, whose tree is
`staging` `6a96e41`). These pages now document what it carries as available on `main`. Checked
by building `mz` at that tree: `cargo test` gives 512 tests in the compiler crate and 643 in the
workspace, all passing; `compiler/src` is 26,811 lines.

- **New page, `programs`** (Language tab): a `program` file with `fn`, `let` / `var` and
  assignment, `when` / `else when`, `return` and `print`; `int`, `float`, `bool` and `text`
  with the 11 numeric methods; `match`, `for each` over `range`, `while`, `break`, `continue`,
  `when` and `match` as values, and enums with columns; `result(T, E)`, `error`, `try`, a
  `match` on a result and `main` returning a result; and `mz run` with its exit statuses (0, 1,
  2, 3, 101, 141 and 128 plus a signal). The example programs are quoted verbatim from the
  language repository, with their `.expected` output. What RFC-0013 designs and the compiler does
  not build is listed.
- **New page, `language-harness`** (Language tab): RFC-0012 as amended, the spine of the
  language; what an entry holds; `mz harness version`, `definition [--agent]` and `entry`; which
  facts have one source, which are parallel copies held by tests, and which (`say` and teaching
  text) are written by hand and not compared with the checker; and that its effect on the
  benchmark is a hypothesis, not a result.
- **`compiler`**: `mz run` and `mz harness` in the command table, with `mz run`'s exit-status
  table; `mz build` lowers a program as well as a service; the `MZ09xx` range, with a table of
  all 45 codes (severity, tool, `say` text, fix kinds) **generated from `mz harness definition`**,
  not written by hand; a program's nesting cap of 32; the test counts (643 in 24 suites, 512 in
  the compiler crate) and the line count. The `#mz-build-lower-a-service` anchor is now
  `#mz-build-lower-a-service-or-a-program`.

### Changed — the second release of 8 October 2026 (mzizi#96, `v0.6.0`): tracker marks, the harness and the counts

The language's second release of 8 October 2026 (mzizi#96, merged as `dc156c5`, tagged `v0.6.0`)
is what these pages now check against. Checked by building `mz` at that tree: `cargo test` gives 513
tests in the compiler crate and `cargo test --workspace` 644 in the workspace, all passing;
`compiler/src` is 26,850 lines.

- **The tracker mirrors `LANGUAGE-TRACKER.md` at `dc156c5`** (`tracker`). C1, C2, C3, C4, C5, C9 and
  C10 are ✅; C6 is 📝; C7 and C8 are 🟡. P4 and H1 stay 🟡. The "has no expressions, bindings,
  callable functions, loops, error handling, modules or standard library" sentence, which
  `index`, `status` and `tracker` carried, is now "no text operations, maps or sets, methods on
  user types, modules or standard library yet", and `check-freshness.mjs` checks the new sentence
  and its named rows together. The earlier "rows are still 🟡" and "turn ✅ when they reach
  `main`" wording is gone from `index`, `roadmap`, `status`, `programs` and `tracker`.
- **The MZ09xx table on `compiler`** is regenerated from `mz harness definition` at `dc156c5`, not
  written by hand. It has 45 codes, unchanged, and five `say` texts the release corrected (`MZ0902`,
  `MZ0904`, `MZ0919`, `MZ0921`, `MZ0922`). The shared codes a program reuses are now 25, from 21:
  `MZ0301`, `MZ0302`, `MZ0303` and `MZ0704` were registered in the release.
- **The language harness** (`language-harness`): 137 entries, 70 diagnostic codes, 25 shared codes
  and 51 pending codes (from 133, 66, 21 and 55). The entry-field table now matches the JSON:
  `depth`, `precedence` and `diagnostic` are added; a feature entry's `codes` items carry `code`,
  `say` and `fixes`, and `severity`, `tool`, `kinds` and `trigger` live in each diagnostic entry's
  `diagnostic` object. The drift test is described as it is: it fails on an emitted code that has
  no entry and is not on the pending list, here and on `rfcs` (RFC-0012 §1.2).
- **Programs** (`programs`): the not-built list says most forms are `MZ0919`, and that some, such as
  list literals (`MZ0104`) and `via` (`MZ0917`), fall to generic codes. Checked with `mz check`:
  `let xs = [1, 2]` gives `MZ0104` (and `MZ0917` on the commas), `try f(1) via h` gives `MZ0917`, and
  `1.5d` gives `MZ0917`.
- **Status** (`status`): the checked commit is `dc156c5`, `v0.6.0`, and the first release of the day is
  `be88017`, tagged `v0.5.0`. The harness row reads 137 entries and 70 codes, and the test counts
  read 644 and 513. The release's section now says C1–C5, C9 and C10 are ✅ and C6–C8 are not; the
  section it replaces said all of C1–C10 were ✅. The tracker's "have not moved" paragraph is gone.
- **Roadmap** (`roadmap`): M1 is not reached: C6–C8 are not ✅. Wave 1 says its rows are ✅ since #96.

### Changed — the language pages, for the language's release of 8 October 2026

- **"The harness" is now "the language harness"** on `index`, `rfcs`, `tracker` and
  `toolchain/overview`, as RFC-0012 renamed it. `charter` keeps the charter's own wording.
- **`status`**: checked at language `main` `be88017`; new rows for programs, numbers, control
  flow, errors, `mz run`, the language harness and the performance suite. "Landing in the next
  release" and "In progress toward M1" are replaced by "Released to `main` on 8 October 2026",
  which lists what the release carried and says no pull request toward M1 is open. The
  performance suite is stated as what it is: CI gates output agreement only, no timing is
  committed, and the one recorded run is not a result.
- **`tracker`** mirrors `LANGUAGE-TRACKER.md` as released at `be88017`: C1, C2, C9 and C10 move
  from ❌ to 🟡, C6 and P5 to 📝, P10 to 🟡, and H1 and H2 use the new name. The file has not yet
  marked C1–C5, C9 or C10 ✅, although each row says it turns ✅ on reaching `main`, so the page
  keeps them 🟡 and says so. The benchmark table gains the performance-suite row.
- **`rfcs`**: RFC-0013 gets its own section, and the "On `staging`" section is gone. The
  RFC-0013 and `design/LANGUAGE-SURVEY.md` links move from `blob/staging` to `blob/main`.
  RFC-0012's section describes the amendment and the first slice.
- **`index`, `roadmap`, `syntax`, `benchmark`, `roots/overview`, `toolchain/overview`**: a
  program lowers to Rust as well as a service; the M1 waves that landed are marked on `main`;
  the honest status is unchanged: the kill criterion has not been run, and nothing here is a
  measured result.
- **`AGENTS.md`**: the `mz run` trap is retired now that it is on `main`, and two rules are
  added: regenerate the `MZ09xx` table from the definition, and say "the language harness".

### Changed — progress toward M1: what is shipped, what is on `staging` and what is in progress (2026-10-07)

The owner asked for the docs to say where the language is. Checked against language `main` at
`0653903` (`v0.4.0`), `staging` at `509bc2f` (`v0.4.6`) and the open pull requests, on
7 October 2026.

- **`status`: the facts move to `0653903`.** 437 tests in 19 suites (306 in the compiler crate),
  counted with `cargo test --workspace` on that commit, and 12,916 lines in `compiler/src`. A
  new row: blocks nest at most 64 deep, past which one `MZ0411`. The page says each release of
  the repository to `main` is tagged, and that the compiler is still not published.
- **Added to `status`: "Landing in the next release"**, what is on `staging` and not on `main`:
  RFC-0013 (a draft for review, mzizi#76) and its amendments (#81), the foundation slice (#80),
  the language survey, release notes from the changelog (#82) and `CLAUDE.md`. The slice is
  named, not documented: these docs document it once it is on `main`. **And "In progress toward
  M1"**, the open pull requests #83 (floats), #85 (the performance suite) and #84 (a pre-commit
  hook). No tracker mark changes. The page reports the timings that exist as they fell, from
  one 4-core virtual machine and not as results: an informal `fib(40)` on mzizi#69, and one run
  of #85's suite, in which Mzizi's lowered programs took 1.43× to 5.67× the time of Rust's
  default build and 0.97× to 1.45× the time of Rust with the same overflow checks.
- **Added to `roadmap`: "M1: the plan"**, from mzizi#69: the owner's decisions of 7 October 2026
  (one RFC per tier, a program runs by compiling to Rust, methods on records now and generics
  later, overflow checks kept in every build and removed only where the compiler proves them
  unnecessary, a performance suite against hand-written Rust, release notes from the changelog
  and a changelog entry in every pull request) and the four waves with their state. "What has
  to happen next" no longer lists the React arm's pins, which are done.
- **`rfcs`: RFC-0012 §8's prior-art survey**, and a new section, **"On `staging`, not yet on
  `main`"**, for RFC-0013 (a draft for review) and the language survey.
- **`compiler`: "Deep nesting is one diagnostic"** describes `MZ0411` and the robustness tests;
  the test counts move to `0653903`.
- **`tracker`** summarises `main` at `0653903` (no mark changed) and says which marks differ on
  `staging`. **`benchmark`** says its arms table is checked at `0653903` and that the
  performance suite is a separate thing, with one run's timings in its pull request only.
  **`index`** names M1 as the next step.
- **Accuracy fixes from review.** `roadmap`'s Wave 1 row says floats and the rest of C1 (C5) are
  an open pull request (#83), control flow (C4) and error results (C9) are being built with no
  pull request yet, and maps and collections (C7) and records with methods (C8) have not
  started. Its overflow quote ends in an ellipsis, because it is cut. `tracker` says which marks
  move on `staging`: C1, C2 and C10 from ❌ to 🟡, P10 from 📝 to 🟡, and C6, C9 and P5 to 📝.
  `status` links #75 and #77, and `rfcs` links the mzizi pull requests it names outside a card.
- **`AGENTS.md`**: `mz run` leaves the "designed, not built" list. It is built, with `program`,
  `fn` bodies and the `MZ09xx` codes, but only on language `staging`, and is documented as a
  command once it reaches `main`. It also says that the `blob/staging` links in `rfcs` and
  `status` move to `main` in the post-release docs pass.

### Changed — versions and features from the 5–7 October releases (2026-10-07)

A freshness update. The scheduled Freshness check (`node scripts/check-freshness.mjs`) reported
14 drifts. While they were being fixed, `@nyuchi/mzizi-cli` 0.7.0 reached npm and the language
released to `main` (`9a88e1d`).

- **Mzizi Roots (`roots/overview`): the ten crates are at `0.3.0`, not `0.1.0`.** `0.2.0` and
  `0.3.0` were published on 7 October 2026 by registry v4.6.0 and v4.7.0; v4.8.0 left them at
  `0.3.0`. `cargo add` takes the newest release, and the page gives the `"0.3"` requirement the
  crate READMEs use. The crate table follows each crate's own description: `mzizi-ui` now holds
  alert, skeleton, status badge and a safe Markdown renderer, and `mzizi-shell` names deep links
  and lifecycle. The MCP server's component order now reads Rust, Astro, React.
- **Added: "The Markdown renderer" on `roots/overview`.** `MarkdownRenderer` (from `mzizi-ui`
  `0.2.0`) parses Markdown into a typed tree and renders elements, with no HTML string. Raw HTML
  is text and links pass an allow-list; from `0.3.0` a web address needs a host and no
  credentials. Rich text is read without a DOM, and the React, Astro and Rust builds share
  `contracts/ui/markdown-renderer` 1.1.0. The example, compiled against `mzizi-roots` 0.3,
  imports `mzizi_roots::ui` and `dioxus::prelude`. A warning says that `mcp.mzizi.dev`, pinned
  before the rebuild, still serves the old React build (an HTML string through
  `dangerouslySetInnerHTML`), and that `api.mzizi.dev` serves the safe one.
- **The MCP server (`toolchain/mcp`) is at `0.13.0`, not `0.11.2`**, on npm, on `mcp.mzizi.dev`
  and in the MCP Registry. Added: `0.12.0`'s Astro build (5 October 2026), with the `astro`
  block in `mzizi_get_component` between `rust` and `react`, the `astro` filter, `withAstro`
  and `astroFile`. Also added: `0.13.0`'s `category` on `mzizi_get_skills` (6 October). The
  anonymous access check is re-dated to 7 October 2026 here, on `toolchain/overview` and in
  `AGENTS.md`.
- **The skills (`toolchain/skills`, `toolchain/overview`) are at `0.11.0`, not `0.8.5`: seven
  skills in four categories.** `0.9.0` (5 October) added `digital-hygiene`, `0.10.0`
  (6 October) added `progress-report` and the categories, and `0.11.0` (6 October) is the
  latest. Added: the category table and how to load the `dev` skills. npm and the MCP server
  serve `0.11.0`; the API and the plugin still serve `0.8.5`.
- **The CLI (`toolchain/cli`) is at `0.7.0`, not `0.6.3`** (7 October): `--target astro`, and
  the seven skills through `@nyuchi/mzizi-skills` `^0.11.0`.
- **The registry's component count is 656 on every page that states it**, from `/v1/ui` on
  7 October 2026, where pages said 577 or 655: `registry/overview` (its type table now includes
  `registry:item`, the two Mzizi mark files), `ecosystem`, `benchmark` and `ir`.
  `check-freshness.mjs` now fails when one of them differs from `/v1/ui`'s `meta.total`.
- **The language pages are re-checked at language `main` `9a88e1d`** (was `6da2170`): status,
  the compiler page, IR, the benchmark, What still has to be built, and the pilot results.
  `cargo test --workspace` gives 428 tests in 18 suites, 297 in the compiler crate (was 425 and
  294). `compiler/src` is 12,706 lines (was 12,644). `compiler/tests/ir_measured.rs`, both
  `mz contract` tallies, `mz build`'s 18 generated tests, the command set, the tracker marks and
  the charter are unchanged.
  - **Added: `MZ0410`** to the compiler page's codes: `match` in a view is an error that asks
    for one `when … is x` block per variant. `syntax` notes that the RFC's `match` row is design,
    and that the parser has none.
  - **The React arm's pins are no longer provisional** (`benchmark`, `pilots`, `rfcs`). They
    come from the registry's lockfile at `3afeb752`.
  - The line count is now counted in the language's source by `check-freshness.mjs`, not read
    from its README, which still said 12,644.
- `AGENTS.md`'s list of facts moves to the same versions and dates.

### Added — `CLAUDE.md` for Claude Code (2026-10-07)

- **`CLAUDE.md` gives Claude Code its repository guide.** It imports `AGENTS.md` rather than repeating it, and adds the staging-to-main branch and release flow, the local changelog-gate commands, which check to run for which change, and how `docs.json`, `style.css` and the scripts depend on each other. Docs only: no page, navigation or CI changes.

### Added — `AGENTS.md` loads the Mzizi dev skills (2026-10-06)

- **`AGENTS.md` gains "Dev skills, progress reports and the merge gate"**, the canonical rule block from nyuchi/.github#87, after "Track big work in GitHub issues": load the Mzizi dev skills (`digital-hygiene` and `progress-report`), clone only into a directory unique to the agent, run dev work on a 10-minute progress-report loop whose ticks never publish, release, merge or deploy without the owner's approval, and merge only through the merge gate. Docs only: no behaviour changes, and CI is unchanged.

### Added — the Discover detail pattern, the Astro target and Open in Mukoko (2026-10-05)

- **Added: `patterns/discover-detail`.** The page for one item reached from a Discover page uses five parts (DetailHero, DiscoverBreadcrumb, MetaList, DetailActions, RelatedRail), each with a contract, an `.astro` and a `.tsx` (mzizi-registry#429). The page also covers the canonical Open in Mukoko link, `https://mukoko.com/open/<service>/<id>`.
- **Changed: `toolchain/cli`**: `--target astro`, inferred in Astro projects.
- **Changed: `registry/consuming`** gains "The Astro build": `mzizi add --target astro`, `/v1/astro/{name}`, and `@bundu/ui` built from the registry.
- **Changed: `registry/contracts`.** Every format is tested in the registry (the Astro and React runners), every contract has an `.astro` and a `.tsx`, and `identity` gains `contract`.
- **Changed: `patterns/discover-standard`.** The Next.js apps adopt the standard through the registry's React build. "Open in Mukoko" is the canonical link (`OpenInApp` 1.1.0).

### Changed — the language pages are re-checked at language main `6da2170` (2026-10-04)

A freshness update (#38). The language's six commits since `62a0f32` (`dd9bc85`,
`d8e65e8`, `03975c6`, `8e9d317`, `57b4b50`, `6da2170`) change its docs, its CI
and its security contact. None touches `compiler/`, the tests, `primitives/`,
`examples/`, `benchmarks/` code, `LANGUAGE-TRACKER.md` or `CHARTER.md`.

- **Every "checked at" and "measured at" marker moves from `62a0f32` to
  `6da2170`**, on Status (the checked commit, now 4 October 2026, and the IR
  table), the compiler page (the test count), IR (the measurements), the
  benchmark (the arms), What still has to be built and the pilot results (the
  readiness fixes). Each was re-checked at `6da2170`, not just carried over:
  `cargo test --workspace` gives 425 tests in 18 suites, 294 in the compiler
  crate; `compiler/src` is 12,644 lines; `compiler/tests/ir_measured.rs` gives
  242 shared nodes against 248 isolated and a worst outline of 38%
  (`spinner.mz`); `mz contract` gives 29 clauses over the nine primitives and
  22 over `examples/registry.mz`, tested over 61 requests; `mz build` writes the
  documented package with 18 generated tests; and the binary dispatches the
  same commands. The tracker marks, the charter version (v0.4), the RFC list
  and the diagnostic codes are unchanged.
- **`/ecosystem`, "Reporting a security problem":** says the language
  repository asks for GitHub private reporting first, with
  `security@nyuchi.com` as the address when that is unavailable, as its
  `SECURITY.md` now does (language `03975c6`).
- No other page changes. The language now describes `mz build` the way these
  pages already did (`dd9bc85`). The "corpus" wording on IR, Status,
  Primitives and Syntax stays, because RFC-0001, RFC-0003 and the `.mz` doc
  comments still use it. The language's other changes (its lint now runs from
  the org workflow, big work is tracked in issues, `nhimbe` leaves its wordmark
  list, and its README and `AGENTS.md` link the published design system) state
  nothing these pages say differently.

### Added — the published design system is linked (2026-10-04)

- **Foundations links the Design System artifact.** `foundations/overview.mdx`
  says the design system is also published on claude.ai as the
  [Design System artifact](https://claude.ai/artifact/G8CCtAbZ8w717uQ3R5itCc),
  built from the `design-system/` folder in `mzizi-dev/mzizi-registry`
  (arriving with mzizi-registry#418), which is the copy to change. `AGENTS.md`
  says the same for contributors.

### Changed — `@bundu/ui` 0.3.0 carries the Dashboard Standard (2026-10-04)

- **Dashboard Standard: `@bundu/ui` 0.3.0, not 0.4.x.** Owner decision,
  2026-10-04: unpublished versions are reset to the org versioning policy, so
  the next `@bundu/ui` release is 0.3.0 (one minor above 0.2.0 on npm) and
  carries the standard, including AppShell's `accent`. The page now says 0.3.0
  where it said 0.4.0, 0.4.1 or 0.4.x.

### Added — the Mzizi Discover Standard (2026-10-04)

- **`patterns/discover-standard`**: one design for every public discover and browse page in the Mukoko family (circles, news, events, weather, the super-app on the web). The anatomy, the one `DiscoverCard` with its four variants, shared behaviour (URLs, cursor paging, no client JavaScript or inline styles, "Open in Mukoko" as an https link, SEO), server-filled shells, density, brand and accessibility, the eleven contracts, how to adopt, and the upstream-first rule. Screenshots from circles.mukoko.com. Tracking: mzizi-dev/mzizi-registry#413.
- **`registry/contracts`** names the second contract family, `discover/`.

### Changed — Mukoko Events replaces nhimbe (2026-10-04)

- The owner's decision of 4 October 2026 retires the _nhimbe_ brand. The events platform is Mukoko Events at events.mukoko.com, and its mineral stays malachite. Canon's ecosystem row is now `events`, and `nhimbe` is kept as a deprecated alias (mukoko-dev/nhimbe#155).
- **`patterns/dashboard-standard`**: the overlay table names `brand-events.css` and says that `brand-nhimbe.css` is a deprecated alias of it. The lingo, bushtrade, campfire and events overlays are no longer marked "proposed", because they shipped in packages-npm#24.
- **`foundations/tokens`**: the brand-mineral table's `nhimbe` row is now `events`, with a note on the alias. **`foundations/typography`** drops Nhimbe from the wordmark examples.

### Added — component contracts, the reference (2026-10-04)

- **New page, `registry/contracts`** (Components → The registry → Contracts): the machine-readable, versioned contracts that the Dashboard Standard's 31 `@bundu/ui` app components carry in `mzizi-dev/mzizi-registry` `contracts/` (mzizi-registry#406). It links the schema, `index.json`, the README and every `app/` contract by node, and walks through each field with part of the Button contract as an example. It covers the versioning rule (major, minor, patch), the clause subset and the rule that an unevaluable clause fails, how the block relates to the Roots crates' `CONTRACT` and to `mz contract`, and the no-JS, density and theming requirements. It also says how each implementation is checked, which primitives have React and Rust siblings, the four recorded gaps, and how to add or change a contract.
- **`patterns/dashboard-standard`** (Contracts) and **`registry/overview`** link to the new page.

### Added — the Mzizi Dashboard Standard (2026-10-04)

- **New page, `patterns/dashboard-standard`** (Components → Patterns → Dashboard Standard): the owner's decision of 4 October 2026 that the Nyuchi console shell is the one dashboard design for the whole Bundu ecosystem, with each brand's mineral as an overlay. It covers the anatomy (sidebar groups, top bar, page header, toolbar, stat tiles, content cards, empty states, footer) mapped to the 31 `@bundu/ui` app components, density for fine and coarse pointers, the brand overlay rules and the ecosystem minerals, the accessibility baseline, the no-JavaScript behaviour, the component contracts (format, how each implementation is tested, and which have no React or Rust build), and how to adopt it. Five console screenshots are the reference, in `images/dashboard-standard/`. Tracking: mzizi-dev/mzizi-registry#404.

### Changed — the MCP server carries the registry API handlers it runs (2026-10-03)

- **`toolchain/mcp.mdx`, "Where its data comes from":** `mzizi-mcp` still generates its data by running the registry's API handlers at build time, but the registry no longer has them (it removed its Next.js app, `app/api/v1/**` included, on 2026-10-02). The page now says `mzizi-mcp` keeps the eleven handlers it calls in `mzizi-mcp/scripts/registry-handlers/`, ported unchanged from registry `270af9f` (agent-tools #172). They are build-time only, they read the pinned registry checkout through its own `lib/` modules, and any npm import they make throws if used, so a handler that reaches for a database fails the build. The pin paragraph no longer says the bot waits for its token: it runs on `RELEASE_BUMP_TOKEN` and opened agent-tools #169 on 2026-10-02.
- **`scripts/check-freshness.mjs`:** its warning for a gateway pin behind registry `main` no longer says the bot waits for a `PIN_BUMP_TOKEN`.

### Changed — one security contact: `security@nyuchi.com` (2026-10-03)

- **Security reports for everything Mzizi go to `security@nyuchi.com`** (owner, 3 October
  2026). The "Reporting a security problem" table on `/ecosystem` becomes one sentence, the
  footer's security link and the `/.well-known/security.txt` contact on
  `/platform/api-gateway` name it, and `security@bundu.org` is no longer used.

### Changed — the registry has no app any more (2026-10-02)

mzizi-registry removed its Next.js app, its `/api/*` handlers and its OpenNext deployment on 2026-10-02 (mzizi-registry #389 and #391). These pages stop describing them.

- **`platform/api-gateway.mdx`:** the retired-proxy note says the registry's own API handlers are gone too. An unexplained parity difference now means the registry changed a file the gateway reads, not "a route handler". **"Rollback, in brief"** no longer moves `api.mzizi.dev` back to the registry's Worker, which is being deleted: it reverts in a pull request, or rolls the gateway Worker back to its previous deployment.
- **`ecosystem.mdx`:** the mzizi-registry card no longer says its Worker serves the per-component portal pages on a `workers.dev` address. Those pages are on the site, at `mzizi.dev/components/<name>`.
- **`registry/components.mdx`:** `mzizi.dev/components/<name>` is the component's page on the site. It no longer redirects to a registry portal page.
- **`registry/contributing.mdx`:** steps 4 and 5 used `pnpm registry:build`, `public/r/` and `pnpm dev` with `localhost:3000/api/v1`. None of those exist now. The steps now run the generators and `pnpm build` (every generator, with CI failing on a diff), then `pnpm registry:validate` and `pnpm registry:verify`. They say the API serves the component once the API's pin moves to it. The checklist follows.
- **`registry/schema.mdx`:** "Static build output" (`public/r/*.json`) is now "No static build output". Each item is served by `api.mzizi.dev/v1/ui/<name>`.
- **`platform/api-gateway.mdx`, "How the pin moves":** the pin bot reads `RELEASE_BUMP_TOKEN` (renamed from `PIN_BUMP_TOKEN` on 2026-09-30) and is live: it opened mzizi-api-gateway#29 and agent-tools#169 on 2026-10-02. It merges its own pull request only when the token also has Checks and Commit statuses read access; otherwise the pull request waits for a person. The page used to say the bot did nothing until a `PIN_BUMP_TOKEN` was added.
- **`patterns/architecture.mdx`, `patterns/lazy-loading.mdx`:** the design portal's live demos went with the registry's app, and no live demo replaces them.

### Changed — lint runs once, from the org-required workflow (2026-10-03)

- **Removed `.github/workflows/lint.yml`.** The `mzizi-dev` org ruleset now runs the shared lint on every pull request through `mzizi-dev/.github`'s `org-lint.yml`, publishing the same five `lint / …` checks, so the repo's own caller only ran lint a second time.

### Changed — the skills page describes `@nyuchi/mzizi-skills` 0.8.5

`toolchain/skills.mdx` now matches the 0.8.5 bundle (agent-tools#166), which
follows language main `62a0f32`:

- **The version is `0.8.5`** (was `0.8.4`). "Getting the skills" now says all
  four copies (npm, the MCP server, the API and the plugin) served `0.8.5` on
  30 September 2026, where it said the API still served `0.8.2`.
- **`mzizi-language`** is described as the skill that points agents at
  `LANGUAGE-TRACKER.md` before any capability claim. It covers the backend
  `service` syntax (routes, handlers with `when`, `header` and `respond`, and
  `example` and `ensure` contracts; RFC-0011), `mz contract` running a
  service in process, and `mz build`, which lowers a service to a local
  Rust + axum package. It gives the harness as designed in RFC-0012, a draft,
  and lists exactly what is not built yet.
- **`mzizi-backend`** is described as covering the language's `service`
  slice, which runs in process and lowers to a local axum package, with no
  Workers target and nothing deployed.

### Changed — the docs match language main `62a0f32`

A freshness update. Every capability claim now comes from
`LANGUAGE-TRACKER.md` in `mzizi-dev/mzizi`, the language's one tracker of what
it still needs. The facts that moved, and where:

- **Added: What still has to be built (`/tracker`)**, in "Start here" after
  Status. It summarises `LANGUAGE-TRACKER.md`: where Mzizi stands, Mzizi's
  column against Python, Go, C++, TypeScript and Rust, every tier row with its
  mark, what each step unlocks for the benchmark, and milestones M1 (a language
  that computes) and M2 (a working programming language), neither reached. The
  overview, Status, the roadmap and the ecosystem map link it, and the
  overview, Status and the new page say plainly that Mzizi has no expressions,
  bindings, callable functions, loops, error handling, modules or standard
  library yet.
- **Changed: what lowers.** "Nothing lowers to Rust" is replaced everywhere
  (overview, Status, the compiler, syntax, Mzizi Roots) with the narrower
  truth: `mz build <service.mz> --out <dir>` lowers a `service` to a local
  Rust + axum package, which CI compiles, tests and serves. No component
  lowers, and there are no Workers, Containers or WebAssembly targets.
- **Added: `mz build` and services on the compiler page.** A new "`mz build`:
  lower a service" section with real output, `mz build` in the command table,
  and `mz contract` running a service in process (22 clauses, `ensure` tested
  over 61 generated requests: tested, not proven). The commands are check, fix,
  contract, outline and build, plus hash and ir (was "six commands").
- **Added: RFC-0011 (handlers) and RFC-0012 (the harness)** to the RFC index,
  with what each settles, what is built and what each leaves open. RFC-0009's
  and RFC-0010's entries say what has been built since their status lines were
  written. The harness's design is cited as RFC-0012 (was "its RFC is being
  written").
- **Changed: charter v0.4.** The charter page summarises v0.4, "Mzizi: a
  general-purpose programming language", with its tagline as the goal Phase 0
  tests, its five changes, the five design goals (adding "Everything has a
  contract"), the harness as the core of the language, and Phase 0 by v0.4's
  title. It no longer says the charter calls Mzizi a framework. Every page
  cites charter v0.4, and no page names v0.3.
- **Changed: the benchmark arms** on the benchmark page, the overview and the
  roadmap follow `benchmarks/arms/`: React exists and has never run (was "new,
  not built"); `mzizi-be` exists with the probe crate `mzprobe` and task B1 and
  has never run (was "blocked"); the Hono, FastAPI, Go, C++ and axum arms are
  "not added yet" (was "new, not built"). What the kill-criterion run waits on
  follows `benchmarks/READINESS.md` on the pilots page and the roadmap.
- **Figures:** 425 tests in 18 suites, 294 of them in the compiler crate (was
  308, 14 and 213), and 12,644 lines in `compiler/src` (was 7,454), at
  `62a0f32` (was `e9e9233`). The IR measurements were re-run at `62a0f32` and
  are unchanged.
- **Freshness check:** `check-freshness.mjs` now also reads the charter's
  version and title, every tracker row's mark (against `/tracker`), the
  `benchmarks/arms/` listing (against the benchmark page's arms table) and the
  compiler's line count, from a shallow clone of language `main`, and fails
  when a page drifts, including when a row the pages call missing turns ✅.

### Changed — Mzizi is documented as a programming language, and Phase 0 by its goal

The owner's positioning (2026-09-30): Mzizi is a programming language, Rust is
its platform the way JavaScript is TypeScript's, and its goal is to be used
instead of TypeScript, Python and C++. The harness is the core of Mzizi, the
layer an agent reads and works through, and is designed, not built. The
toolchain and the components are built to support the language and are not
the language. Phase 0 has one goal: to build Mzizi as a programming language,
measured against the best existing language for each kind of task. Every one
of these is stated as a goal or a design, never a result.

- **Overview (`/`):** the title is now the owner's headline, "Mzizi: a
  general-purpose programming language", with the subline "Built to make Rust
  better, the way TypeScript makes JavaScript better" and one line on how (no
  borrows, lifetimes or ownership in the language you write, with the harness
  at the core), stated as the goal Phase 0 measures (was "A language designed
  to be written by machines that are not very good at writing"), and the description no
  longer defines the language as "a research language and compiler in Rust". It opens with the Rust-as-platform framing,
  a "what is which" list (the language; the harness at its core, the layer an
  agent reads and works through, designed and not built; the toolchain; the
  components), and a new "Phase 0's goal" section: to build Mzizi as a
  programming language, measured against the best existing language for each
  kind of task, with the two gating families and their languages. The charter's
  "a Rust framework" quote is replaced by the charter's argument in the
  owner's terms. Fixed: "Today it compares Mzizi with Dioxus and Leptos"
  (only Dioxus has run); "Not a web-framework target … Astro is one thin,
  optional surface" (charter v0.3 makes Astro with Roots one of two frontend
  paths); "Mzizi owns and operates the framework".
- **Status:** a new "Phase 0's goal" section says what Phase 0 is for, that
  nothing has been measured against it, and that the pilots were tests inside
  it. The front-end table says the compiler implements the language, and adds
  the harness, the core of Mzizi, as designed and not built (only
  `mz check --agent` exists). The overview and the toolchain overview say the
  harness lives in `mzizi-dev/mzizi` and the agent-tools packages are its
  clients.
- **The benchmark:** leads with the goal, adds the task families and a table
  of every RFC-0009 arm with its state (exists, never run, new, blocked), and
  no longer describes Phase 0 as "N equivalent components in Mzizi and raw
  Dioxus and Leptos". The components supply the UI tasks as one of their jobs;
  a defect covers HTTP probes as well as UI facts; the repository has two
  examples, not one.
- **The toolchain overview and the compiler page:** the toolchain is not the
  language; `mz` is the compiler that implements it; the toolchain is meant
  to attach to the harness at the language's core (the language as an agent
  sees it, the agent protocol and the plugin host), which is not the Phase 0
  benchmark harness. Fixed: "the rest serve the language's corpus: the
  component registry the benchmark is scored against".
- **Mzizi Roots, the registry overview, the ecosystem page and the
  primitives:** the components are built to support the language (its UI
  layer and component model), not "the benchmark corpus".
- **The charter page:** a note says the charter's own wording still calls
  Mzizi a framework and that an update is being routed; Phase 0's step leads
  with the v0.3 goal and labels the v0.1 wording as the original.
- **Syntax:** "Mzizi lowers to Rust" is now "is designed to lower to Rust
  (nothing lowers yet)". The pilots page, the roadmap and the console page
  follow the same framing.

### Fixed

- The skills page says `@nyuchi/mzizi-skills` 0.8.4, which npm and the MCP
  server serve; `api.mzizi.dev/v1/skills` still serves 0.8.2 until its next
  registry pin (was "0.8.1" everywhere).

### Added

- `CHANGELOG.md`, backfilled from every merged pull request since the
  repository began.
- The `changelog / entry required` check (`.github/workflows/changelog.yml`,
  `scripts/changelog-gate.sh`), which fails a pull request that changes a
  non-exempt file without adding to this file. `scripts/changelog-gate.test.sh`
  tests the gate, and the check runs it first.

### Changed

- **The hematite accent now cites canon's `--heritage-hematite-text`** (mzizi-registry #385)
  instead of a value the docs derived themselves. The colours do not change: `#4A616B` in
  light mode (Lc 75.1 on `#F3F3F1`) and `#C9D2D7` in dark mode (Lc -78.1 on `#0E0D0C`).
  `scripts/check-contrast.mjs` and the `style.css` record name the canon token as the
  source.
- **The docs now wear mzizi.dev's theme** (owner decision, 2026-09-30): `@bundu/ui` 0.2.0
  with its `brand-mzizi` overlay. The accent is hematite, Mzizi's brand mineral, in place of
  cobalt: `#4A616B` in light mode and `#C9D2D7` in dark mode (was `#0047AB` / `#B3E5FC`).
  Both are the accessible forms, because raw hematite misses APCA Lc 75 as link text:
  `#C9D2D7` is canon's `--heritage-hematite-aa` (Lc -78.1), and `#4A616B` is `#546E7A` walked
  toward black with canon's own method (Lc 75.1), since canon has no light hematite that
  clears the bar on `base`. The page background is the package's `--background`, `#F3F3F1` /
  `#0E0D0C` (was `#F3F2EE` / `#1B1A17`), with no grid decoration. `style.css` rebuilds the
  gray ramp from `@bundu/ui`'s `--background`, `--surface`, `--border`, `--muted-foreground`
  and `--foreground`, and sets code in JetBrains Mono as mzizi.dev does.
  `scripts/check-contrast.mjs` now also fails when a `docs.json` colour drifts from those
  recorded sources.
- **`toolchain/mcp`** says `@nyuchi/mzizi-mcp` 0.11.2 (was 0.11.1), as npm, the live
  server's `initialize` and the MCP Registry's latest entry all report. 0.11.2 moves the
  server's registry pin to `e1c1c89`, the commit `api.mzizi.dev` serves, so the MCP tools now
  answer with Mzizi's hematite brand record and default `--primary`; the page gives that pin
  as a dated example only.
- **`toolchain/skills`** documents `@nyuchi/mzizi-skills` 0.8.1 and its five skills
  (`mzizi-language`, `mzizi-roots`, `mzizi-design`, `mzizi-backend`, `discoverability`), with
  what each covers. It was 0.7.0 with nine skills. **Breaking for readers of the old list:**
  a new "Renamed and removed skills" section maps each retired name (`scaffold-component`,
  `simplify`, `ecosystem-app-setup`, `nyuchi-design`, `cloudflare-worker-rust`,
  `mcp-server-cloudflare`, `mukoko-design`) to where its content went; there are no aliases.
- **`toolchain/skills`** gives four ways to get the skills: npm (`npm install -D` then
  `npx skills experimental_sync`, replacing `npx skills add @nyuchi/mzizi-skills`, which does
  not work), `mzizi_get_skills` on the MCP server, `GET /v1/skills`, and the public Claude
  Code plugin (`/plugin marketplace add mzizi-dev/mzizi-registry`, then
  `/plugin install mzizi@mzizi`), which ships the five skills and the Mzizi MCP from the
  registry's `plugin/` directory. The retired private `mzizi-tools` marketplace gets uninstall
  steps. The "API lags at 0.5.1" note is gone: all four served 0.8.1 on 30 September 2026.
- **`toolchain/cli`** says `@nyuchi/mzizi-cli` 0.6.3 (was 0.6.1), with what changed: 0.6.2
  sends `support@bundu.org` in its crates.io `User-Agent` instead of a person's address, and
  0.6.3 depends on skills `^0.8.0`. The "use 0.6.1 or later" warning stays.
- **`toolchain/mcp`** says `@nyuchi/mzizi-mcp` 0.11.1 (was 0.11.0) on npm, the live server
  and the MCP Registry, and gains a "The skills" section: from 0.11.1 each skill's `source`
  is `mzizi-dev/agent-tools/mzizi-skills/skills/<name>`. It no longer says the MCP server's
  registry pin is the same commit as `api.mzizi.dev`'s; it says to compare the two, which can
  differ while one moves.
- **`toolchain/overview`** lists five skills, not nine.
- **`foundations/tokens`** gains a "Brand minerals" section: Mzizi's brand mineral is
  hematite (a heritage tone, `#546E7A` light and `#90A4AE` dark), as `/v1/brand` lists it,
  and the registry's `mzizi-tokens-globals.css` resolves `--primary` per `data-brand`, with
  Mzizi's hematite as the default (it was gold). The note that said "tanzanite is
  `--primary`" now says `--primary` is never cobalt and depends on the brand; tanzanite is
  the value `/v1/brand` publishes.
- **`AGENTS.md`** lists the five skills, the public plugin, Mzizi's hematite and CLI 0.6.3
  among the facts that inherited prose gets wrong.

## [2026-09-30]

### Changed

- **`platform/api-gateway`** no longer quotes a registry pin as current. It says
  how to read the pin from the `X-Mzizi-Source` header, gives `9b86e034ffd8` as
  a dated example, and describes the pin-bump bot (hourly `bot/registry-pin`
  pull request, strict parity, rebase merge only when every check is green).
  (#16)
- **`toolchain/mcp`** documents mzizi-mcp 0.11.0 and a new "Components, Rust
  first" section: `mzizi_get_component` returns `lead`, `note`, `rust` and
  `react` (the React body moved from `component` to `react`), and
  `mzizi_list_components` takes a `rust` filter. (#16)
- **Contact:** `support@bundu.org` is on the ecosystem page, in a new footer
  column beside the security address, and in the README and AGENTS.md. (#16)
- The Roots and API pages follow the gateway to registry `9b86e03`:
  `/v1/rs/{name}` serves the twelve first-batch brand components and names
  each component's own crate (`mzizi-brand`, `mzizi-shell`, ...) with a `git`
  field; `toolchain/cli` says `mzizi add` records that crate; the MCP pin is
  `9b86e03`. (#15)
- **The language pages move to mzizi-dev/mzizi `e9e9233`:** 308 tests in 14
  suites, charter v0.3, RFC-0009 and RFC-0010 in the RFC index, `mz fix` and
  the diagnostic codes added after pilot 2 on the compiler page, and the
  pilots page's pre-kill checklist rebuilt from `READINESS.md`, with what still
  remains before the kill-criterion run. (#14)
- **Mzizi Roots:** the RFC is merged and linked, all ten crates are on
  crates.io at 0.1.0 (`cargo add mzizi-roots`), and the first batch of twelve
  brand components is described. The toolchain pages give mzizi-cli 0.6.1
  with `mzizi add`, mzizi-mcp 0.10.1 as `io.github.mzizi-dev/mzizi-mcp`,
  mzizi-skills 0.7.0, and the MCP free tier as live. (#14)

### Added

- A scheduled, non-required freshness check (`scripts/check-freshness.mjs`)
  that compares stated versions, test counts and pins with their live sources,
  and the owner's freshness rule in AGENTS.md and the README. (#14, #15, #16)

## [2026-09-29]

### Added

- **New pages:** `pilots` (both 2026-09-27 pilots as they fell: no advantage
  shown, and the 7B arm did worse in Mzizi), `roadmap` (the owner's direction,
  stated as direction), `toolchain/overview`, `toolchain/mcp`, `toolchain/cli`,
  `toolchain/skills`, `platform/api-gateway`, `platform/data` and
  `roots/overview`. (#13)

### Changed

- **The docs lead with the language.** The language pages describe
  mzizi-dev/mzizi at `a9c928d` (269 tests in 12 suites, `mz contract`
  evaluating 29 clauses, five `mz` commands), and `docs.json` has four tabs in
  order: Language, Toolchain, Components, Platform. `tooling` and
  `registry/mcp` are replaced by the `toolchain/*` pages, with redirects from
  the old paths. (#13)
- **Components are Rust first:** section notes present Mzizi Roots first and
  the TSX components as the React build; every install and API URL moves from
  `mzizi.dev/api/v1` to `api.mzizi.dev/v1`; `nyuchi-*` components use their
  `mzizi-*` names; the registry pages drop the database. (#13)
- The overclaiming check also blocks "faster/better/cheaper than Dioxus or
  Leptos", "Mzizi is faster/better" and "the pilot showed an advantage". (#13)

## [2026-09-27]

### Changed

- The charter page summarises `CHARTER.md` v0.2, which names Mzizi as owner:
  its layer table, phasing and non-goals. (#12)
- Mzizi, not the Bundu Foundation, is named as owner of the framework, the
  registry and the docs, and as operator of the design system and registry;
  the console stays Nyuchi's. There is one ecosystem, the Bundu ecosystem.
  "Bundu conventions" becomes "Mzizi conventions". (#10, #11)
- The README says docs.mzizi.dev is live and is the one home of Mzizi's
  documentation; procedural detail moves from the README to AGENTS.md. (#9)

## [2026-09-26]

### Changed

- The ecosystem, tooling and console pages match the repositories that day:
  app.mzizi.dev and api.mzizi.dev resolve, the fundi CLI works without an
  Anthropic key (not yet published), and mzizi-skills is 0.6.0. (#8)

## [2026-09-11]

### Added

- **The Mintlify site** for the Mzizi language: nine pages sourced only from
  mzizi-dev/mzizi (the charter, the RFCs, the primitives and the compiler), a
  status page listing what exists against what is designed, and CI (strict
  `mint validate`, broken links, an APCA 3.0 brand-contrast gate, image alt
  text, an overclaiming grep and a gitleaks scan). (#1)
- **The architecture, registry and tooling docs**, ported from bundu-docs and
  nyuchi-docs and corrected on the way in: the DNA double helix (eight nodes,
  six strands, four rungs) replaces the retired axis model, the registry is
  file-based, and the two MCP surfaces are one. (#2)
- **The foundations and content-style docs**, corrected against the live brand
  API: seven minerals, not five; only `--status-*` status tokens; APCA
  contrast thresholds. (#3)
- **The patterns, blocks and charts docs**, with the `[mzizi]` log prefix,
  `LazySection`'s real props and live component names. (#4)
- The org lint gate and its config files, later brought in line with the
  current org canon. (#5, #7)

### Changed

- The README said up front that the site was not yet live, and counted the
  content debt still to fix. (#6)

## [2026-08-24]

### Added

- The repository: a README and the Apache-2.0 licence.
