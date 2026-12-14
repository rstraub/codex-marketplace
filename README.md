# Internal Codex Marketplace

This repository hosts **Internal Codex Plugins** (`internal-codex-plugins`). The first plugin, **Draft ADR**, creates the next numbered architecture decision record outline in the project where you run Codex.

## Try it locally

From the root of this checkout, using a Codex CLI version that supports `codex plugin add`:

```sh
codex plugin marketplace add .
codex plugin list --marketplace internal-codex-plugins
codex plugin add draft-adr@internal-codex-plugins
```

Start a new Codex session in the repository where you want to draft the ADR. Type `$` to select `draft-adr:draft-adr` and give it a topic, such as “Draft an ADR about how to manage application configuration.” Check that it creates the next numbered outline under `docs/adr/` using the bundled template.

In Codex desktop, open this checkout and restart the app so the repo marketplace appears in the Plugins Directory. Select **Internal Codex Plugins** and install **Draft ADR**. [OpenAI's plugin packaging guide](https://developers.openai.com/plugins/build/plugins#build-your-own-curated-plugin-list)

## Distribute to your company

Publish this repository to a private, company-owned Git repository and grant intended users read access. Replace the example Git URL below with the company URL. Codex uses your Git credentials to fetch the repository.

```sh
codex plugin marketplace add https://github.com/YOUR-COMPANY/codex-marketplace.git
codex plugin add draft-adr@internal-codex-plugins
```

To switch from the local test checkout to the company repository, first run `codex plugin marketplace remove internal-codex-plugins`. To fetch changes from the company repository, run `codex plugin marketplace upgrade internal-codex-plugins`. [OpenAI's marketplace CLI guide](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)

### Workspace-managed distribution

A workspace admin can import a private GitHub repository through **Admin > Plugins > Add > Import marketplace**. Enter the company repository URL, leave **Path** empty, and leave **Branch, tag, or commit** empty to follow the default branch. Authorize GitHub access, review the import results, and set installation policies for the intended roles. The marketplace syncs daily. Use **Sync now** to check an update immediately. [OpenAI's workspace import and sync guide](https://learn.chatgpt.com/docs/enterprise/plugin-management)

## Add or update a plugin

1. Create a folder under `plugins/<plugin-name>/` with a `plugin.json` manifest. Follow the [Draft ADR manifest](plugins/draft-adr/plugin.json) as an example.
2. Put each skill and its supporting files in `plugins/<plugin-name>/skills/<skill-name>/`, with instructions in `SKILL.md`.
3. Add an entry to [the marketplace catalog](.agents/plugins/marketplace.json). Match the manifest's `name` and set `source.path` to `./plugins/<plugin-name>` relative to the repository root. Set the category and installation policy.
4. Bump the plugin's version when releasing a change. Test discovery and installation from the local checkout before publishing the update.
