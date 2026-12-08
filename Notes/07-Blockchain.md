# Blockchain

## Blockchain Basics

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-1.jpg"/>
</p>

> Blockchain Concepts: picture a spreadsheet copied thousands of times across a network of computers. The network regularly updates that spreadsheet, and every update needs the computers to agree first, which is called consensus.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-2.jpg"/>
</p>

> What's a Blockchain Network Look Like?: in a client server network every device goes through one central server. In a peer to peer (P2P) network, which is what a blockchain uses, the computers connect to each other directly and there is no central server.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-3.jpg"/>
</p>

> How It Works Without the Hype: start with blocks of data, each holding a batch of transactions (for example, Thomas sends David 10 BTC). Then chain them: the hash (signature) of block 1 is added to the data of block 2, so changing an old block breaks every block after it.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-4.jpg"/>
</p>

> More About Hashing: hashing turns an input of any length into an output of a fixed length. It is a one way function, so the hash cannot be decrypted back into the input. A hash works like a signature for a text or data file.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-5.jpg"/>
</p>

> Blockchain Key Concepts: (1) Distributed or decentralized: no central operator, and participants share a common protocol. (2) Consensus mechanism: all validators agree on the rules for executing transactions. (3) Immutability: executed transactions cannot be reversed, so dispute rules are set in advance. (4) Interoperability: a blockchain can connect to other apps and ledgers, including private company and government ones. (5) Traceability based on identity: digital signatures authorize and verify participants and counterparties. (6) Cryptographic security: advanced cryptography protects the information.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-6.jpg"/>
</p>

> What is a Distributed Ledger?: the properties of distributed ledger technology (DLT) are programmable (smart contracts), distributed (every participant has a copy), secure (records are individually encrypted), immutable (validated records cannot be changed), anonymous (participants are anonymous or pseudonymous), unanimous (all participants agree each record is valid), and time stamped (every transaction gets a timestamp).

<br>

## Industry Use Cases

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-7.jpg"/>
</p>

> Deployment by Industry: in Gartner's 2019 CIO Survey, financial services led blockchain deployment at 18%, followed by services (17%), transportation (16%), utilities (15%), insurance (14%), and telecom (12%). Healthcare providers were last at 4%.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-8.jpg"/>
</p>

> Use Case by Project Phase: payment and settlement had the most blockchain projects, followed by provenance and asset tracking. Most projects were still at the proof of concept or pilot stage rather than live in production (Gartner, 2020).

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-9.jpg"/>
</p>

> Food Supply Chain: a pork supply chain on blockchain. The farmer registers the item, the producer verifies the mass balance, the distributor delivers it, and the retailer sells it. Each physical step has a matching QR code record on the blockchain, so the consumer can scan the package and trace it back through the whole supply chain.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-10.jpg"/>
</p>

> Blockchain for Credentialing: (1) the university issues a certificate, (2) the certificate is hashed, and (3) a digitally signed transaction is sent to the network. (4) The student gets the certificate and (5) shares it with an employer. (6 to 8) The employer scans its QR code and checks it against the blockchain, and (9) the credential is verified or refuted. An accreditation body runs the permissioned blockchain, and observers can see the records.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-11.jpg"/>
</p>

> Blockchain in Finance: financial institutions use it for FX settlement, cross border payments, loan settlement, and collateral management. Regulators use it for compliance reporting, Basel III, and KYC/AML. Operations teams use it for client onboarding, intercompany settlement, and securities agreements as smart contracts. Individuals use it for crowdfunding, virtual identity, credit scoring, remittances, and P2P lending.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-12.jpg"/>
</p>

> Disaster Recovery Grant: drones scan the disaster site and send damage data to an AI hub that assesses it. That data goes into a smart contract that automatically sends grant bids to contractors on a disaster recovery marketplace. The bid price is set and contracted automatically, and a smart escrow makes sure contractors deliver before they are paid.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-13.jpg"/>
</p>

> Social Benefits Distribution: a welfare applicant applies, and their digital identity is verified. Eligibility smart contracts decide the benefit amount and where it can be spent, and the government office issues benefit tokens to a wallet that works at local food stores. Spending is analyzed in real time, and buying healthy food triggers a smart contract that adds healthy eating tokens to the wallet.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-14.jpg"/>
</p>

