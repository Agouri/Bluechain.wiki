# Compiling, deploying and running your BYTOM Smart Contract

This article will describe the basic methodology of writing your Equity contract, compiling it, deploying it on the BYTOM blockchain, then running some of its Clauses to unlock it.

Keep in mind the **basic workflow** for Smart Contracts:
![smart contract workflow](https://i.imgur.com/WrQv80P.png)
### Table of Contents:
 1. [## Write your Smart Contract](#section1)
 2. [#### Compile your Smart Contract](#section2)
 3. [###### Deploy your Smart Contract (lock an asset with it)](#section3)
 4. [######## Use your Smart Contract (unlock the asset previously locked with it)](#section4)

## <a id="section1"></a> Section 1: Write your Smart Contract

We won't get into coding specifics in this article. You will write your contract using the **Equity** language, a high-level instruction language that allows developers to write their own [(probably) Turing-complete](https://en.wikipedia.org/wiki/Turing_completeness) Smart Contracts on the BYTOM Blockchain -- and conditionally handle assets with it.

For the sake of this guide, we will be using one of the simpler BYTOM Smart Contracts, **`LockPosition`**. It's simple to understand, and its clause is complex enough to help us build a generalized example, and a methodology that can be applied to your own Smart Contract as well.

The code for Smart Contract **`LockPosition`** is as the following, and is [available in the official BYTOM repository](https://github.com/Bytom/equity/tree/master/compiler/equitytest) -- I've changed the name of some variables for readability's sake:
```
contract LockPosition(expirationBlockHeight: Integer,
			saver: Program,
			saver_key: PublicKey) locks lockAmount of lockAsset {
	clause expire(sig: Signature) {
		verify above(expirationBlockHeight)
		verify checkTxSig(saver_key, sig)
		lock lockAmount of lockAsset with saver
	}
}
```

As you can see, it's simple enough.
You can lock an amount of an Asset with it (BTM or anything else) and it will keep it locked until a certain block height has passed, and you've provided a suitable signature (same one as the one during Deployment).

So we've got:
**Parameters**: `expireBlockHeight` of type: Integer, `saver`of type: Program and `saver_key`of type: PublicKey
**Clauses**: `expire()`
**>> `expire()` clause parameters:** `sig` of type: Signature.

> ### SOME RESTRICTIONS APPLY HERE!
> Parameters of type: Signature **CAN ONLY EXIST AS `Clause` parameters, not `Contract` parameters**. You can probably understand why:
> Signatures are only exist when you're running a contract *clause*, which means you're performing a transaction. Signatures during contract deployment make no sense.
> 
> Instead, if you want *to specify owners to use in your clauses, during your `Contract` parameters, use variables of type `PublicKey`.


## <a id="section2"></a> Section 2: Compile your Smart Contract

We now need to compile our code into a form that is understandable by the **BYTOM Virtual Machine (BVM)**.
Therefore, we need to transform our Smart Contract into BVM **operation instructions (OP_CODES)** -- the process described in the docs as *Compiling* the contract.

In this step, we also need to fill in (*instantiate* is the word BYTOM uses in its documentation) the Public Key needed for the `saver_key` parameter. Makes sense, right?
When you're compiling something, it needs to be ready before deployment, and specifying **WHO** is the beneficiary of the contract needs to happen **in this step**.

You can do that either by feeding the Smart Contract code in the **BYTOM API** (which is active when you're running a BYTOM node, either by running your wallet or running an instance of `bytomd` or `bytomcli`) or by feeding it into the **standalone Equity compiler tool**.

I personally prefer using the API because I'm always running an instance of `bytomd` while developing, and it's easy enough to feed a JSON payload to it via `curl POST`, but I'll do both methods here so you can compare the results.

### 2.1 Compiling through the BYTOM API (while running a node):
First of all, let's look at what we need to compile and instantiate our `LockPosition` smart contract:

 - An `ExpirationBlockHeight` integer. That's easy, let's say we want our assets to be able to be unlocked after height `215000` -- At the time of writing this, the BYTOM Mainnet is at height: `214753`.
 - A `saver` , a Program hash to actually release the assets towards.
 - A `saver_key`, a Public Key that will correspond with the `saver` Proram hash (these are 1-to-1 relations, let's not mess with them).

So we need a `PublicKey + Program` pair that we **own and control**, if we want to have future access to our assets. Luckily, the API's `create-account-receiver` function produces exactly that! [Check out its reference](https://github.com/Bytom/bytom/wiki/API-Reference#create-account-receiver).

So:
 - Get your **account ID** from `Accounts -> View Details`. You can also get these programmatically, but for the sake of convenience, let's not overcomplicate things here.
 -  Create a payload file that we're going to use as a **prepared payload** for our curl request, *so we don't write everything single-line line in the command line!* I'm making a **crate-account-receiver.json** file that contains:
    ```
    {
       "account_id" : "0R8D5C17G0A02"
    }
    ```
    Of course, plug your own ID here!

 - while running a node, send the following curl POST request to the API (which is listening on `localhost:9888`:
    ```
	curl -X POST localhost:9888/list-pubkeys -d @/path/to/list-pubkeys-payload.json
    ```
**Reply**:
```
{
  "status": "success",
  "data": {
    "root_xpub": "b303867c51874797dc1d3071b87b4650028326894726d3abc565331555702f557f6f18ece8ece1079a776a994d624f4b956f99b5afe241043336b2413834b842",
    "pubkey_infos": [
      {
        "pubkey": "56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7",
        "derivation_path": [
          "2c000000",
          "99000000",
          "01000000",
          "00000000",
          "01000000"
        ]
      },
      {
        "pubkey": "98e095d8fe54f7513cefe0f624eb71dd3cd16650dae31ef22aaec95aac33e683",
        "derivation_path": [
          "2c000000",
          "99000000",
          "01000000",
          "00000000",
          "02000000"
        ]
      },
      {
        "pubkey": "821c8038ebb1b140756919834a1f6ef3b41f9f4d702a1941ffb9d47e680a6db8",
        "derivation_path": [
          "2c000000",
          "99000000",
          "01000000",
          "00000000",
          "03000000"
        ]
      }
    ]
  }
}
```
> #### NOTE:
> JSON replies in the API will gradually get larger as we move on, and `bash curl` returns them
> as a single line. **I recommend routing the output into an output.txt file**
> so you can let your favourite text editor beautify/indent the results.
> Just do `curl -X POST localhost:9888/list-keys >> output.txt` to keep pushing replies
> in a file so you can keep track of them and organize your workflow.

***Success!*** These are the children public-keys of our root public key, our xpub. We are the owners and controllers of all of these.
Pick any pubkey from the `pubkey_infos` array that you like. I usually go with the first child-pubkey.
***Be careful***, your `xpub` is considered to be sensitive, so don't leak it.

So let's use the first child-pubkey as the `saver-key` for the compilation of our `LockPosition` Smart Contract. Write the key down, **along with its derivation path**.
```
{
  "pubkey": "56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7",
  "derivation_path": [
     "2c000000",
     "99000000",
     "01000000",
     "00000000",
     "01000000"
   ]
}
```

Now let's create the **Compilation payload**, using the pubkey and program hash (above) as the initialization parameter, before actually sending the Compilation request. Let's create a **compilation-payload.json** file, which contains:

# EDIT EVERYTHING
