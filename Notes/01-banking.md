# Banking

## The FinTech Ecosystem

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-1.jpg"/>
</p>

> FinTech Ecosystem (Gartner): the center box is "Within Financial Services," where incumbent banks connect to the world through customer APIs, API management, and partner and supplier APIs, forming an ecosystem. Around it are the seven core financial service categories, each with the fintechs going after it. Account Services: Number26, Hello bank!, Atom, Osper. Savings: Digit, Moven, Vaamo. Payment & Transfers: Fiserv, Alipay, Ripple, Global Payments, Venmo. Loans: Funding Circle, LendingClub, SoFi, Zopa. Mortgage: LendInvest, Landbay. Investment: Wealthfront, Tradier, FutureAdvisor, Nutmeg. Financing (Corporate): iwoca, Kabbage, CircleUp, PayPal. On the right are two groups outside banking. Outside Financial Services (Google, Apple, Facebook, Amazon) set the standard for the customer journey, so customers expect banking to feel as easy as those apps. Business Model Innovators (Uber, Airbnb) show how a whole industry can be rebuilt around a new way of delivering the same service. The same diagram comes back on the "relationship between traditional bank services and Fintech" slide.

## Purpose Of A Bank

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-2.jpg"/>
</p>

> Trust (Investopedia): a fiduciary relationship where the trustor gives the trustee the right to hold title to property or assets for the benefit of a third party, the beneficiary. The picture shows one hand passing a house to another. This is the slide's answer to "What is the purpose of a bank?" People hand their money to a bank because they trust it to hold and use it on their behalf, which is why the next slide calls savings, payment and transaction processing, investing, and lending the four "trusted" core services of traditional banking.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-3.jpg"/>
</p>

> Public security and trust are fundamental: deposits at commercial banks are insured by the FDIC (Federal Deposit Insurance Corporation), and deposits at credit unions are insured by the NCUA (National Credit Union Administration), a U.S. government agency. The speaker notes stress that both are equally safe, and that if people don't believe banks are safe, they won't do business with them. The logos show the old $100,000 limit. Today the standard limit is $250,000 per depositor, per insured bank, per ownership category, made permanent after the 2008 financial crisis.

## Legacy Banking Technology

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-4.jpg"/>
</p>

> Mainframe Bank Loan Management System: during the day, loan requests come in as COBOL transactions in the CICS region (IBM's transaction server). Each request is appended to a file, and the files are uploaded to the batch region every 5 minutes. Nothing is actually decided yet. At night, COBOL batch jobs running on VSAM and DB2 merge all the files, sort them, enrich each request with credit history, and apply the risk configuration. Then they update the loans (rates, validation), keep a copy of any unprocessed records, and write GDG files (Generation Data Groups) as a long term audit trail. Every week the GDG files are archived to tape. The icons along the bottom are the file types in the pipeline: EBCDIC (the mainframe's character encoding), merged, sorted, enriched, indexed sequential, DB2, GDG, tape, and iterative process. The orange text is the takeaway: this is why traditional banking services were very slow. A loan request sits and waits for the nightly batch instead of being processed in real time.

## APIs

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-5.jpg"/>
</p>

> Business Model Platform: the slide title is "The Internet Changed Everything and API's were the key." The bank's APIs are the foundation at the bottom. On top of them sits a Marketplace with three kinds of products. Built by the Bank: deposits, loans, payments. Built by Partners: smart current account, digital advisor. Integration With Partners: fintechs, blockchain, other industries. An Ecosystem Portal feeds into the marketplace, and Other Partners plug in from the side. Above the platform are the ecosystems that use it (smart machines, employees, customers, partners, marketplaces and exchanges), and they all reach down to the APIs. The idea is that APIs turn the bank from a closed system into a platform that anyone can build on.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-6.jpg"/>
</p>

> APIs Extend the Reach of your Business: Your Company exposes one API, and that single API reaches every channel at once: web apps, tablets, gaming consoles, mobile devices, smartphones, connected cars, connected appliances, websites, enterprise apps, and partners. Instead of building a separate integration for each channel, the bank builds the API once.

## FinTech Business Models

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-7.jpg"/>
</p>

> Fintech Business Models vs Traditional Banking: fintechs are sorted into the three C's based on the role they play in relation to the incumbent financial services firms. Complementor (blue, puzzle pieces): only works alongside a financial services firm and can't be used by itself. Digital wallets like Apple Pay and PayPal are useless without the bank cards stored in them. Catalyst (orange, one person helping): helps financial services firms compete in fintech markets. Catalysts are TSPs (technology service providers), including pure play fintech vendors and traditional TSPs that sell fintech products to banks, like Fiserv. Competitor (green, two people fighting): vies for the same business as the banks. Competitors offer substitute services that can differ in attributes, usage, distribution, or back end operations, so they create a risk of permanent business loss for incumbents. Examples are the robo-advisor Wealthfront and the neo bank Chime.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-8.jpg"/>
</p>

> New Banking Models have emerged because of FinTech: three models, each with one example. Neo Bank (Chime): an upgraded, updated version of a traditional bank that does not hold a banking license, so it partners with licensed banks to hold deposits. Challenger Bank (Ally Bank): a real bank that competes with the national banks but has no physical branches. I-Bank (Secco): offers some bank-like services, but its main revenue comes from data monetization rather than fees and interest. The quickest way to tell them apart: no license (neo bank), license but no branches (challenger bank), and money from data (I-bank).

## Technology Adoption

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/2-9.jpg"/>
</p>

> Technology Adoption Curve: this is Gartner's Hype Cycle for customer service and support technologies (as of July 2018), used to show that the technology curve directly impacts fintech adoption. A new technology shoots up to a peak of inflated expectations (360 degree view, IoT for customer service, customer engagement hub). It then falls into a trough of disillusionment when it doesn't deliver right away (virtual customer assistants, speech analytics, enterprise feedback management). Next it climbs a slope of enlightenment as real uses appear (cloud based customer engagement center, social for CRM). Finally it levels off at a plateau of productivity where it's mainstream (work at home, customer engagement center workforce management). Each dot's color shows how long until it reaches the plateau: gray is less than 2 years, light blue is 2 to 5 years, dark blue is 5 to 10 years, and a yellow triangle is more than 10 years. For banks, technology near the plateau is a safe bet, while technology at the peak is mostly hype.
