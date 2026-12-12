# Noonum plugin

Build thematic investment strategies, find a company's peers, and read a portfolio's business exposure and risk with [Noonum](https://noonum.ai). Noonum looks at what each company does, its products and services, and ties it to the themes those businesses belong to.

The plugin bundles the Noonum connector (`https://mcp.noonum.ai/mcp`) and six skills:

- **build-strategy** turns a thesis, an article URL, or pasted text into a new strategy, runs it, and presents the ranked companies with the reasoning behind each.
- **strategy** works with existing strategies: holdings, why a company is in or out, outliers, sector breakdowns, comparisons, performance, refinement, filters, factsheets, CSV export, and archiving.
- **peers** finds a company's peers by what the companies do: its businesses, the other companies in each, and the companies that overlap with it the most.
- **portfolio** saves the holdings you paste, matched to companies, and lists, shows, and changes your saved portfolios.
- **xray** shows a portfolio's business exposure: its weight in each theme and megatrend, the businesses behind each weight, and the holdings that put it there.
- **risk** measures what a portfolio moves with and where its risk comes from: its sensitivity to each theme, the split of its risk, and a four-week forecast.

## Install

The plugin installs the six skills and the Noonum connector together. You sign in with your Noonum account; no API key is needed. Start a new chat or session after installing.

### Claude (web, desktop app, and Cowork)

1. Open **Customize** in the sidebar and go to the **Plugins** tab.
2. Choose **Add → Add marketplace → Add from a repository** and enter `noonum/plugin`.
3. Open **Noonum** and add it.
4. Open the plugin's **Connectors** tab and click **Connect** next to Noonum to sign in.

### ChatGPT

In a ChatGPT workspace, an admin adds the plugin once: in the Admin Console, open **Plugins**, choose **Add → Import marketplace**, and enter `https://github.com/noonum/plugin` as the source. Every member can then install **Noonum** from the **Plugins** tab.

On your own account, the ChatGPT desktop app installs it from a marketplace you add in a terminal:

```bash
codex plugin marketplace add noonum/plugin
```

Restart the app, open the **Plugins** tab, choose the Noonum marketplace as the source, and install **Noonum**.

### Claude Code

```bash
claude plugin marketplace add noonum/plugin
claude plugin install noonum@noonum
```

Then run `/mcp`, pick `Noonum`, and sign in with your Noonum account.

### Codex CLI

```bash
codex plugin marketplace add noonum/plugin
```

Then start `codex`, run `/plugins`, and install **Noonum**. Sign in with your Noonum account when Codex asks.

The same steps, with troubleshooting, are in [Install the Noonum plugin](https://docs.noonum.ai/base/agentic/plugin-setup).

## Examples

Ask in your own words: "show my strategies", "are there outliers in AI Memory & Storage?", "who are Eaton's closest peers by what they sell?", "what is the business exposure of Core Growth?", "where does Core Growth's risk come from?". More examples for each skill are in [Noonum skills](https://docs.noonum.ai/base/agentic/skills).

In Claude Code you can also call a skill by name:

```
/noonum:build-strategy companies supplying the GLP-1 manufacturing chain
/noonum:strategy Semiconductors
/noonum:strategy why is Apple in Semiconductors?
/noonum:peers Eaton
/noonum:portfolio keep this as "Core Growth": NVDA 8%, MSFT 7%, AMZN 6%
/noonum:xray Core Growth
/noonum:risk Core Growth
```

## Credits and company subscriptions

Each strategy run spends one credit of your Noonum plan; a run that fails is not charged. The skills ask before spending a credit, archiving a strategy, or generating a factsheet. Reading results, changing filters, and renaming are free.

The peers, xray, and risk skills read segment data, which needs a plan that includes it. Each company you look into, and each holding of a portfolio you analyze, takes one company subscription of your plan. A subscription lasts 365 days and cannot be cancelled or moved, so the skills tell you how many a request takes and ask before they subscribe. Saving and reading a portfolio takes none.

## Data

The plugin sends your objectives, questions, strategy edits, and the portfolios you save only to the Noonum connector (`mcp.noonum.ai`), under your Noonum account. Noonum handles them as described in its [Privacy Policy](https://noonum.ai/privacy), with the providers listed on its [Subprocessors](https://noonum.ai/subprocessors) page. When you give an article URL, your AI assistant reads the page itself; only the strategy drafted from it reaches Noonum. Results are research data, not investment advice. Use of Noonum is subject to its [Terms of Service](https://noonum.ai/terms).

## Support

Setup: [Install the Noonum plugin](https://docs.noonum.ai/base/agentic/plugin-setup). Troubleshooting: [docs.noonum.ai](https://docs.noonum.ai/base/agentic/mcp-client-setup#troubleshooting). Questions and security reports: hello@noonum.com.

## Development

- Commits follow [Conventional Commits](https://www.conventionalcommits.org/).
- Bump `version` in `.claude-plugin/plugin.json` and `plugin.json` on every release.
- `plugin.json`, `mcp.json`, and `assets/` package the plugin for the OpenAI plugin directory. Build the upload from a commit, leaving out the Claude manifest:

  ```bash
  git archive -o noonum-openai.zip HEAD plugin.json mcp.json assets skills LICENSE
  ```

- Validate the manifests and the plugin directory checks:

  ```bash
  claude plugin validate .claude-plugin/plugin.json --strict
  claude plugin validate . --profile directory --strict
  ```

- Try local changes with `claude --plugin-dir .`.

### Evals

The suite under `evals/` runs the skills against fixed connector responses in `evals/mocks/Noonum/`, so it spends no credits, takes no company subscriptions, and needs no sign-in.

```bash
# one case while iterating
claude plugin eval . --case xray-subscribe-gate --runs 1 --ablation none --judge-model sonnet --no-publish

# full suite: 3 runs per case, with and without the plugin
claude plugin eval . --judge-model sonnet --threshold 0.9
```

Use a Sonnet judge: the default Haiku judge fails replies that cite 2026 evidence dates. Results are written to `evals/results/` (gitignored).

## License

[Apache-2.0](LICENSE)
