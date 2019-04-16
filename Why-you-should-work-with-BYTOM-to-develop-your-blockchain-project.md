![](https://i.imgur.com/Kzsv5Mr.png)
### Introduction:
Designing a blockchain project, drafting its logic and usecase is one thing.
Deciding which Blockchain network is suitable to your needs, to *actually develop the project*, and which one can better be the host and backbone of your implementation, is an entirely different thing.

I've been programming on blockchains for the past 3 years, and through my projects I've experienced this process of *deciding* which blockchain can better serve me, as a developer.
I've explored and worked on different blockchains for developing (Bitcoin, NEO), writing down its **specific advantages**, the tools it provides for developing, as well as their progress since their start, and their future plans.
I also measure the *maturity* of the blockchain system, how it handles difficulties that arise during its development process, how they choose to solve them, how open they are during this whole procedure and how close they choose to be with their community.

For the reasons above, my project [Bluechain](https://bluechain.tech) has been using BYTOM as its backbone for a full year now.
I've used their toolbox extensively, I've communicated with the BYTOM team a lot and even met them in person during the BYTOM DevCon in Hangzhou, in November 2018. That helped me form a *solid opinion* on their practices.

In this article, I am going to write down my analysis of BYTOM's advantages, and my reasoning behind the fact that ***you should really, really consider BYTOM to develop your blockchain project***.

*Keep in mind that this article is not sponsored in any way, and nobody is forcing me to write it. The analysis below is my truthful, honest opinion behind my choice to use BYTOM.*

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
