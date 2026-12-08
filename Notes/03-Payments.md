# Payments

## Focus Area

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-2.jpg"/>
</p>

> Payment Continued: the same Gartner FinTech Ecosystem, now with Payment & Transfers circled (Fiserv, Alipay, Ripple, Global Payments, Venmo). Classes 4 and 5 both focus on this box.

## Checks

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-1.jpg"/>
</p>

> A check world: the solid blue arrows are the flow of information and the dashed gold arrows are the flow of money. The information travels payer → payee → payee's bank → Federal Reserve → payer's bank. The money then travels back the other way, from the payer's bank through the Fed to the payee's bank and finally to the payee. The two flows take different paths at different times, so they're asynchronous. On the "good or bad?" question, it's mostly bad: the payee waits days for money, and a check can still bounce after it's been handed over.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-2.jpg"/>
</p>

> Traditional Check Processing: the numbers along the bottom of a check are the routing number (which bank), the account number (which account), and the check number (which check). The paper then makes a five step trip. (1) You deposit the check. (2) Your bank encodes and endorses it and sends it to the reserve bank in your region or a private clearinghouse. (3) It travels to the reserve bank or clearinghouse for the region where it was written. (4) From there it goes to the check writer's bank. (5) The check writer's bank deducts the amount and marks it paid. Physically moving paper is why checks take 2 to 10 days.

## ACH And Wires

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-1.jpg"/>
</p>

> Automated Clearing House (ACH): ACH replaced the checking system. It's electronic, run by both public and private operators (the Federal Reserve and The Clearing House), and carries the majority of non time critical payments. The pyramid shows dollar value in trillions: ACH credit transfers $90.54T, ACH debit transfers $54.76T, checks $26.83T, credit cards $3.16T, and debit cards $2.56T. Cards are used constantly, but ACH moves by far the most money.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-3.jpg"/>
</p>

> ACH world: the same picture as the check world, but the sender starts the payment from a computer and the ACH Network replaces the Fed in the middle. The information and the money now travel together along the same path, so the flow of information is much closer to the flow of money.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-4.jpg"/>
</p>

> Sending Remittances (ACH vs Wire): both move funds from bank to bank. ACH can take a few days (1 to 3), can send and request payments, is inexpensive or free, is more secure, and needs no human intervention. A wire is instant but can only send payments, costs $10 to $30 per transfer, has less protection, and is completed by bank workers.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-7.jpg"/>
</p>

> Why does money movement vary in speed?: ACH payments flow from the originator to its bank (ODFI), then to the ACH operator, which fans them out to the receiving banks (RDFIs) and recipients. They're batch processed, so they take 1 to 3 days. Real time payment networks (The Clearing House's RTP and the Fed's FedNow) are immediate. The example is a request for payment. John goes to the website of the company that billed him and sees the option to pay by card, ACH, or real time. He picks real time and selects his checking account. His bank sends a notification to his phone, and he approves the payment with his fingerprint in the bank's app.

## PayTech

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-5.jpg"/>
</p>

> PayTech value proposition: PayTech companies (PayPal, Venmo, WeChat) don't build new payment rails. They leverage the existing back end technology (ACH, cards) and revamp the front end. They invest more in UI/UX than banks, wrap the experience in easier devices, and let people pay with a phone number or email instead of account numbers. They also take over some authentication and security and use the data from their interface.

## Cards

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-7.jpg"/>
</p>

> How does a bank credit card work?: the transaction makes a loop. (1) The customer swipes the card at the merchant. (2) The acquiring bank or processor (Fiserv, FIS, Worldpay) handles it for the merchant. (3) The card network (Visa, Mastercard, AmEx) carries it to the issuing bank (Chase, Citi, Bank of America). (4) If there are enough funds or credit, the issuer pays the acquirer over the card network. (5) The acquirer confirms the payment arrived. (6) The merchant hands over the goods.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-6.jpg"/>
</p>