> Digital Identity Management: an issuer (DMV or tax office) cryptographically signs identity attributes and registers proof on the blockchain with a DID. The citizen keeps the encrypted claims (driver's license, legal name, date of birth) in a private off chain wallet on their device. A verifier (bank or hospital) receives the signed claims and checks their integrity against the blockchain.

<br>

## Crypto

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-15.jpg"/>
</p>

> Crypto: Bitcoin launched in January 2009. In January 2020 the IRS changed Form 1040 to ask about cryptocurrency. Over 138 million tax returns were filed in the US for 2018, and an estimated 8 to 14% of US taxpayers own crypto.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-16.jpg"/>
</p>

> What Is a Distributed Ledger and the Bitcoin Blockchain?: a distributed ledger is a growing list of cryptographically signed, irreversible records shared by everyone in a network. Bitcoin is the only proven decentralized protocol for this kind of ledger: transactions are grouped into blocks, validated by consensus, and spread across the network, and each block is chained to the one before it. Some ledgers also let transactions run code for automatic actions.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-17.jpg"/>
</p>

> CFOs' View of the Future of Digital Currencies: in a Deloitte survey, 41% of CFOs agreed that using digital currencies for business will substantially increase over the next 3 to 5 years. Only 18% expected the same for the euro as a trading currency, and 38% for the renminbi.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-18.jpg"/>
</p>

> Institutional Trading Dominates Crypto Markets: monthly crypto trading volume took off in 2021, peaking above $1 trillion a month. Most of that volume came from institutional trades of $1 million or more, not retail traders.

<br>

## USD Coin

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-19.jpg"/>
</p>

> US Dollar Coin: USD Coin (USDC) is a stablecoin pegged to the US dollar, and each token is backed by the same amount of US dollars held in reserve.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-20.jpg"/>
</p>

> What Is USD Coin (USDC)?: USDC is a digital dollar. Stablecoins are cryptocurrencies pegged to another asset, and here that asset is the US dollar. Circle (a peer to peer payments company) and Coinbase launched USDC in 2018, and the Centre consortium was set up the same year to manage it. New USDC is minted when people buy it and removed from circulation when people sell it back for dollars.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-21.jpg"/>
</p>

> USDC Features: it is backed by reserves of cash and short term Treasuries held in separate accounts and regularly checked by independent accounting firms. It keeps a 1:1 peg with the dollar, which makes it useful for international payments, as a hedge against crypto volatility, and in decentralized finance (DeFi). It works on Ethereum, Solana, and Polygon, and Circle's focus on compliance makes USDC look safer than some competitors.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-22.jpg"/>
</p>

> The GENIUS Act: Guiding and Establishing National Innovation for U.S. Stablecoins, signed into law on July 18, 2025. Issuers must hold 1:1 reserves in low risk assets like short term Treasuries and cash, with the reserves audited and published monthly. Issuers cannot reuse reserves for other investments (non rehypothecation) or pay interest on stablecoins. They must follow the same AML, sanctions, and KYC rules as banks, holders get priority over other creditors if an issuer goes bankrupt, and the act spells out which federal and state regulators oversee which permitted payment stablecoin issuers (PPSIs).

<br>

## Stablecoins And Tokenized Deposits

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-23.jpg"/>
</p>

> What Type of Digital Currencies Are There?: (1) Cryptocurrency: decentralized and recorded on a public, transparent blockchain. (2) Stablecoin: issued on a blockchain and pegged to a stable value, usually the US dollar but also other currencies or assets like precious metals. (3) Central bank digital currency (CBDC): a country's currency issued digitally by its central bank, either replacing or alongside physical cash, and backed by the government's reserves.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-24.jpg"/>
</p>

> Stablecoins: digital assets built to hold a stable value, usually pegged to a currency like the dollar, combining blockchain with the stability of regular money. To create one, a user deposits $1 with an issuer like Circle, which keeps the dollar in reserve and mints a stablecoin backed by it. Once issued, stablecoins can be sent, traded, or used for fast, low cost payments on blockchain networks.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-25.jpg"/>
</p>

> USDC Creation Process: (1) a user deposits dollars on an exchange like Coinbase, (2) Circle puts the dollars in its reserves, (3) Circle mints USDC, and (4) sends it to the user or exchange. (5) Users and exchanges can swap USDC without asking Circle. To cash out, (6) a user deposits USDC on an exchange, (7) the exchange swaps it with Circle for dollars, (8) the dollars leave Circle's reserves, and (9) the USDC is burned on the blockchain. Benefits are fast and cheap payments, 24/7 transfers across borders, and access for anyone with internet.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-26.jpg"/>
</p>

> Tokenized Deposits: similar to stablecoins, but issued by regulated banks instead of private crypto companies. They are digital versions of regular bank deposits, so banks can still lend against them. They combine the safety of traditional banking with the speed of blockchain, and their benefits are being safe and regulated, FDIC insured, instant 24/7 transfers, and lower settlement risk.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-27.jpg"/>
</p>

> Comparing Tokenized Deposits and Stablecoins: tokenized deposits are issued by regulated commercial banks, backed by bank deposits, highly regulated, used for B2B payments, settlement, and treasury flows, and protected like regular deposits. Stablecoins are issued by fintechs or crypto firms, backed by fiat or short term securities, under newer and mixed regulation, used for retail payments, DeFi, and remittances, and often have little or no consumer protection. Both are fast and transparent.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-28.jpg"/>
</p>

> Market Landscape: the stablecoin market is about $300 billion (up 75% in a year) and is projected to reach $2 trillion by 2028. Tether (~$155 billion) and Circle (~$60 billion) are the top issuers, with newcomers PayPal (PYUSD) and Robinhood (USDG). Stablecoins move about $20 to 30 billion on chain each day, far above the ~$2 billion a day on JPMorgan's tokenized deposit network, JPM Coin (McKinsey, 2025).

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-29.jpg"/>
</p>

> Bank Revenue Insights: stablecoin issuers keep the yield on their reserves, which takes spread income away from banks, while tokenized deposits keep that yield inside the bank and protect its net interest margin (NIM). Deposits moving to stablecoins can squeeze bank margins, and smaller and regional banks are most exposed because they rely on spreads. Blockchain also cuts reconciliation and settlement costs, and banks can earn new fees by offering tokenization as a service.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-30.jpg"/>
</p>

> What This Means for Consumers: stablecoins give 24/7, low cost payments without a bank account, but carry more risk if the issuer fails or the wallet is lost. Tokenized deposits plug into the banking apps people already use and are FDIC protected, but only work if your bank offers them. Both allow real time payments, traceable transactions, and programmable automation like streaming pay.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-31.jpg"/>
</p>

> Benefits for Merchants: a better customer experience (works with digital wallets and POS systems, new reward and refund models, traceable transactions) and better business performance (lower fees, instant settlement for better cash flow, cheaper international payments). Credit cards cost 2 to 3.5% plus $0.10 and settle in 1 to 3 business days, ACH costs $0.20 to $1.50 and settles same day to 2 days, and wires cost $25 to $50+ and take hours to days. Stablecoins cost $0.00025 to $0.50 and settle in seconds to minutes, and tokenized deposits cost under $0.01 with instant (atomic) settlement.

<br>

## Blockchain And Bitcoin

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-32.jpg"/>
</p>

> Blockchain Core Concepts: (1) Network of computers: the base layer, linked through the cloud or VPNs. (2) Distributed ledger: a flat file of irreversible records. Node code runs and copies the ledger and pools proposed transactions, and it can even sit on existing databases as long as there are crypto signatures and immutability, which adds trust to an untrusted environment. (3) Consensus mechanism: validates transactions and adds records to the blockchain, usually for a fee. (4) Client: the interface for proposing and accessing value exchanges, which handles key storage and transaction monitoring.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-33.jpg"/>
</p>

> Where Does Bitcoin Fit In?: from the IMF (2016). Digital currencies represent value digitally. Those in legal tender are e money like PayPal, and those that are not are virtual currencies. Virtual currencies that cannot be exchanged for real money are game coins, and convertible ones can be centralized (WebMoney) or decentralized. Decentralized currencies that use cryptography to validate transactions are cryptocurrencies, like Bitcoin, Ripple, Litecoin, and Ethereum.

<br>

## Stablecoin Use Cases

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-34.jpg"/>
</p>

> Stablecoin Key Use Cases (Settlement and Payment): on chain settlement of traditional assets and digital assets (crypto, tokenized real world assets, security tokens). Cross border payments, including remittances, gig worker payroll, emergency payments, and transparent charity donations. Payment acceptance for online and retail commerce, Web3 and online games, and pushing card networks to lower interchange. Autonomous business, like machine to machine (M2M) payments, tracking AI agent transactions, and settling data exchanges (Gartner).

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-35.jpg"/>
</p>

> Retail CBDC Workflow: the customer's bank buys CBDC from the central bank through real time gross settlement (RTGS) and uses it to fund the customer's CBDC wallet. The customer pays a retailer wallet to wallet in CBDC and gets the goods, and the retailer's account is credited. The retailer's bank can then deposit the CBDC back with the central bank and withdraw money.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-36.jpg"/>
</p>

> USDC Offers Instant Clearing and Settlement: USDC payments can work offline. In a temporary offline payment, the payer's wallet drops from $100 to $85 after paying $15, but the payee only gets the $15 once back online. In an extended offline payment, money received offline can be spent again: Payer 2 starts with $5, receives $15 from Payer 1, and pays $20 to Payer 3. Every wallet resyncs its balance when it reconnects.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/12-37.jpg"/>
</p>

> Stablecoin Key Use Cases (Finance and Treasury): DeFi and liquidity pools (secondary market liquidity for tokenized real world assets, passive income, other sources of funds, and hedging against crypto swings and inflation in emerging markets). Supply chain finance (financing smaller suppliers, less counterparty risk, collateral management). On chain treasury (transfers between branches and subsidiaries, treasury management for companies and SMBs, fintech market entry, and payroll in emerging markets).
