# Compiling, deploying and running your BYTOM Smart Contract
### Introduction 
*This article will describe the basic methodology of writing your Equity contract, compiling it, deploying it on the BYTOM blockchain, then running some of its Clauses to unlock it.*
*The article might seem big, but it's neither complex or lengthy. There's a lot of pasted code that makes it seem longer than it really is!*

*Also keep in mind the **basic workflow** for Smart Contracts, during this guide:*

![smart contract workflow](https://i.imgur.com/gs9v8Qk.png)
### Table of Contents:
 1. [Write your Smart Contract](#section1)
 2. [Compile your Smart Contract](#section2)
 3. [Deploy your Smart Contract (lock an asset with it)](#section3)
 4. [Use your Smart Contract (unlock the asset previously locked with it)](#section4)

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

> ### SECTION 1 RECAP \###
> Everything here was pretty straightforward, I think. However, here's some thoughts behind some of our previous choices:
> Parameters of type: Signature **CAN ONLY EXIST AS `Clause` parameters, not `Contract` parameters**. You can probably understand why:
> Signatures are only exist when you're running a contract *clause*, because you're actually sending a transaction (an invocation transaction). Signatures during contract *deployment* make no sense.
> 
> Instead, if you want **to specify *Identities, Owners, Addresses* to use inside your contract**, do so in your **Contract parameters**, by declaring variables of type `PublicKey`.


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

You will also need this Public Key's **associated Program hash**. It's a *Pay To Public Witness Key Hash Program* hash, and you'll have to get it through the Web interface of your BYTOM node for the time being. I'm still trying to figure out a way to painlessly get both Public Key and generated Program in one Step.
So go to **`Accounts->View details->Addresses`** and find the *n-th* address, *n* being the order of the child Public Key that you picked -- in this example, we're using our first derivated address, so grab the **Program Hash** of the first Address.

In this case, the Control Program is `001495a1295d75c30c4addd38476b78d3b652016694e` for PublicKey: `56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7`.

Now let's create the **Compilation payload**, using the pubkey and program hash (above) as the initialization parameter, **before actually sending** the Compilation request. Let's create a **compilation-payload.json** file, which contains the contract code, and initializations for the 3 parameters:
`expiationBlockHeight`, `saver` and `saver_key`.

`compilation-payload.json`:
```
{
	"contract": "contract LockPosition(expireBlockHeight: Integer, saver: Program, saver_key: PublicKey) locks lockAmount of lockAsset { clause expire(sig: Signature) { verify above(expireBlockHeight)  verify checkTxSig(saver_key, sig) lock lockAmount of lockAsset with saver } }",
	"args": [
		{"integer": 250000 },
		{"string": "001495a1295d75c30c4addd38476b78d3b652016694e"},
		{"string": "56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7"}
	]
}
```
**Ready** to compile and instantiate the Smart Contract! Send it over to the API like so:
`curl -X POST localhost:9888/compile -d @/path/to/compilation-payload.json >> output.txt`

You should receive a (huge) succesful JSON reply:
```
{
  "status": "success",
  "data": {
    "name": "LockPosition",
    "source": "contract LockPosition(expireBlockHeight: Integer, saver: Program, saver_key: PublicKey) locks lockAmount of lockAsset { clause expire(sig: Signature) { verify above(expireBlockHeight)  verify checkTxSig(saver_key, sig) lock lockAmount of lockAsset with saver } }",
    "program": "2056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f716001495a1295d75c30c4addd38476b78d3b652016694e0390d0037410cd9f697b7bae7cac6900c3c251547ac100c0",
    "params": [
      {
        "name": "expireBlockHeight",
        "type": "Integer"
      },
      {
        "name": "saver",
        "type": "Program"
      },
      {
        "name": "saver_key",
        "type": "PublicKey"
      }
    ],
    "value": "lockAmount of lockAsset",
    "clause_info": [
      {
        "name": "expire",
        "params": [
          {
            "name": "sig",
            "type": "Signature"
          }
        ],
        "blockheight": [
          "expireBlockHeight"
        ],
        "values": [
          {
            "name": "",
            "program": "saver",
            "asset": "lockAsset",
            "amount": "lockAmount"
          }
        ]
      }
    ],
    "opcodes": "0x56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7 0x001495a1295d75c30c4addd38476b78d3b652016694e 0x90d003 DEPTH 0xcd9f697b7bae7cac6900c3c251547ac1 FALSE CHECKPREDICATE",
    "error": ""
  }
}
```

The important parts to keep here are the `program` field, and also take a look at the `opcodes` field. These are the translated instructions of our contract.

> ### SECTION 2 RECAP \###
> What did we do? We *compiled and instantiated* the Smart Contract, in essence we gave our logic to the compiler and received a set of instructions that *will work* according to this logic.
> 
> We made an **empty shell** of a smart contract that, when it holds assets, it will control them like we want it to, and will unlock them according to our conditions.

## <a id="section3"></a> Section 3: Deploy your Smart Contract (actually lock some assets)
Time to give something for the Smart Contract to hold onto, so it becomes useful.
In our example, assets transferred to the `LockPosition` contract will remain lock (the contract will return `FAIL` at any attempts to unlock it), until it receives an invocation transaction that is **(a)** signed by the proper address and **(b)** is received later than `expirationBlockHeight`.

We're going to **build, sign and broadcast** a transaction to send a `CustomAsset` to the contract.
This transaction will have a `GAS` expenditure (required), an expenditure of the asset itself, and we're going to denote who's going to control the assets as the transaction's output. Guess who -- the Program Hash of the contract, obtained previously! 

Let's create the `build-contractLoad-tx-payload.json` first:
```
{
  "base_transaction": null,
  "actions": [
    {
      "account_id": "0R8D5C17G0A02",
      "amount": 10000000,
      "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
      "type": "spend_account"
    },
    {
      "account_id": "0R8D5C17G0A02",
      "amount": 10000000000,
      "asset_id": "bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a823",
      "type": "spend_account"
    },
    {
      "amount": 10000000000,
      "asset_id": "bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a823",
      "control_program": "2056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f716001495a1295d75c30c4addd38476b78d3b652016694e0390d0037410cd9f697b7bae7cac6900c3c251547ac100c0",
      "type": "control_program"
    }
  ],
  "ttl": 0,
  "time_range": 1521625823
}
```
Some things to note here:

 - Plug in your own account ID and custom Asset hash, also your contract program hash, obtained previously.
 - All amounts have to be multiplied by `10^8`. This is how most blockchain transactions do decimals, they just represent them as integers. The actual amount, as you may imagine, is the number you see here divided by `10^8`.
 - I'm spending 1 BTM as GAS, which is probably too much but I'd like to be safe and have my tx confirmed.
 - I'm sending 100 of `CustomAsset`to the contract
 - The amount spent by me and the amount that ends up to the Contract has to match!

Make sure you have 1 BTM in your account, and go ahead and send the transaction over to the API:
`curl -X POST localhost:9888/build-transaction -d @/path/to/build-contractLoad-tx-payload.json >> output.txt`
If successful, we receive a **build transaction success reply** like this:
```
{
  "status": "success",
  "data": {
    "raw_transaction": "0701dfd5c8d50502015f015d6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80e1eb170101160014c1b1ea8ef38e313c5817623ff9f209646c86911b01000160015e6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a8238090dfc04a000116001495a1295d75c30c4addd38476b78d3b652016694e010003013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80b48913011600146c18bd93f068698c5e068300a30c2fadf378ba2100013dbd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa0250116001468f935f9390751c86a268fbd51bcb2bec1b4aa2b000177bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa02501502056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f716001495a1295d75c30c4addd38476b78d3b652016694e0390d0037410cd9f697b7bae7cac6900c3c251547ac100c000",
    "signing_instructions": [
      {
        "position": 0,
        "witness_components": [
          {
            "type": "raw_tx_signature",
            "quorum": 1,
            "keys": [
              {
                "xpub": "b303867c51874797dc1d3071b87b4650028326894726d3abc565331555702f557f6f18ece8ece1079a776a994d624f4b956f99b5afe241043336b2413834b842",
                "derivation_path": [
                  "2c000000",
                  "99000000",
                  "01000000",
                  "01000000",
                  "05000000"
                ]
              }
            ],
            "signatures": null
          },
          {
            "type": "data",
            "value": "2213c240bb0bfd9835fabf4ed169d0ab5d4bffe769ab7215c7b7c59d2be2f1da"
          }
        ]
      },
      {
        "position": 1,
        "witness_components": [
          {
            "type": "raw_tx_signature",
            "quorum": 1,
            "keys": [
              {
                "xpub": "b303867c51874797dc1d3071b87b4650028326894726d3abc565331555702f557f6f18ece8ece1079a776a994d624f4b956f99b5afe241043336b2413834b842",
                "derivation_path": [
                  "2c000000",
                  "99000000",
                  "01000000",
                  "00000000",
                  "01000000"
                ]
              }
            ],
            "signatures": null
          },
          {
            "type": "data",
            "value": "56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7"
          }
        ]
      }
    ],
    "fee": 10000000,
    "allow_additional_actions": false
  }
}
```
Pay attention to the huge `raw_transaction` field, as well as the whole `data` field in general. It contains everything. We're going to grab all of it, and sign it.

Now we need to ***sign*** this previous transaction, through the API's `sign-transaction` method.
Let's create our **`sign-contractLoad-tx-payload.json`**, which contains 2 fields: **our `password`, and the whole `data` field from the previous result, which is a `Transaction` object itself -- *We're literally copypasting the whole transaction object***:
```
{
  "password": "YOUR_PASS_HERE",
  "transaction": {
    "raw_transaction": "0701dfd5c8d50502015f015d6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80e1eb170101160014c1b1ea8ef38e313c5817623ff9f209646c86911b01000160015e6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a8238090dfc04a000116001495a1295d75c30c4addd38476b78d3b652016694e010003013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80b48913011600146c18bd93f068698c5e068300a30c2fadf378ba2100013dbd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa0250116001468f935f9390751c86a268fbd51bcb2bec1b4aa2b000177bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa02501502056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f716001495a1295d75c30c4addd38476b78d3b652016694e0390d0037410cd9f697b7bae7cac6900c3c251547ac100c000",
    "signing_instructions": [
      {
        "position": 0,
        "witness_components": [
          {
            "type": "raw_tx_signature",
            "quorum": 1,
            "keys": [
              {
                "xpub": "b303867c51874797dc1d3071b87b4650028326894726d3abc565331555702f557f6f18ece8ece1079a776a994d624f4b956f99b5afe241043336b2413834b842",
                "derivation_path": [
                  "2c000000",
                  "99000000",
                  "01000000",
                  "01000000",
                  "05000000"
                ]
              }
            ],
            "signatures": null
          },
          {
            "type": "data",
            "value": "2213c240bb0bfd9835fabf4ed169d0ab5d4bffe769ab7215c7b7c59d2be2f1da"
          }
        ]
      },
      {
        "position": 1,
        "witness_components": [
          {
            "type": "raw_tx_signature",
            "quorum": 1,
            "keys": [
              {
                "xpub": "b303867c51874797dc1d3071b87b4650028326894726d3abc565331555702f557f6f18ece8ece1079a776a994d624f4b956f99b5afe241043336b2413834b842",
                "derivation_path": [
                  "2c000000",
                  "99000000",
                  "01000000",
                  "00000000",
                  "01000000"
                ]
              }
            ],
            "signatures": null
          },
          {
            "type": "data",
            "value": "56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7"
          }
        ]
      }
    ],
    "fee": 10000000,
    "allow_additional_actions": false
  }
}
```

Check it out: The `transaction` field in this JSON is the same as the `data` field received as a reply from `build-transaction`, previously. Let's send this over to the API's `sign-transaction` method:

`curl -X POST localhost:9888/sign-transaction -d @/path/to/sign-contractLoad-tx-payload.json >> output.txt`

And once again, we receive a (huge) successful reply:
```
{
  "status": "success",
  "data": {
    "transaction": {
      "raw_transaction": "0701dfd5c8d50502015f015d6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80e1eb170101160014c1b1ea8ef38e313c5817623ff9f209646c86911b630240210a430b7f6b5617586362289e951459f58cf09f0d12d155cd95c148038641a039cdb81a178ccef5c244fdc1cb96b09448d34df53b97be2a4ac65bbac4fd7d0b202213c240bb0bfd9835fabf4ed169d0ab5d4bffe769ab7215c7b7c59d2be2f1da0160015e6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a8238090dfc04a000116001495a1295d75c30c4addd38476b78d3b652016694e630240dbe36cc174db1cb5d46b034a806ec2aac74f795a2669320bede685bdb096f75803f872c23eed7c816ed9dbdbee7fc168523d21082bf190839a40574a230186052056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f703013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80b48913011600146c18bd93f068698c5e068300a30c2fadf378ba2100013dbd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa0250116001468f935f9390751c86a268fbd51bcb2bec1b4aa2b000177bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa02501502056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f716001495a1295d75c30c4addd38476b78d3b652016694e0390d0037410cd9f697b7bae7cac6900c3c251547ac100c000",
      "signing_instructions": [
        {
          "position": 0,
          "witness_components": [
            {
              "type": "raw_tx_signature",
              "quorum": 1,
              "keys": [
                {
                  "xpub": "b303867c51874797dc1d3071b87b4650028326894726d3abc565331555702f557f6f18ece8ece1079a776a994d624f4b956f99b5afe241043336b2413834b842",
                  "derivation_path": [
                    "2c000000",
                    "99000000",
                    "01000000",
                    "01000000",
                    "05000000"
                  ]
                }
              ],
              "signatures": [
                "210a430b7f6b5617586362289e951459f58cf09f0d12d155cd95c148038641a039cdb81a178ccef5c244fdc1cb96b09448d34df53b97be2a4ac65bbac4fd7d0b"
              ]
            },
            {
              "type": "data",
              "value": "2213c240bb0bfd9835fabf4ed169d0ab5d4bffe769ab7215c7b7c59d2be2f1da"
            }
          ]
        },
        {
          "position": 1,
          "witness_components": [
            {
              "type": "raw_tx_signature",
              "quorum": 1,
              "keys": [
                {
                  "xpub": "b303867c51874797dc1d3071b87b4650028326894726d3abc565331555702f557f6f18ece8ece1079a776a994d624f4b956f99b5afe241043336b2413834b842",
                  "derivation_path": [
                    "2c000000",
                    "99000000",
                    "01000000",
                    "00000000",
                    "01000000"
                  ]
                }
              ],
              "signatures": [
                "dbe36cc174db1cb5d46b034a806ec2aac74f795a2669320bede685bdb096f75803f872c23eed7c816ed9dbdbee7fc168523d21082bf190839a40574a23018605"
              ]
            },
            {
              "type": "data",
              "value": "56dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f7"
            }
          ]
        }
      ],
      "fee": 10000000,
      "allow_additional_actions": false
    },
    "sign_complete": true
  }
}
```

Take note of the **`raw_transaction`** field -- We still have one final step here, to broadcast the transaction and let the network confirm it, through the API's `submit-transaction` method.

This is easily done in one line. We don't need to prepare a payload for this final small step. Get the `raw_transaction_field` from the step above (in this case: `0701dfd5c8d50502015f0...`) and just pass it like so:

`curl -X POST localhost:9888/submit-transaction -d '{ "raw_transaction":"0701dfd5c8d50502015f015d6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80e1eb170101160014c1b1ea8ef38e313c5817623ff9f209646c86911b630240210a430b7f6b5617586362289e951459f58cf09f0d12d155cd95c148038641a039cdb81a178ccef5c244fdc1cb96b09448d34df53b97be2a4ac65bbac4fd7d0b202213c240bb0bfd9835fabf4ed169d0ab5d4bffe769ab7215c7b7c59d2be2f1da0160015e6291f2d399bf5a60ebbc4ad204015968600e859cca8bad3ae6c3aa9bf1399c37bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a8238090dfc04a000116001495a1295d75c30c4addd38476b78d3b652016694e630240dbe36cc174db1cb5d46b034a806ec2aac74f795a2669320bede685bdb096f75803f872c23eed7c816ed9dbdbee7fc168523d21082bf190839a40574a230186052056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f703013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80b48913011600146c18bd93f068698c5e068300a30c2fadf378ba2100013dbd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa0250116001468f935f9390751c86a268fbd51bcb2bec1b4aa2b000177bd7ac31cb2a50619d104498a6f94f81dd917f8f76884495611c838668b14a82380c8afa02501502056dfddaf8553955a2396025c0c4c04c4a15204c1010dfc85668c47f6fef940f716001495a1295d75c30c4addd38476b78d3b652016694e0390d0037410cd9f697b7bae7cac6900c3c251547ac100c000"}' >> output.txt`

You should receive a basic success message back:
```
{
  "status": "success",
  "data": {
    "tx_id": "54f999606b6fbedab0babfc85f10994110b307aef99f53221fc5c2f4379b47ee"
  }
}
```
Our transaction is off :)
Check your node, you're going to have an unconfirmed, broadcasted transaction under the *Transactions* menu. Give it 30 seconds and it's going to get confirmed.
**Our contract is now loaded and locks an actual asset!**
![enter image description here](https://i.imgur.com/V3rz2NP.png)

> ### SECTION 3 RECAP \###
> We sent an asset from our account to the Smart Contract, so it actually has an asset to control and lock. That's the whole point. Note that the Smart Contract "lives" and is deployed on the BYTOM Blockchain at this point. It doesn't belong to either us or the end-user. We've achieved **trustlessess**.
> 
> Now, we'll move on to actually trying to unlock the Smart Contract by invoking one of its clauses, and see if it actually works.

## <a id="section4"></a> Section 4: Unlocking the asset being controlled by our Smart Contract (invoking its *Clauses*)
The final step is to actually use the Smart Contract and let it decide, as per its internal logic -- the one *we* gave it -- to unlock an asset or deny unlocking.

For that, 
