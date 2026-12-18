* [ ] diagrams should have minimum width (yapparatus as well)
* [ ] diagrams should have maximum width and compiler should warn (yapparatus as well)
* [ ] the prompt should encourage the model to use diagrams when user uses words like "illustrate"
* [ ] selection should be possible to attach as context / quote.  Think how it could be attached to compose window, so it will be clear "address", consider also diagrams. A popup that would come when selecting should not obstruct text, so thing if it should be drawn below selected line where it is less on the way
* [ ] could agent be made to write visually richer responses e.g. kiro does not add file links. Could there be anchors and links within session. to write links to some previous anchor?
* [ ] add shortcut to swap sessions so user does not need to open the session drawer to switch
* [ ] allow user to write bullet lists and numbered lists in composer window
* [ ] figure out better explicit way to store default model and mode , e.g. save button or something. it cannot be in settings because it is per client and when configuring clients in setting, we don't have active agent and therefore no knowledge of models and modes.  it would be also nice to be able to quit the agent from the compose window without going to session drawer or start page
* [ ] file links should be possible to open to a new tab to see file in full width, not only as side panel or/and side panel should be possible to expand to full width
* [ ] the code font has the ligatures for e.g. != which can be confusing for some
* [ ] clicking the folder icon in directory input box in start page should bring up the most recent directory list
* [ ] there isn't running timer anymone on steps, at least with kiro
* [ ] delete session on front page as well
* [ ] the icon to scroll at the bottom of the page is not visible when composer window is maximized
* [ ] is it possible to add context, like filename, in title of toolcalls or are they directly coming from agent as such: read file, replace in file, run command, write file?
* [ ] have the capability to export session as pure markdown, diagrams as svg/png (for animated WebP?)
* [ ] group chat with two or more agents. maybe it could be implemented as synthetic (meta) agent with `/invite <agent>` and some custom MCP and/or ws endpoints for this agent alone to handle the converstaion. It should have some turn based interface, based on e.g. permission or some new dialog, or in exceptional case the agents could be fed directly each others messages.  there should be some intro prompt for participating parties, and some tagging of who is saying what. 
* [ ] Input requested : the question prompt layout is bit off. Having both "Input requested" and "The agent has a question" seems verbose.  The actual question does is in very narrow place, and too close to the answer buttons, so it does not stand out as the important thing in the requester. 
* [ ] Input requested:  the alert pill in top bar says "N needs permission", even though input requested is not permission prompt.  maybe the alert pill should say something generic about attention required instead
* [ ] Trigger composer file completion directly on ./, ../, and ~/ (leaving bare / ignored) so paths can be completed in place without typing @.
* [ ] Fix overlapping keyboard shortcuts: ctrl+b session drawer vs word backwards
* [ ] Make the max number of team chat exchanges configuration parameter. Could be multiple criteria: max number of turns, total wallclock time, min time between requests (to catch busy loop), max session window fill percentage. Currently there is 8-hop consecutive agent-to-agent message limit. Search for best practice.  
* [ ] add copilot support
* [ ] switch fonts to something that do not need to be embedded, to save space on exports.
* [ ] in team chat, the messages sent by agent (on behalf of user) are displayed as ASCII. Format them same way as responses.
* [ ] agent does not receive anything if sending @<session> message, and receiving response
* [ ] when running /command it should be highlighted in timeline so it is easily recognizable as command. see style used for @<session> mention
* [ ] scroll bar missing from start page directory browser
* [ ] add ability to attach parts of diagram as context in chat prompt
* [ ] home in composer goes to start of line, end to end of line.  when there is long text it would be great to have possibility to go to start/end.  maybe first home goes to beginning of line, second to beginning of text and same to end?
* [ ] keyboard shortcut for scrolling timeline up/down start/end when composer is active
* [ ] consider a way to fold the session list in drawer , consider removing agent type, since in most cases (when there is just one agent type, it does not add value.  Session will though have second line anyways, when agent is in team.  But when it is not, there is just agent type and it adds practically no value when user uses just one agent type
* [ ] when agent supports, support edit (pen) for re-sending old rephrased responses. Implementation would be same as rewind + submit
* [ ] each diagram should have id rendered in the chat timeline, and user should be able to point and quote it, so that agent knows which diagram user is referring to with their comment
* [ ] (if not working yet) make it possible that agent can write artifacts in mdx format and they are rendered in file view side panel
* [ ] consider adding a button to session view to start new session, at least in folder view it would be nice to have a quick way to launch a new agent on that folder
* [ ] add copy button to copy agent cwd to clipboard
* [ ] when opening side panel for file view, the top bar shrinks, and all elements are drawn on top of each other. This does not happen when window width is shrunk, in that case scaling works ok.
* [ ] selecting last sentence in response does not pop up "quote"  
* [ ] the response promotion heuristics is not working perfectly.  for example claude can call "compact" tool at the end after the answer, as well as some other slips, including the subagent chunks (which are now completely ignored from agents who send them)
* [ ] remove the full prompt configurability. keep the prompt in config but add that after botdebot instructions.,d
* [ ] add to instructions to urge to format references always as markdown links, e.g. #1234 github PR or other ticketing system link, files, etc...
* [ ] long line wrapping and horizontal scrolling for fileview 
* [ ] did i change the tool call prompts so that it now gives an impression that upload on external service is happening?
* [ ] submitting steering resets the current working time, even when the steering prompt has not been delivered

---

Future directions from old DESIGN.md (now removed)

- **Workspace Changes ("Files Changed" drawer)** 
  - Ground-truth file tracking against `session.cwd` (catches changes made by shell commands outside `write_file`/`edit_file`).
  - *Git repos*: shadow index baseline (`GIT_INDEX_FILE` + `git add -A` + `git write-tree` at session/turn start without touching the real index/working tree), diffed on `onTurnState("idle")` via `/ws/host` (`git.*` RPC).
  - *Non-git fallback*: aggregate ACP `tool_call` `locations`/`content` diffs (optionally with an `mtime`/size scan).
- **Pluggable permission auto-approval policy engine** 
  - Rule engine (e.g., CEL expressions over `toolCall.kind`, `title`, `rawInput`, and `cwd`).
  - Classifier model based tool approval
- **ACP v2 adapter (`AcpV2Adapter`)** 
  - Async `session/prompt` acceptance + `StateUpdate` turn-completion notifications once CLI agents adopt ACP v2.
- **In-band MCP-over-ACP (`type: "acp"`)** 
  - Invoke the existing server-side MCP handler in memory for agents that support it (Claude Code already does).
- **Kiro MCP elicitation extension (`_kiro/mcp/elicitation`)** 
  - Extension hook on top of standard ACP elicitation.
- **Additional artifact kinds & `<Step>` validation** 
  - Additional source artifact kinds (e.g., `<Chart>`, tables) and optional `<Step>` focus validation on diagram submit / MDX compile.
- **Named StyleX themes (`ui.theme`)** 
  - `ui.theme` reserved for named themes, each with light/dark variants selected by `ui.colorScheme`.
- **Unverified edge case**: confirm whether `agy` preserves `_meta.antigravity.systemPrompt.append` across `session/load` and `session/resume` 

---
# Handoff: agent message identity and reply rendering in BotDepot

Workspace: `/home/tsaarni/hobby/botdepot`. Nothing has been changed or committed yet. This is an analysis handoff with a concrete task list.

## Origin

Session `6ea94c31` (`~/.local/state/botdepot/sessions/6ea94c31/session.jsonl`, Kiro v3). In its last turn (log lines 394-401), one ACP prompt turn holds:

- `agent_message` (line 397): a 4.2k-char substantive answer ending "Let me record this verdict...".
- Two `tool_call`s (lines 398-399): a memory edit, then a bash log command.
- `agent_message` (line 400): a 1.1k-char "To close the loop:" recap.
- `turn_end`.

From the timing (inferred), Kiro made three model calls within one turn. BotDepot promoted the recap to `finalMessage` and showed the real answer as compact narration on the steps rail, hidden entirely in `folded` steps mode.

## Findings

- The rendering follows its rule: `finalMessage` is the last `agent_message` with no tool call after it (`src/web/turns.ts` around L543-551). Narration renders in `src/web/chat/turn-steps.tsx` (`Segment`, `styles.narration`), and `TurnSteps` folds it in `folded` mode.
- No ACP version marks a message as the answer or as commentary. I checked the bundled SDK 2.12.0 schemas (`node_modules/@agentclientprotocol/sdk/schema/{v1,v2}/schema*.json`) and the RFDs https://agentclientprotocol.com/rfds/v2/prompt, https://agentclientprotocol.com/rfds/v2/overview and https://agentclientprotocol.com/rfds/message-id.
- v2 adds:
  - `messageId` required on chunks, with chunks from different messages allowed to interleave.
  - `agent_message` and `agent_thought` upserts that replace content by `messageId`.
  - `state_update` (`running`, `requires_action`, `idle` + `stopReason`, plus an error on failure), which replaces the end of the prompt request.
  - `session/prompt` returns the inserted user message's `messageId`.
  - Agent-initiated foreground work, with no prompt needed.
- Prior art: OpenAI Responses `phase: commentary|final_answer` (gpt-5.3-codex+; opencode issue #15528, pi issue #1819). It would not fix this case, because the long answer came before tool calls and would be tagged `commentary`. Claude has no equivalent (not checked in depth).
- Today `normalizeSessionUpdate` (`src/server/agent-adapter.ts` ~L995) drops the chunk `messageId`. `Session.appendStreamText` (`src/server/session.ts` ~L2121-2180) splits messages only when a thought, tool call or notice comes between them (`TURN_CONTENT`, agent-adapter.ts ~L90). Two consecutive model-call messages with nothing between them merge into one.
- `replaySessionLog` (`src/server/store.ts` ~L302) copies only known fields, skips unknown record types, and applies last-wins for records with the same `id`. Adding optional fields and rewriting `agent_message` by `id` therefore stays compatible with old logs in both directions.

## Tasks

Do now, on ACP v1:

1. Rendering: show every user-facing `agent_message` step at reply size in all steps modes, and fold only thoughts and tool runs. Files: `src/web/turns.ts` (`finalMessage`, `steps`) and `src/web/chat/turn-steps.tsx`. The user has not yet picked between this option and the alternatives (size-based styling, or merging a short recap with the long message before it). Confirm with them before implementing.
2. Keep the agent `messageId`:
   - Add `messageId?: string` to `agent_message_delta` and `agent_thought_delta` (agent-adapter.ts).
   - Make `appendStreamText` start a new item when the id changes (session.ts).
   - Add optional `messageId` to the `agent_message` and `agent_thought` records in `SessionLogRecord` (store.ts) and to `TimelineItem` (`src/protocol/ws-ui.ts` ~L428-438), and copy it in `replaySessionLog`.
3. Probe which agents send live `messageId` (`pnpm acp-probe`, see `docs/acp-probing.md`) and update `docs/acp-capabilities-*.md`. Known so far: Copilot yes, Pi yes (unstable), Kiro on replay (live unknown), agy not on replay.


---

# Handoff: agent-specific slash commands in BotDepot (Kiro `/usage` first)

Repo: `/home/tsaarni/hobby/botdepot` at `8c96a10`, clean tree. No code written yet; this session was research and design only. Follow `AGENTS.md` (done = `pnpm verify`, `pnpm test`, `pnpm build`; docs to keep in sync; ACP knowledge only in `src/server/agent-adapter.ts` and `src/server/<agent>-extension.ts`).

## Goal

Let an agent extension provide slash commands that BotDepot runs itself (not sent to the agent), with MDX output in the timeline. First command: `/usage` for Kiro via `_kiro/account/getUsage`. Then `/recap` to validate the contract.

## Agreed design direction (user proposed, not yet confirmed in detail)

Three tiers of slash commands:

| Tier | Examples | Mechanism |
|---|---|---|
| 0 agent-native | Kiro skills/prompts/agents, Claude Code `/usage` | ACP `available_commands_update`, sent as prompt text (exists) |
| 1 BotDepot standard | `/clear`, `/compact` | typed hook per capability + `AgentFeatures` flag + command in `Session` (exists) |
| 2 extension commands | Kiro `/usage`, `/recap`, `/context` | new generic hook, MDX output |

Rule: if BotDepot must act on the result or show it outside the command, tier 1; display-only, tier 2.

Proposed tier-2 contract, in `src/server/agent-extension.ts` `AgentHooks`:

```ts
export interface ExtensionCommand {
  name: string;
  description: string;
  hint?: string;
  /** Read-only commands may run during a turn; others wait for idle. */
  runsWhileBusy?: boolean;
  /** MDX for the timeline; throws to show an error notice. */
  run(acpSessionId: string, args: string): Promise<{ mdx: string }>;
}
// AgentHooks: commands?(): ExtensionCommand[];
```

Plumbing to add:
- Adapter exposes the extension commands (no per-command feature flag).
- `Session.listCommands()` / `builtinCommands()` (`src/server/session.ts` ~L494-L520): precedence `/invite`,`/part` > agent's own > BotDepot standard > extension commands; extension command hidden if the agent advertises the same name.
- Dispatch next to `/clear`/`/compact` (`src/server/session.ts` ~L873-L881); run immediately (no `turnActive`/status change) when `runsWhileBusy`.
- New `TimelineItem` kind `command_output { command, mdx, blocks }` in `src/protocol/ws-ui.ts` (~L409-L455), compiled like `agent_message.blocks`, logged to `session.jsonl` so reopen/export show it; web renderer for it.
- Pure helper for escaping remote values into MDX and building tables.

Open points to settle with the user: output stays out of agent context (proposed: yes); argument completion deferred (only `hint`); manual documents tier 1 by name and says tier 2 varies by agent; each `docs/acp-capabilities-<agent>.md` lists its tier-2 commands.

## Facts verified this session (kiro-cli 3.10.3, V3, 2026-12-16)

- Slash commands: `pnpm acp-probe --cwd /tmp --step wait:3000 -- kiro-cli acp --agent-engine v3`. `available_commands_update` sent twice (~1.6 s), 32 commands, all user config, `_meta.kiro.type` `custom-agent` (2), `skill` (22), `prompt` (8, hint `[args]`). No built-ins, no `goal`/workflow entries, although `docs/acp-capabilities-kiro.md` L27 mentions them (not reconciled; doc not updated).
- `_kiro/account/getUsage {sessionId}` (no model use) returns:
  `{success, message, data:{planName, billingCycleReset:"YYYY-MM-DD", overagesEnabled, isEnterprise, usageBreakdowns:[{resourceType:"CREDIT", displayName, used, limit, percentage, currentOverages, overageRate, overageCharges, currency, hasLimit}], bonusCredits:[], addOnCredits:[], overageCapable}}`.
  Not in the advertised `extensionMethods` list, so do not gate registration on that list. Not yet recorded in `docs/acp-capabilities-kiro.md`.
- Session context % and credits already shown: `src/server/kiro-extension.ts` L308-L316 (`context_usage`, `session_usage`).
- Existing `/compact` pattern to copy: hook `src/server/kiro-extension.ts` L275-L282, `src/server/agent-extension.ts` `compact?`, `features.canCompact` `src/server/agent-adapter.ts` L505, `Session.compactConversation` `src/server/session.ts` ~L1316.
- Notices already support Markdown `details` (fallback display option).

## Reference material

- Kiro ext methods and shapes: `docs/acp-capabilities-kiro.md` §1-§2 (L95-L160), steering L450-L470.
- Claude Code `/usage` (agent-native Markdown): `docs/acp-capabilities-claude-code.md` L24.
- Probe tool usage: `docs/acp-probing.md`.
- Standard ACP method list: `node_modules/@agentclientprotocol/sdk/dist/v1/schema/index.js` (stable) vs `v1/unstable/schema/index.js`. All `_`-prefixed methods are extensions, including `_session/steer` (Kiro) and `_session/steering` (Claude Code, Pi; different shape).
- Likely useful tier-2 Kiro methods with known shapes: `_kiro/session/recap {sessionId} -> {text?}` (`{}` when busy), `_kiro/session/context {sessionId, subcommand:"show"|...}`, `_kiro/session/export`.

## Next steps

1. Confirm design open points with the user.
2. Implement hook + adapter + session dispatch + `command_output` item + web rendering.
3. Kiro `/usage` in `src/server/kiro-extension.ts`; unit test for the `data` -> MDX mapping.
4. Docs: `docs/acp-capabilities-kiro.md` (getUsage shape, slash command observation), matching `manual*.md` + `src/shared/ui-spots.ts` link.
5. `pnpm verify && pnpm test && pnpm build`; offer commit title.
6. Then `/recap`.
--------------