# Quilso plugins

Quilso makes on-brand images, carousels, documents and animated graphics from your AI. This repository holds the
Quilso plugin: the Quilso connector plus skills that teach your assistant the design loop.

## Install

**Claude Code**

```
/plugin install quilso --marketplace Chay009/quilso-plugins
```

**claude.ai**: Add > Add marketplace, enter `Chay009/quilso-plugins`, then install Quilso.

**Codex**

```
codex plugin marketplace add Chay009/quilso-plugins
codex plugin add quilso@quilso
```

You sign in to Quilso the first time the connector is used.

## What's inside

- `plugins/quilso`: the plugin (skills, connector, icon), with manifests for Claude (`.claude-plugin/plugin.json`) and
  Codex (`.codex-plugin/plugin.json`).
- `.claude-plugin/marketplace.json` and `.agents/plugins/marketplace.json`: the marketplace files that list it.

Privacy policy: https://staging.quilso.com/privacy · Terms: https://staging.quilso.com/terms

This repository is published from Quilso's main repository; changes are made there.
