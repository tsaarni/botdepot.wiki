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
* [ ] Input requested:  the alert pill in top bar says permission requested , even though input requested is not permission prompt.  maybe the alert pill should say something generic about attention required instead
* [ ] Trigger composer file completion directly on ./, ../, and ~/ (leaving bare / ignored) so paths can be completed in place without typing @.