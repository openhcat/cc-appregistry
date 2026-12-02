# Official CoolCloud App Registry

The registry CoolCloud installs its apps from. One JSON file lists every app; each entry names the folder that holds `manifest.json`, the files an installer downloads, and optionally its own git repository.

> **CoolCloud AI is included.** The Assistant uses your own provider key, cites workspace sources and asks before changing a ticket, posting a comment or triggering a release. Developer apps cover delivery, quality, releases and service ownership from day one.
>
> **CoolCloud Enterprise** adds code review and release control, feature flags, engineering capacity, approvals, retention, customer operations and more. Enterprise apps stay visible here with an **ENTERPRISE ONLY** badge and no downloadable files.

> **Phase 1 is built.** Fifty Community apps across files, customers, media, personal and household operations, community groups, quality checks and self-hosting now ship with working records, KPI cards, status filters and detailed in-app playbooks. The remaining catalogue entries stay visible as planned.

- **Product homepage:** https://coolcloud.odoo.com/
- **Browse:** https://openhcat.github.io/cc-appregistry/
- **Registry file:** [`registry.json`](registry.json) — `https://raw.githubusercontent.com/openhcat/cc-appregistry/main/registry.json`
- **Publishing guide:** https://openhcat.github.io/cc-appregistry/publish.html
- **App developer terms:** https://openhcat.github.io/cc-appregistry/terms.html

```json
{
  "schema": "coolcloud.registry/2",
  "name": "Official CoolCloud App Registry",
  "official": true,
  "categories": ["Files", "Productivity", "Business", "Communication", "Media", "AI", "Developer"],
  "apps": [
    {
      "id": "cc:crm",
      "name": "CRM",
      "developer": "cc",
      "version": "1.1.0",
      "description": "A focused contacts book for people and companies, kept in your account.",
      "icon": "fa-solid fa-handshake",
      "category": "Business",
      "runtime": "external",
      "path": "apps/cc-crm",
      "files": ["manifest.json", "web/index.html", "README.md"],
      "tags": ["crm", "contacts", "address book"]
    }
  ]
}
```

## What lives here

| Folder | Contents |
| --- | --- |
| `apps/cc-*` | App packages: core app manifests, and the full source of the Essentials Pack apps |
| `scripts/validate.mjs` | Checks every entry, manifest and listed file before a pull request |
| `assets/` | Stylesheet and browser script for the GitHub Pages catalogue |
| `index.html` | The browse page — categories, search, install commands |
| `publish.html` | The publishing guide |
| `terms.html` / `TERMS.md` | App developer terms, including the Enterprise-bypass prohibition |
| `PUBLISHING.md` | The same guide in the repository, for people who prefer git |

### Core apps

Core apps such as `cc:files`, `cc:calendar`, `cc:mail`, `cc:contacts`, `cc:editor`, `cc:tasks`, `cc:connect`, `cc:media` and `cc:assistant`, plus the built-in project, goals, sprints, whiteboards and developer apps, ship as `runtime: "core"`. The platform provides their UI and HTTP routes; the registry owns their versions, categories and the list the installer pulls at setup. Built and self-host entries name their installer folder; planned catalogue entries intentionally have no files yet.

### Essentials Pack apps

`cc:crm`, `cc:finance`, `cc:projects` and `cc:studio` are full app packages in this repository, installed when the installer's Essentials Pack is chosen. Each is a single-file app that reuses the CoolCloud design system and stores its data through the `storage` app API. `cc:notes` is a published extra.

## Install

On a running instance:

```bash
coolcloud --install cc:crm
```

Or in the browser: **Admin → App Store → Explore → Official App Registry**, filter by category, install. The official registry is added automatically on a new install.

## Publishing

Read the [App Developer Terms](TERMS.md) first. Submitting an app or pull request accepts them. In particular, an app must not unlock, recreate, proxy or automate around Enterprise apps, licence checks, seat limits, security controls or access permissions.

Read [`PUBLISHING.md`](PUBLISHING.md) or the [HTML guide](https://openhcat.github.io/cc-appregistry/publish.html). The short version:

1. Accept the [developer terms](TERMS.md); the App Store Publish tab requires this before showing the publishing guide.
2. Build a folder with `manifest.json`, `web/index.html` and a `README.md`.
3. Install it from your own folder to test: `coolcloud --install you:app dir=./your-app`.
4. Open a pull request adding your entry to `registry.json` (and, if you host the app here, the package folder).

Every app is code that people run on their own servers. The registry is a catalogue, not a security review: publish something you would install yourself, and say what it does.

## Licensing

Registry metadata and the apps in `apps/` are MIT. Apps published by other developers keep their own licenses, named in their entry and repository.
