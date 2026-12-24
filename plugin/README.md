# 6labs plugin for Claude (early test version)

Ask Claude about 4X mobile games and get answers from checked research, with the source and how strong the evidence is. For other genres it only has general mobile numbers, and it says so.

## Add it

- **Claude app:** open [Plugins](https://claude.ai/customize/plugins), choose Add, then Add marketplace, and paste `https://github.com/mohitjoshi-bst/sixlabs-test-plugin`. Then find 6labs in the list and click Add.
- **Claude Code:** run `claude plugin install sixlabs --marketplace mohitjoshi-bst/sixlabs-test-plugin`.

## Try it

- "I'm making a 4X game. What day 1 retention should I aim for?"
- "When should I open the world map?"
- In Claude Code you can also type `/sixlabs:start`.

## What this version does not do

There is no server, sign-in, saved game or testing. The research sits inside the plugin. Nothing you type is sent to 6labs.