> Key players in payments value chain: there are five roles. Acquirers/processors (Square, Chase Paymentech, First Data, Worldpay) let merchants accept cards and handle authorization, settlement, and disputes. Card networks (Visa, Mastercard, Discover, JCB, UnionPay, STAR, Interlink, Elo) connect merchants and issuers and control the swipe fees. Issuers (Chase, Citi, Capital One, Barclays, ICBC) issue the cards, set terms, pay merchants, and collect from cardholders. Gateways (Adyen, Braintree, PayPal, Amazon Pay, Paysafe) securely connect the customer, the business, and their banks. ISOs/MSPs (Paywire, North American Bancard, Cayan) are third parties that sell or lease payment processing to businesses. Discover shows up as both a network and an issuer because it's both. The headline is how the slide frames it: interchange fees are paid by merchants and collected by card networks. (In reality, the networks set interchange and most of it goes to the issuer.) In Class 4 this slide was marked "Please cover if you have time," so it was covered properly in Class 5.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-3.jpg"/>
</p>

> Brief History of Credit Card: the credit card was invented in 1950, and credit checks were done manually over the phone. The slide lists 1956 as the FICO score, from Bill Fair and Earl Isaac (the slide spells it "Issac"). Technically 1956 is when Fair, Isaac and Company was founded, and the general purpose FICO score came later, in 1989.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-4.jpg"/>
</p>

> Embossed cards: older cards have raised numbers and letters because they were designed to be pressed onto paper, not read by a machine. Newer cards print them flat since everything runs through the chip, the magnetic stripe, or tap to pay.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-5.jpg"/>
</p>

> Original Credit Cards were built for the non-digital world: this is a manual imprinter. The merchant laid the card in, put a carbon sales slip on top, and slid the bar across so the embossed numbers printed onto the slip. That paper slip was the record of the sale.

## Payments Impact Commerce

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-6.jpg"/>
</p>

> Payments Impact Commerce & Cashflow: four ways payments change a business. Starbucks Card: customers provide free credit. Loading money onto the card before buying anything is an interest free loan to Starbucks, which answers the class survey "Have you ever provided an interest free loan to a retailer?" Lyft and Uber: integrated network settlement that pays drivers daily. Amazon Lending: data to value, using sellers' sales data to offer them loans. Facebook: SMB cash advances.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-10.jpg"/>
</p>

> Payments Done Perfectly!: a taxi vs Uber. A taxi is specific to one city with few, city dependent buyers and providers. It only covers sourcing and buying, with payment handled separately, and it needs many apps or systems per city, so it's a point solution. Uber is global with many buyers and providers. You source, buy, and pay on one platform in one app, so it's one platform with multiple use cases.

## Payment Timing

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-11.jpg"/>
</p>

> Buyers & Sellers Have Different Goals: the seller (mouse) wants to collect early, and the buyer (elephant) wants to pay late. The seesaw tips toward the bigger player, since large buyers have the leverage to pay suppliers late. That tension (friction) creates a cash flow opportunity for anyone who can fix the timing.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-12.jpg"/>
</p>

> Payment Attributes: every payment is defined by three things. Who pays who: the buyer pays the seller, the bank pays the seller, or the buyer pays the bank. When: early, on time, or late. How much: the full amount, discounted, or at a premium. Car (financed): the bank pays the dealer immediately, and you pay the bank over 60 months, so you pay the price plus interest. Clothing (card): the bank pays the retailer immediately, and you pay the bank when the statement comes, so you pay the price (assuming no card interest). Beverages (cash): you pay the retailer immediately, and you pay the price.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-13.jpg"/>
</p>

> Payment Comparison: the five payment types side by side.
>
> | | Check | ACH | Real Time Payments | Wire | Card |
> | --- | --- | --- | --- | --- | --- |
> | Example | Paying for a product or service | Direct deposit for employees | Peer to peer (Venmo, Zelle) | "Big money" (a house or company) | Goods or services, with or without a physical card |
> | Timeliness | 2 to 10 days | 1 to 10 days | Real time | Instant | 15 to 45 days |
> | Cost | Low | Very low | Very low | ~$15 to $50 | Free for consumers (with benefits and interest charges), ~2% to 3% for businesses |
> | Security | Low | Medium to high | High | High | Medium |
>
> This table says ACH takes 1 to 10 days and wires cost $15 to $50, while the ACH vs Wire slide says 1 to 3 days and $10 to $30.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-14.jpg"/>
</p>

> Who Cares about Payments / Timing of Payment?: everyone in the company, for different reasons. The CEO and CFO want higher margins, interest income, and earnings per share. They also want to extend DPO (paying suppliers later helps the balance sheet and cash flow), turn accounts payable from a cost center into a profit center, and tighten controls. Accounts payable wants more touchless invoices, more discounts earned, and fewer inquiries. The treasurer sees a 12% to 36% risk free investment return from early pay discounts and wants less risk around bank account info. (A 2% discount for paying 20 days early works out to about 36% a year.) Procurement wants economic value beyond a lower price, an early pay option for suppliers, and payment visibility. The CIO wants one platform ("buy right, pay right") and a lower TCO. Suppliers (accounts receivable) want to get paid faster, reconcile more easily, and forecast cash flow better.

