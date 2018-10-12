So you've written your first **Equity Smart Contract**, and now it's time to **compile** it on the BYTOM Virtual Machine, so you can use it to conditionally lock/unlock assets on the BYTOM Network.

This will be done using the BYTOM API (the only supported way of compiling & deploying contracts, as of October 2018) that runs and is listening on your `localhost`'s 9888 port. We compile the contract by using the API's `compile` command ([check out the API Reference](https://github.com/Bytom/bytom/wiki/API-Reference#compile)), and sending along a JSON object with our Smart Contract's source code and some information of its parameters
(**NOTE:** _BYTOM's wiki refers to parameters as args/arguments, but I prefer the term parameters_)
***
First of all, to interact with the BYTOM API, you need to be running a bytom node. Go to your git-cloned directory of BYTOM in your terminal, and start the bytom node:
```sh
dimitris@dimitris-ThinkPad-T580:~$ cd /home/dimitris/go/src/github.com/bytom/cmd/bytomd/
dimitris@dimitris-ThinkPad-T580:~/go/src/github.com/bytom/cmd/bytomd$ ./bytomd node
```