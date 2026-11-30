# Putskill agent plugin

Your personal and team skill library. Save what works as a reusable Agent Skill, then find and use it again from any agent, harness or app that speaks MCP.

Ask:

> Save what we just did as a Putskill skill

> Use my Putskill meeting notes skill on this

Putskill stores each skill in the open [Agent Skills](https://agentskills.io) format, with real examples of its output. Skills are private by default. You can file them in projects, share them with a team, or share them by link.

Sign in with email or Google the first time you're asked. Pricing: https://putskill.dev/pricing

## What's in here

The Putskill MCP connector (`https://putskill.dev/mcp`) and a skill that teaches the assistant how to find, use, save and organize skills in your library.

Agent Plugins hosts (ChatGPT, Codex and others) read `plugin.json` and `mcp.json`. Claude (claude.ai, Cowork, Claude Code) reads `.claude-plugin/plugin.json` and `.mcp.json`. Any other agent or harness can connect straight to `https://putskill.dev/mcp`; setup for each one is at https://putskill.dev/docs/connectors.

## Data

The plugin sends the skills, examples and files you ask it to save to Putskill through putskill.dev. Skills stay private unless you share them. Privacy policy: https://putskill.dev/privacy

Support: support@putskill.dev