## Digital Wallets And NFC

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-8.jpg"/>
</p>

> Digital Wallet: an electronic device or online service for making electronic transactions, online or in a store, that can be linked to a bank account. It can also hold a driver's license, health card, loyalty cards, and other IDs, and it passes credentials to the merchant's terminal wirelessly over NFC. The graphic shows what one wallet can hold: credit and debit cards, loyalty and membership cards, P2P payments, POS payments, in store purchases, and logistics.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-9.jpg"/>
</p>

> Near Field Communications (NFC): a short range wireless standard that uses magnetic field induction so two devices can talk when they touch or come within a few centimeters. It's what makes tap to pay work.

## Fast Payments Around The World

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-15.jpg"/>
</p>

> Unified Payment Interface (UPI): India's instant payment system went from about 0.1 million transactions (₹48.7 crore) in October 2016 to 76.8 million transactions (₹7,057.8 crore) in October 2017. In one year, an interoperable, phone based system took off.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-16.jpg"/>
</p>

> They are growing rapidly (BIS): on the left, RTGS (Real-Time Gross Settlement) systems spread through the 1980s to 2000s until most countries had one, and fast retail payment systems started following the same path after 2000. On the right, fast payment usage per person climbs quickly after launch, fastest in Denmark and Sweden, with the UK and India rising steadily.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-17.jpg"/>
</p>

> Why are they important? (World Bank): the black line is the global average cost of sending a remittance, which fell from about 7% in 2011 to about 5% by 2019. The bars are the share of adults without a bank account in 2011, 2014, and 2017. That share dropped for lower middle, upper middle, and high income countries, while low income countries stayed around the same. Digital payments made sending money cheaper and pulled more people into banking.

## Why Payments Matter

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-18.jpg"/>
</p>

> Businesses are slowly going Cashless (Gartner 2024 Digital Payments & FedNow Survey, 500 SMB leaders): 30% are already cashless, 47% plan to go cashless in the next 1 to 3 years, and 24% have no plans. That's about three out of four that are cashless or headed there.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/5-19.jpg"/>
</p>

> Why are Payments a big deal!: the same survey asked what payment delays caused in the past 12 months. The top answers were cash flow shortages (42%) and late payment fees (34%), followed by credit score damage (31%), paying employees late (27%), strained business relationships (24%), legal implications (20%), and increased customer dissatisfaction (18%). Only 28% hadn't run into any issues.

## Guest Speaker: Joe Radest

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-8.jpg"/>
</p>

> At one point these were startups: Joe Radest worked in payments before "fintech" was a word, starting with a 2 week tryout at First Data (FDC). He then spent his corporate career at First Data, TSYS, and JPMorgan Chase before going out on his own at 43. The logos are startups from his story: Radest Ventures, 1STEP Technologies, Omni Technologies, and Payix.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-9.jpg"/>
</p>

> A simple drawing becomes a company: the framed sketch is labeled "The Beginning, 'Payix', January 17, 2016." Payix started as a drawing of boxes and arrows.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-10.jpg"/>
</p>

> Most Recent Company Results (Jon Pertchik): Radest brought in Jon Pertchik to talk about going from small to big business. Pertchik was CEO of TravelCenters of America, which isn't named on the slide but is the company behind these charts; BP bought it in 2023. The vertical line is his start date, December 16, 2019. After it, EBITDA grew from about $94M in 2019 to $367M in 2022, and total liquidity went from about $102M to $582M. The stock price and market cap took off over the same period. The 2019 EBITDA bar is inflated by a one time $72M biodiesel tax credit catch up.

<br>

<p align="left">
  <img src="https://github.com/thespcrewroy/BUSN3700-PrinciplesOfFintech/blob/main/Notes/assets/4-11.jpg"/>
</p>

> Recognition Creates Durability: the company's awards included Forbes America's Best Small Companies 2023, Newsweek Most Trustworthy Companies 2023, the Office Depot Greener Purchasing Award, Top Workplaces 2022, the Fortune 500 (#372 in 2023), and USA Today 10Best Readers' Choice Best Gas Station Brand 2022.
