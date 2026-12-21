# Yadvik Commerce Tools

Four offline tools for Indian marketplace sellers, developed by Yadvik Ventures. This community edition shares selected calculations and product search logic from our internal applications. It uses fictional examples and manual inputs.

## Run locally

Choose **Code → Download ZIP**, extract the archive and open **index.html** in a modern desktop browser. No installation, account, server or API key is needed. Reloading clears changes. Shared fee settings last while switching tools, but each tool’s input fields reset when reopened.

| Tool | What to try |
| --- | --- |
| ProfitDesk | Enter a pack cost and selling price. Compare profit on a kept order with expected profit after returns. |
| MarketScout | Enter a comparable pack price for Meesho, Amazon and Flipkart. Compare break-even prices and gaps to a target margin. |
| Product Hunter | Add candidate products and search for a size such as 500ml. Rank the results by estimated profit per order. |
| Yadvik Books | Add invoice lines with quantities, discounts and GST. Switch between inclusive and exclusive rates or local and interstate supply. |

## Check the numbers

With the original ProfitDesk examples, a ₹299 sale with 18% GST gives ₹253.39 before tax. Subtract ₹110 product cost, ₹14 packing and other costs, and ₹45 shipping. The kept order earns ₹84.39. A returned order loses ₹154. At 10% returns, expected profit is about **₹60.55** per order. Calculations round only for display.

Expected margin uses expected revenue from kept orders excluding GST. Target and break-even searches use whole rupees up to ₹10,000,000. The tools assume constant fees throughout each search. Recheck fee bands manually. For an invoice test, two units at ₹100 before 18% GST should total **₹236**.

## Limits and privacy

Example fees are not current marketplace tariffs. Supply your own effective costs. Returned products are treated as resellable. The model assumes selling fees are refunded and shipping is lost. It does not separately model failed delivery, stock damage or partial refunds. The invoice calculator is for estimates only.

This release excludes production data, supplier quotations, account access, cloud sync, marketplace feeds and live billing records. It makes no network requests. Do not put private information into public issues.

## Contributions

Describe the tool, fictional inputs, expected result and actual result. For calculation changes, include a reproducible example with the relevant assumptions.

Released under the [Apache License 2.0](LICENSE).
