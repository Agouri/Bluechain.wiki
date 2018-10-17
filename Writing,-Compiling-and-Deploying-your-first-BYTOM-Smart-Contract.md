So you've written your first **Equity Smart Contract**, and now it's time to **compile** it on the BYTOM Virtual Machine, so you can use it to conditionally lock/unlock assets on the BYTOM Network.

This will be done using the BYTOM API (the only supported way of compiling & deploying contracts, as of October 2018) that runs and is listening on your `localhost`'s 9888 port. We compile the contract by using the API's `compile` command ([check out the API Reference](https://github.com/Bytom/bytom/wiki/API-Reference#compile)), and sending along a JSON object with our Smart Contract's source code and some information of its parameters
(**NOTE:** _BYTOM's wiki refers to parameters as args/arguments, but I prefer the term parameters_)
***
1. First of all, to interact with the BYTOM API, you need to be running a bytom node. Go to your git-cloned directory of BYTOM in your terminal, and start the bytom node:
```bash
dimitris@dimitris-ThinkPad-T580:~$ cd $GOPATH/src/github.com/bytom/cmd/bytomd/
dimitris@dimitris-ThinkPad-T580:~/go/src/github.com/bytom/cmd/bytomd$ ./bytomd node
```

2. Let that terminal session run the `bytomd` node, and start up another terminal. To communicate with the BYTOM API running on `http://localhost:9888`, we will be sending HTML POST requests to it. We will need the `curl` package for that, so install it if you don't have it already:
```bash
dimitris@dimitris-ThinkPad-T580:~$ sudo apt-get install curl
```

3. We are now ready to start! To check if everything is working properly, send a simple request to the API to get all the public keys in your wallet:
```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/list-keys
{"status":"success","data":[{"alias":"sfounis_key_alias","xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b","file":"/home/dimitris/.bytom/keystore/UTC--2018-09-28T07-54-49.461007260Z--4b4876de-3286-4344-aa6d-011a91aeade6"},{"alias":"vagenas_key_alias","xpub":"a1b857bbe9ae757ab5b752422df12a814ddaa370efb0b2e7a8985ed5e1050242830659ea0a466d548635f74c144588847892a7b1abe74b930753b259212e4ef8","file":"/home/dimitris/.bytom/keystore/UTC--2018-09-29T15-10-10.585210938Z--130d0073-af98-4138-af11-1abf60e1bcc6"}]}
```
The second line is the API's reply, a JSON object with fields relevant to the command we passed. As you can see, the reply is a list of two (2) objects because my wallet holds two Public keys (XPUBs), one for me (D.Sfounis) and one for my partner, (G.Vagenas).

***

You can also see that API requests and replies are rather long, and it becomes kinda difficult for me to write a single long-line command in bash, to communicate with the API. **Therefore, to compile our contract, we will be writing and preparing a JSON Payload file separately, which we will send with curl instead of writing it in-line and ruining our eyes** :dango: 

4. Let's prepare our Smart Contract for deployment. For the purposes of this guide, we will use an example contract, `LockWithPublicKey` but with the modification of only unlocking the asset if we're above a certain block height (so that we have more parameters to play with):
```
contract LockWithPublicKeyAndHeight(issuer: PublicKey, height: Integer) locks someAsset {
  clause unlockAssets(sig: Signature) {
    verify checkTxSig(publicKey, sig)
    verify above(height)
    unlock someAsset
  }
}
```

We know, from the API's reference, that the JSON object expected in `compile` is of the following structure, so go ahead and open the text editor of your choice (`gedit`, `vim`, god-forbid `emacs`) and create the following file, which you will be saving as `compile_contract_payload.json`:

<span style="color:red">**Change `YOUR_PUBKEY_HERE` to your own, or else the contract will refuse your requests to unlockAssets(), as it will fail on the verify operation!**</span> To get your PubKey, use the `list-pubkeys` API command above, and use the one with `derivation path: ["010100000000000000","0100000000000000"]` (first one after `root_xpub`. This is the one used in the BYTOM Wiki tutorials, this is what always works for me, I don't see any reason to use any others).
```json
{
     "contract": "contract LockWithPublicKeyAndHeight(issuer: PublicKey, height: Integer) locks someAsset { clause unlockAssets(sig: Signature) { verify checkTxSig(issuer, sig) verify above(height) unlock someAsset }}",
    "args": [
        {
            "string": "YOUR_PUBKEY_HERE"
        },
        {
            "integer": 59000
        }
    ]
}
```

Our payload is ready. Send it with a curl request, like so:
```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/compile -d @/path/to/compile_contract_payload.json 
{"status":"success","data":{"name":"LockWithPublicKeyAndHeight","source":"contract LockWithPublicKeyAndHeight(issuer: PublicKey, height: Integer) locks someAsset { clause unlockAssets(sig: Signature) { verify checkTxSig(issuer, sig) verify above(height) unlock someAsset }}","program":"0278e620d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f574087b7cae7cac69cd9f00c0","params":[{"name":"issuer","type":"PublicKey"},{"name":"height","type":"Integer"}],"value":"someAsset","clause_info":[{"name":"unlockAssets","params":[{"name":"sig","type":"Signature"}],"blockheight":["height"],"values":[{"name":"someAsset"}]}],"opcodes":"0x78e6 0xd14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f5 DEPTH 0x7b7cae7cac69cd9f FALSE CHECKPREDICATE","error":""}}
```
Write down and save the `program` field from the API's reply (in this case, `"program":"0278e6...9f00c0"`, this is the unique identifier that will help us run the compiled contract later.
**That's it. Your contract is now ready to be used, and conditionally lock an amount of assets.** To learn how to actually use your compiled contract, move on to the next section of this guide, [[Section 4] Using your compiled Smart Contract to lock (handle) an Asset](https://github.com/Agouri/BlueChain/wiki/Using-your-compiled-Smart-Contract-to-lock-(handle)-an-Asset)

**NOTE: If your contract's compilation fails due to bad code/syntax,** you will receive the reply:
```bash
curl: (52) Empty reply from server
```