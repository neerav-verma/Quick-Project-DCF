# Quick-Project-DCF

A lightweight, spreadsheet-style model for testing whether an investment is worth making. One HTML file, plain formulas, no sign-up.

**Try it:** `https://USERNAME.github.io/REPOSITORY/`

## What you get

- **NPV**: present value of all cash flows
- **VIR**: NPV ÷ present value of investment
- **IRR**: the discount rate at which NPV is zero
- **Risk of negative NPV**: share of simulated cases where NPV is below zero

It handles up to 10 SKUs and 15 years, with a choice of currency and units.

## How to use it

1. Pick the currency and units. Currency is a label only; nothing is converted between currencies.
2. Check the pre-filled assumptions and change them to suit your case.
3. For each SKU, enter the price per unit, realisation, volume and gross margin. A Year 1 entry copies across to later years that held the same value.
4. Enter operating costs and investment. Year 0 is today.
5. Use **Load example** to see a filled model, or **Clear all** to start again.

Enter prices and costs in today’s money; inflation is added. Enter investment in the amounts you expect to pay. Gross margin should already include direct product costs, so don’t repeat them under operating costs.

## Method

| Item | Calculation |
|---|---|
| Sales | Volume × price × inflation × realisation |
| Gross margin | Sales × gross margin % |
| Depreciation | Each investment spread evenly from its year (Year 0 from Year 1) to the final year |
| Tax | On gross margin less costs and depreciation; losses carry forward |
| Working capital | A percentage of sales; only the change affects cash |
| Free cash flow | Gross margin − costs − tax − working capital change − investment |
| Discounting | Year-end, at the cost of capital; Year 0 is not discounted |

### Terminal value

- **None:** the project ends and working capital is recovered.
- **Perpetuity growth:** next year’s cash flow ÷ (cost of capital − growth). Upkeep investment is taken as the average of Years 1 onwards, grown once.
- **EBITDA multiple:** multiple × final-year gross margin less operating costs, with no tax on exit.

### Risk

The model runs 2,000 cases. In each, volume, price, margin, costs and investment vary independently within the ± uncertainty range, with values near your estimate more likely. Each variation applies to all years. The random seed is fixed, so the same inputs give the same answer.

## Limitations

- Annual periods only, with no debt or financing cash flows.
- No salvage value for assets.
- Tax is simplified and does not follow any country’s rules in detail.
- Investment is fully depreciated by the final forecast year, even if the business continues. This can flatter value when a terminal value is used.
- Risk ignores links between drivers, such as price and volume.
- IRR shows `n/a` if it can’t be found between −90% and 500%. Cash flows that change sign more than once can have several IRRs.

## Privacy

Calculations run in your browser and the page sends your inputs nowhere. They are saved in your browser’s local storage; **Clear all** resets them.

## Feedback

Found an error or have a suggestion? Open an issue. Contributions are welcome and will be credited.

## Disclaimer and licence

For education and discussion only, not investment advice. Verify results before relying on them.

Released under the MIT licence. Built by Neerav Verma.
