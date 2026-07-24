# Feature Research Plugin

Evidence-first Claude Code research for deciding whether to build, differentiate, validate, or skip a product feature.

## Install

```bash
claude plugin marketplace add newwohh/feature-research-plugin
claude plugin install feature-research@feature-research-marketplace
```

Then run:

```text
/feature-research:research Research whether saved-search alerts exist in our app and competing products. Target user: recruiters.
```

The agent inspects the current codebase, searches primary sources and user forums, cites evidence, then returns a concise decision brief.

## Data and privacy

This plugin contains Markdown instructions only. It has no analytics, MCP server, remote service, or data store. When invoked, Claude Code may access the workspace and tools you explicitly allow, such as web search. Do not provide secrets or personal data unless your configured tools and provider are approved to handle them.

## Limitations

Output is AI-assisted research, not legal, financial, or product advice. Verify sources, permissions, and decisions before acting on them. Respect the terms and access rules of every website or API you use.

## Branding

This is an independent community plugin. It is not affiliated with, endorsed by, or sponsored by Anthropic.
