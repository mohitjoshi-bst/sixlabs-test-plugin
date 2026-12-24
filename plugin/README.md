# 6Labs plugin, internal POC

Ask Claude about 4X mobile games and get answers from checked research, with the source and how strong the evidence is. For other genres it only has general mobile numbers, and it says so.

**Internal use only. Please don't share this file outside 6Labs.**

## Add it

- **Claude app, from GitHub:** open Plugins, choose Add, then Add marketplace, and paste `https://github.com/mohitjoshi-bst/sixlabs-test-plugin`. Connect GitHub if Claude asks, then add 6Labs from the list.
- **Claude app, from the zip:** open Plugins, choose Add, then Upload plugin, and pick the zip file. On a Team or Enterprise plan, an owner may have to allow uploads.
- **Claude Code:** unzip it, then run `claude --plugin-dir ./sixlabs`.
- **Claude Code, from GitHub:** you need access to the private `mohitjoshi-bst/sixlabs-test-plugin` repo. Run `claude plugin marketplace add mohitjoshi-bst/sixlabs-test-plugin`, then `claude plugin install sixlabs@sixlabs`.

## Try it

- "I'm making a 4X game. What day 1 retention should I aim for?"
- "When should I open the world map?"
- In Claude Code you can also type `/sixlabs:start`.

## What this version does not do

There is no server, sign-in, saved game or testing. The research sits inside the plugin, so it changes only when you install a new file. Nothing you type is sent to 6Labs.
