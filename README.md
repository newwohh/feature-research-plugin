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
