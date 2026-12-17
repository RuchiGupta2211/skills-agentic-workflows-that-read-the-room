# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent updates

- **Pull request artifacts (public preview)** — Pull requests now have an Artifacts tab for Markdown or HTML evidence, such as screenshots, performance results, and diagrams, tied to a specific commit. It helps reviewers see what a change does without reading every diff. Source: [GitHub Changelog](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview/), December 15, 2026.
- **GitHub CLI expiring tokens by default** — New OAuth sign-ins through `gh auth login` now get short-lived tokens, which limits how long a leaked token can be used. Existing credentials don't change, so sign out and sign in again to switch. Don't cache `gh auth token` output in scripts, because the CLI can't refresh a saved copy. Source: [GitHub Changelog](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/), December 16, 2026.
- **How to use evals to make GitHub Copilot more effective** — A step-by-step guide to writing evals that check whether a Copilot skill completes its task across different inputs and models. It's a practical way to test a skill before you rely on it. Source: [GitHub Blog](https://github.blog/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/), December 16, 2026.
- **Build once, run on any agent: a practical guide to agent skills** — An agent skill is a versioned directory centered on a `SKILL.md` file that describes when and how to do a repeatable task. A skill shares instructions, but it doesn't grant access. Tools, credentials, and permissions still come from the environment. Source: [GitHub Blog](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/), November 12, 2026.

## Learning resources

- **Awesome Copilot workflows** — The [github/awesome-copilot workflows directory](https://github.com/github/awesome-copilot/tree/main/workflows) collects example agentic workflows, such as a daily issues report and a weekly comment sync. Read them to see how a workflow is structured before you write your own.
