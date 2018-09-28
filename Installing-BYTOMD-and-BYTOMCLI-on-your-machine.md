To install `bytomd` and `bytomd` on your machine, use the official instructions on [BYTOM's Github, here](https://github.com/Bytom/bytom).

Don't forget, the steps are:
1. `git clone` the repository (**NOTE:** The `$GOPATH` environmental variable isn't set by default, you might want to set it yourself to `/home/[username]/go` - [check out this StackOverflow question to see how.](https://askubuntu.com/questions/58814/how-do-i-add-environment-variables) )
1. `make` `bytomd` and `bytomcli`
1. `./bytomd init --chain_id testnet`, probably, if you're starting out on your BYTOM project
1. launch a node by `./bytomd node` (with or without -mining)

**That's it.** When you run a node, an API interface runs on `localhost:9888`, where you can:
* create assets
* submit smart contracts
* create advanced transactions to manipulate smart contracts