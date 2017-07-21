## How can I exchange currency?
Refer to each bot's documentation.

## Can I have a transaction record?
[Yes.](http://discoin-austinhuang.rhcloud.com/record) You can view all transactions made through Discoin in the current calendar month.

## Why is there transaction limits?
While some bots have interesting features, they are vulnerable once the "challenge" in it has disappeared: For example, if you are playing RPG on a bot, one of your goals would be earning money to improve yourself. Discoin is supposed to be a tool helping you to reach that goal, not *a babysitter reaching the goal directly*. Without transaction limit, you will lose the power to continuing playing RPG on the bot.

For this reason, we allow bot owners to implant transaction limits for their currencies. There are two types of limits:

### Daily Per-User Limit (DPUL)
It's how much a user can exchange from any other currency to a specific currency in a day. By default, the limit is 5000. Your remaining limit is sent back to the bot when you submit a transaction.

### Daily Total Limit (DTL)
It's how much all users can exchange from any other currency to a specific currency in a day. Currently, only DueUtil has a limit of 100,000 Discoins per day. The remaining limit is not sent back to the bot.

### What if I exceeded the limit?
We decline the transaction by sending back a `[Declined]` message back to the bot.