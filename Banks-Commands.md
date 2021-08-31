On running `/clans help` you'll notice that the following commands are available:

#### /clan `bank`
> Print the help message for the addon and access a clickable command menu.
> ##### Requires `clans.banks.use` or equivalent `.*` syntax

#### /clan `bank balance`
> Get the current balance stored in the clan bank
> ##### Requires `clans.banks.use.balance` or equivalent `.use` syntax

#### /clan `bank <deposit,withdraw> <amount>`
> Deposit to or withdraw from the bank `<amount>`
> ##### Requires `clans.banks.use.deposit`/`clans.banks.use.withdraw`, respectively or equivalent `.*` syntax

#### /clan `setperm <deposit,withdraw,balance,viewlog> <level>`
> Adjust bank permissions for the clan on the fly.

#### /clan `viewperms`
> View current bank user permissions.

#### /clan `viewlog`
> View the clan transaction log.