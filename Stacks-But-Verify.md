This is designed to be a community driven effort to add notes on current risks of tokens and protocols in the Stacks ecosystem.

**Crypto is risky.** No two ways about it.
But there are always a way to understand and mitigate your risk when playing around.

This wiki is aimed to provide information on the risks that existing on any type of crypto, but also in how to identify projects and tokens that have design decisions made with decentralisation and community in mind, and also to highlight existing protocols that are walking on the opposite direction.

# TRUST
Certain level of trust is needed on any real life scenario... you need to trust a bus driver to drive the bus, your bank to keep your money safe, you doctor to tell you the truth, so on and so forward.
 
Crypto is no different. You need to trust the counter-party. 
But how can we break down the different types of trust that are out there and surface that in our humble Crypto space?

## Institutional Trust
In the real world, this is the most common type of trust.
You don't need to trust every restaurant owner to do the right thing, you'll look for the certifications on the door and trust your health and safety department to do their jobs properly. It's a trust-by-proxy type of situation.

In the Crypto space, this is expressed by audits from reputable companies and partnerships with larger players. People will easily buy something from Binance or Coinbase, for e.g., cause they trust Binance to do their due diligence. 

To translate that into a real scenario, here are a few steps you can take to analyse any protocol:
### 1. From the main protocol page, how hard it's to find the Audits?
Open the main page, "Cmd+F" "Audit". 
Does it highlight a badge or take to a gitbook or sorts? Great! Dive into it.
No direct reference of audit? No institutional trust.

### 2. Is the full report published? 
Ok, that's the next step: Let's assume they have a badge saying the protocol is audited, but is the full report public?
Sometimes there's a public PDF from smaller components that were audited 2 years ago, while the current active version is not published (or not audited?) while the protocol just kept the badge. 

We of course understand that sometimes you need to execute the recommendations from the Audit, but the public version should include all contracts currently in used by the mainnet version of the App.
The more transparency the better.

### 3. Are there pending actions or suggestions?
An Audit is never a once and done exercise... it's a kick-off for improvements. Ideally you want to see comments around any suggestion made by the auditors.

### 4. Terms of use
This one is also a good hint.
Is the protocol a true P2P DEX or are they providing services? Is so, are they liable for any assets on their custody?


## Reputational Trust
Ok, let's say you are either satisfied with the Institutional Trust (or with the lack thereof), moving to Reputation.
This is usually the simple one to explain: do you trust the guys behind the counter? 
Is it a DOXXED team that's grinding forever and has never exploited the community?
Do they have on-chain history?

Reputational Trust is complicated to gauge, as this is probably one of the vectors scammers use most.
In short: **Don't Trust, Verify.**


## Operational Trust
Here is where things can get heated. Let's say you trust someone, but do you trust them to code what they are promising?
Are there any proper developer behind the scenes or is just some high-skilled marketer using ChatGPT?

Then of course, there are degrees to it according to the complexity of what's being build.
You don't necessarily need to have a tech genius to create a NFT contract or a launchpad for SIP-010 tokens, but add Bitcoin script or more advanced DeFi concepts and things can get real messy real fast.

### 1. Do I trust this team to delivery at the highest level?
Sure they know how to talk on spaces, but do they know how to code?
Do they have enough runway to keep the lights going and not treat this as a side project?
Have the team pivoted in the last year and left users in the dark? 

All relationships need trust. As in life, better ask the questions before committment.

### 2. Do they have enough money to have a full time staff as a caretaker?
After a smart-contract is deployed, most of the applications become service providers. 
Does the team have enough experience leading with live customer facing applications?
What's their defence strategy? If there's a loss, is that your loss or a protocol loss?


### 3. Do they have decent response time on discord/console support tickets?
Another side effect of being a service provider is that not everyone will be happy all the time.
And that's ok, things go wrong. 

How does the team deal with it? Have you ever open a ticket or spoken to someone who had a problem with them before?
Do they put the protocol before the users or made everyone whole?

# VERIFY
Ability to verify is the beauty of Crypto!
If the protocol or product you are interacting is fully _onchain_, there's no trust needed! 
Clarity code will execute what was written to do. Always. 

Problems will arise when:
## 1. Not everything is onchain:
This one can be hard to identify, but it's always worth checking the docs and understand how the money flows and what steps will happen offchain. 

There are certain tasks (such as cross chain bridges) that will always require certain level of trust.
But there's also an intent for simplicity and decentralisation vs control and centralisation that can be analised.

For example:
- are they bridged tokens free of admin functions?
- are they transparent on their processes?
- is there a way of verify on chain the validity of the off chain steps?

There's always a way to be more transparent.

## 2. Heaps of admin function:
Moving to another example, a DEX swap function.
Certain tasks are necessary to have an admin, such as setting % fees (or price for a stable coins).

But here is a list of tasks for you to ask your favourite DEX before using their platform, so you understand your risks:
- Can you move user funds (or automatically migrate LPs)? 
- Can you stop/start trading on your contract? 
- Can you ban wallets from trading? 
- Can you limit or flag transactions of higher amount for a review?


## 3. Dynamic calls:
Ok, this one may be debatable, but happy to be proven wrong.
Clarity is not designed for dynamic calls. 
It is a non-Turing-complete language, and that's a safety feature.

There are workarounds and some of them in use by DEXes and DAOs, to allow more flexibility in their operation.
This will always came with a security tradeoff attached to it. 

## 4. Where is the yield coming from?
This is a good one.

For my simple mind that always seek to classify, good projects in Crypto either DERIVE value or CREATE value.
- Derived value:
Bitcoin derives value from energy;
STX derives value from the Bitcoin burned in the POX;
Memecoins derive value from attention (and limit/anchor that using STX);

- Created value:
Art creates value;  
Equity tokens are onchain representation of created value;

Then, borrowing and adapting words from the past:
"All good projects are alike, each bad project is bad in its own way"

If the project is not CREATING or DERIVING value, you are most likely getting rekt. 
(many ways that can happen... to elaborate "rob Peter to pay Paul" pyramid models, imaginary baseless tokens (points, energy, eggs) to traditional rug-and-pull.
