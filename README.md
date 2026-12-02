<h1 align="center">Tavern Index</h1>

<p align="center">
  <strong>An on-chain index of Gno.land projects.</strong><br/>
  One name, one entry: project names are unique here, so what you find is what exists.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Gno-v1.8.0-3b7a57" alt="Gno v1.8.0"/>
  <img src="https://img.shields.io/badge/Network-gno.land%20%C2%B7%20Onyx%20testnet-5b6abf" alt="Network: gno.land Onyx testnet"/>
  <img src="https://img.shields.io/badge/Tests-5%20passing-2ea44f" alt="Tests: 5 passing"/>
  <img src="https://img.shields.io/badge/License-GPL--3.0-lightgrey" alt="License: GPL-3.0"/>
</p>

<p align="center">
  <a href="https://dorahacks.io/hackathon/gnome-tavern/detail">Gnome Tavern Hackathon</a>
  &nbsp;·&nbsp; Built on <a href="https://gno.land">gno.land</a>
  &nbsp;·&nbsp; <a href="https://onyx.testnets.gno.land/r/g18q6nf3jtyhdruht64pwxvdx2m8tcjst5dsfrvk/tavernindex">Live on the Onyx testnet</a>
</p>

---

## The problem

Nobody can see who is building what on gno.land.

The Gnome Tavern field alone has more than 160 submitted builds. Reading
through all of them shows the cost of having no shared index: roughly 48 are
bounty or escrow boards, the same idea rebuilt again and again, and a single
project name ("TavernBoard") was claimed by about ten different teams. Judges
cannot find the original work, builders duplicate each other, and good
projects stay invisible.

## The solution

**Tavern Index** is a single Gno realm that keeps the list on-chain, where it
cannot be edited away or quietly duplicated:

- **Register a project** — name, category, one-line description, link.
- **Names are unique, enforced by the realm itself.** Registration with a
  name that is already taken (in any letter case) is rejected on-chain. The
  duplication problem this hackathon made visible cannot happen inside the
  index.
- **Recommend a project** — any address may recommend a project once.
  Category pages sort by recommendations, so good projects rise on their own.
- **Browse** — home, category and project pages are rendered by the realm
  itself through gnoweb. There is no separate website, server or database.

No tokens, no payments, no escrow. The index is a public good: small,
finished, and useful from the first entry.

## Screenshots

The index running on a local development chain; the
[live testnet deployment](https://onyx.testnets.gno.land/r/g18q6nf3jtyhdruht64pwxvdx2m8tcjst5dsfrvk/tavernindex)
shows the same pages, seeded with the full set of hackathon builds:

| Home | Category | Project |
| --- | --- | --- |
| ![Home page](docs/home.png) | ![Category page](docs/category.png) | ![Project page](docs/project.png) |

## How it works

### Rules enforced on-chain

| Rule | Limit |
| --- | --- |
| Project name | 1–40 characters, unique (case-insensitive) |
| Description | 1–140 characters |
| Link | `http(s)` URL, at most 120 characters |
| Category | One of the 11 fixed categories below |
| Recommendations | One per address per project |

### Realm interface

| Function | Effect |
| --- | --- |
| `RegisterProject(name, category, description, link) int` | Adds a project and returns its ID; panics on any rule violation |
| `Recommend(id)` | Adds the caller's recommendation; panics on a repeat or an unknown ID |
| `ProjectCount() int` | Total registered projects |
| `CategoryCount(slug) int` | Projects in one category |
| `ProjectsInCategory(slug)` | Category projects, most recommended first |
| `LatestProjects(n)` | The newest registrations |

### Pages (Render routes)

| Route | Shows |
| --- | --- |
| `/r/<address>/tavernindex` | Category counts, total indexed, latest 10 additions |
| `/r/<address>/tavernindex:category/<slug>` | One category, sorted by recommendations |
| `/r/<address>/tavernindex:project/<id>` | One project, its link, author and recommendation count |

### Categories

Bounty & Escrow · Games · DeFi · Payments · Social · Dev Tools · Security ·
AI Agents · Savings · Education · Other

### Source layout

| File | Purpose |
| --- | --- |
| `types.gno` | The `Project` type and the fixed category list |
| `index.gno` | Registration, recommendations and read helpers |
| `render.gno` | The three gnoweb pages (mux router) |
| `tavernindex_test.gno` | Unit tests, including 11 edge-case rejections |
| `gnomod.toml` | Module definition |

## Run it locally

Requirements: the Gno toolchain (v1.8.0) and a checkout of the
[gno repository](https://github.com/gnolang/gno).

```sh
export PATH="$HOME/.gno/bin:$PATH"
export GNOROOT=/path/to/gno
```

Place this folder at `examples/gno.land/r/demo/tavernindex` inside the gno
checkout (the realm imports `gno.land/p/nt/*` packages, which resolve from
the local tree), then:

```sh
# Run the test suite (5 tests, all passing)
gno test ./examples/gno.land/r/demo/tavernindex

# Start a local chain with the realm and gnoweb
gnodev ./examples/gno.land/r/demo/tavernindex
```

Open `http://127.0.0.1:8888/r/demo/tavernindex` to browse the index.

## Deploy to testnet

1. Create a fresh key (`gnokey add <name>`) and fund it at the
   [Gno faucet](https://faucet.gno.land).
2. Set the module path in `gnomod.toml` to `gno.land/r/<your-g1-address>/tavernindex`
   and `BaseURL` in `render.gno` to `/r/<your-g1-address>/tavernindex`.
3. Publish the package (use the current RPC and chain ID from the
   [network list](https://docs.gno.land/resources/gnoland-networks); today
   the testnet is Onyx, chain ID `onyx-1`):

```sh
gnokey maketx addpkg \
  -pkgdir . \
  -pkgpath gno.land/r/<your-g1-address>/tavernindex \
  -gas-fee 1000000ugnot -gas-wanted 50000000 \
  -broadcast -remote https://rpc.onyx.testnets.gno.land:443 \
  -chainid onyx-1 <your-key-name>
```

The index is then live at
`https://latest.testnets.gno.land/r/<your-g1-address>/tavernindex`.

## Design decisions

- **Uniqueness is the feature.** A directory that allows duplicates is just
  another pile. Enforcement lives in the realm, not in a moderator's inbox.
- **Recommendations, not ratings.** One address, one recommendation: simple
  to reason about, hard to game quietly, and enough signal to sort a
  category.
- **No money anywhere.** No token, no fees, no escrow — nothing to audit,
  nothing to lose, nothing that turns a directory into a casino.
- **Fixed categories.** Free-form tags fragment a small index; eleven fixed
  categories keep every project findable.

## Roadmap

- Seed the index with every Gnome Tavern build, then keep it open as the
  standing directory for new gno.land projects.
- Search by name fragment, and a "recently recommended" view.
- Optional project transfer: let a registration move to a new owner address
  without losing its recommendations.

## License

GPL-3.0, following the licensing terms of the gno.land network.
