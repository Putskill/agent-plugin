# AGENTS.md

This repo is the Putskill agent plugin: one skill plus an MCP config pointing at `https://putskill.dev/mcp`, with a manifest for each app. The MCP server lives in the main Putskill app (`workers/mcp.ts`).

## Layout

| Path                                 | What it is                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------ |
| `plugin.json`                        | Portable Agent Plugins manifest; OpenAI listing and review fields under `extensions.com.openai` |
| `mcp.json`                           | MCP server for OpenAI (`streamable-http`, OAuth with DCR)                            |
| `.claude-plugin/plugin.json`         | Claude plugin manifest (claude.ai, Cowork, Claude Code)                              |
| `.mcp.json`                          | MCP server for Claude (`type: http`; Claude finds OAuth from the server itself)      |
| `skills/putskill/SKILL.md`           | The workflow: find and use, save, improve, organize and share skills                 |
| `skills/putskill/agents/openai.yaml` | Skill interface and its MCP dependency                                               |
| `server.json`                        | Official MCP Registry entry (`dev.putskill/putskill`), published with `mcp-publisher` |
| `assets/icon.png`                    | 512×512 listing and composer icon (OpenAI manifest only)                             |

## Rules

- The product is written **Putskill**. It's a library, never a marketplace or store.
- No secrets, hooks, commands, agents or `userConfig`. OpenAI's directory rejects them.
- No `.DS_Store` files, symlinks or submodules.
- The tools describe themselves. The skill teaches the workflow, not tool parameters. When a tool changes on the server, check the skill still matches.
- Keep `SKILL.md` under 300 lines and app-neutral.
- Bump `version` in `plugin.json`, `.claude-plugin/plugin.json` and `metadata.version` in `SKILL.md` together. CI checks they match.
- Changing the manifest, skill or MCP config needs a new ZIP and another OpenAI review, and a new submission in Claude's developer portal (claude.ai/directory/manage). Tool changes on the server go live after OpenAI's automatic rescan.
- Run `claude plugin validate .` before submitting to Claude.
- OpenAI reads the review test cases (exactly 5 positive, 3 negative), the demo video and the release notes from `plugin.json`. The reviewer account must already hold a skill called **Meeting notes summary** and a project called **Writing**, as the test cases expect.
- Reviewer credentials never go in the ZIP; enter them in the OpenAI dashboard's review form. The reviewer account must sign in without an emailed code or MFA.

## MCP Registry

`server.json` is the listing at registry.modelcontextprotocol.io. The namespace `dev.putskill` is proved over HTTP: putskill.dev serves the public key at `/.well-known/mcp-registry-auth` (from the main app's `public/`). The private key lives outside every repo at `~/.config/putskill/mcp-registry-key.pem`; never commit it.

To republish after changing `server.json`, raise its `version` (published versions can't change), then:

```
PK=$(/opt/homebrew/opt/openssl@3/bin/openssl pkey -in ~/.config/putskill/mcp-registry-key.pem -noout -text | grep -A3 "priv:" | tail -n +2 | tr -d ' :\n')
mcp-publisher login http --domain putskill.dev --private-key "$PK"
mcp-publisher publish
```

Tool changes on the server need no republish; the entry only points at the URL. Keep `description` at 100 characters or fewer.

## Package for submission

From a clean checkout of the version you're submitting:

```
git archive --format=zip -o ../putskill-plugin.zip HEAD -- . ':!.github' ':!.claude-plugin' ':!.mcp.json' ':!AGENTS.md' ':!LICENSE' ':!README.md' ':!.gitignore' ':!server.json'
```
