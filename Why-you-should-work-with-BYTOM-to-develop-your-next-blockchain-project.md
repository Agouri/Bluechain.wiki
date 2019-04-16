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

## <a id="section1"></a> 1 -- It does Smart Contracts, and it does Smart Contracts well
The first obvious advantage for a dev is the ability to have programmable routines on the chain, Smart Contracts. BYTOM isn't the only chain to offer Smart Contract capability, but it does it well. *Really* well.

First of all, Equity (the language you write BYTOM Contracts in) is elegant and intuitive. It's a high-level language,  which means it remains generalized enough to be readable even by non-programmers.
There's a Biologist and a Mechanical Engineer working on my Bluechain project. Both of them, with minimal programming background, are able to instantly understand and take in the basic workflow of our Smart Contracts.

Secondly, the functionality of Equity itself is powerful. You can conditionally lock & unlock assets, re-lock them using the same or other contracts, and simulate storage and payloads -- I haven't read or written proof myself of Equity being [Turing-complete](https://en.wikipedia.org/wiki/Turing_completeness), but I strongly suspect it is.
Therefore, it's a tool that can accomodate any conditional transfer logic you might need for your own Project.

## <a id="section1"></a> 2 -- Simple and painless Multi-asset capability

You can define, issue and start transferring your Custom Assets on the chain within minutes -- programmatically or through the UI Interface of the node.
This is one of the major advantages of BYTOM, and allows you to **fully tokenize every needed real-world asset in your project** and create a realistic digital representation of the problem you're trying to solve.

I cannot overstate how important this is. In my project, we ended up using an additional 4 Utillity assets just for the convenience of it, eliminating the need of too many supporting code systems to parse and deduct info from the chain -- we could do some of that stuff *directly on the chain, using a Custom asset*.

## <a id="section3"></a> 3 -- It's blazing fast, even for a PoW chain
Rarely will you have to wait more than `30~40s` for a Transaction confirmation on the Mainnet, even less while you're on the TestNet. With a block-generation-time of `2m20s`, the chain can handle anything you could throw at it -- and there haven't been any major bottlenecking events yet.

> ### 3.1 -- Concerned with speed? Use the Sidechain!
>  BYTOM utilises sidechains -- helper chains that are designed to relieve load from the
> Main chain, and are pegged (*work together*) to it. Sidechains handle
> mirrored mainchain assets, or can have their own specialized ones --
> and of course, you could still define your own assets in it.
> 
> For more info on it, check out [Vapor -- the BYTOM Sidechain](https://github.com/Bytom/vapor).

## <a id="section4"></a> 4 -- The BYTOM API is an one-stop solution during every stage of your workflow

Seriously, the BYTOM API is your best friend.
Its functions range from getting simple details about a `Transaction` object to listing full pubkeys and children keys for an account, producing and decoding `Program` hashes and Smart Contract `UTXO`s, signing and broadcasting batches of transactions, anything you might need.

Additionally, apart from using your JSON request tool to talk to the API, BYTOM also maintains a [Java SDK](https://github.com/Bytom/bytom-java-sdk) and a [JS SDK](https://github.com/Bytom/Bytom-JS-SDK), and  the BYTOM Community maintains **SDKs in a myriad different languages (including Python, Ruby and PHP)**, as well as an **Equity Contract IDE** -- [Check it out](https://github.com/Bytom-Community).

## <a id="section5"></a> 5 -- BYTOM is very lively -- undergoes constant development and improvement

BYTOM updates and improves constantly. What the company is working on is communicated weekly, in full detail. Commits and pushes on their repo happen every day.

Take a look at their [Medium](https://medium.com/@Bytom_Official) and [Twitter](https://twitter.com/bytom_official?lang=en), to see for yourself.
The project buzzes with life, and it feels **safe** to develop on a blockchain that constantly moves forward.

If you can read Chinese, check out [news.8btc.com](https://news.8btc.com), one of their other lively dev & general-purpose communication channels.

## <a id="section6"></a> 6 -- Official BYTOM Devs are amazingly helpful
The coders and repo maintainers behind BYTOM are incredible people in general.
Are you stuck somewhere in your code? Want to ask about how a specific aspect of BYTOM works? Write up an Issue and ask for help.
[I've opened a ton of issues across many official BYTOM repos](https://github.com/Bytom/bytom/issues?utf8=%E2%9C%93&q=is%3Aissue+author%3Aagouri), and none of them have went more than 1-2 days without receiving a reply from some head dev. Many a times they would follow up with me to see if I understood things correctly, or would hit me up on discord to expand on my issue.

This shows to devs like me that the people and programmers of BYTOM are **confident** in what they do. They want to spread the *knowledge* of what they do to other people. This also instills confidence in me, it lets me know I'm not alone in the difficult task of developing my project -- and that if I ever need help, **BYTOM's people are willing to lend a hand**.

Half of programming is discussing the design anyway :)

## <a id="section7"></a> 7 -- There's always open Bounties and Rewards for improvements

## <a id="section5"></a> X -- Lots of wallet/node types for your users

A big part of building your project is having multiple paths of reaching your end-users, no matter what platform they're on.

BYTOM sports a full array of multi-OS desktop, Android and iOS wallets - full or spv ones.

## <a id="section5"></a> 9 -- The team of BYTOM has an *admirable* vision -- and it shows through their actions

> ### About the author:

