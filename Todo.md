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