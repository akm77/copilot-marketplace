# copilot-marketplace

A GitHub Copilot CLI plugin marketplace by [akm77](https://github.com/akm77).

## Usage

```bash
# Register this marketplace
copilot plugin marketplace add akm77/copilot-marketplace

# Browse available plugins
copilot plugin marketplace browse akm77-marketplace

# Install a plugin
copilot plugin install beads@akm77-marketplace
```

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [beads](https://github.com/akm77/beads-copilot-plugin) | AI-supervised issue tracker for coding workflows. Full-featured Copilot CLI adaptation of the [beads](https://github.com/gastownhall/beads) Claude Code plugin. |

## Adding Plugins

To add a new plugin to this marketplace, add an entry to `.github/plugin/marketplace.json` with the plugin name, description, version, and source.
