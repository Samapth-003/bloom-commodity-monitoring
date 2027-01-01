# Bloom Commodity Monitoring

Function 15 of Bloom, a set of separate tools for Indian markets. This one works entirely on its own.

Gold, silver, energy, metals and crops in rupees, with Indian contract sizes, taxes and support prices.

## What it does

- Prices in the units MCX uses, with changes, volatility and the value of one lot
- Gold to silver ratio
- A jeweller's bill worked out line by line: purity, making charge, GST and hallmark
- Futures profit after commodity transaction tax and fees
- World price turned into rupees with import duty
- Mandi price against the minimum support price for 25 crops
- Contract sizes and trading hours

## Use it

**On a phone, tablet or computer.** Serve this folder from any web host, GitHub Pages included, and open `index.html`. Your browser can install it to the home screen, and it keeps working offline. Files you load stay on your device.

**On your own computer.** With Node 22.13 or newer and nothing to install:

```sh
npm start        # opens a local server and prints its address
npm test
node cli.js src/sample.json
```

Opening `index.html` by double-clicking does not work, because browsers block script modules on `file://` pages. Use `npm start`.

**From code.**

```js
import { run } from "./src/index.js";
const { summary, records, notes } = run(input);
```

`input` is `{ quotes, extra }`, function 01 records such as `MCX:GOLD`. `extra` adds contracts that are not stored. `trade`, `importPrice`, `jewellery`, `spread` and `crop` can be imported on their own.

## Data

The page opens with sample data: invented companies, prices and events, always labelled. Load daily prices as CSV. The jewellery, trade, world price and crop pages need no file.

## Rules and rates

`src/rules.js` holds contract sizes, fees, import duty, hallmark fees, support prices and trading hours.

## Files

| Path | Holds |
|---|---|
| `src/index.js` | The calculations. No network, storage or clock |
| `src/rules.js` | Dated rates and contract terms, each with its source |
| `src/page.js` | The page |
| `src/lib.js`, `src/kit.js`, `src/kit.css` | File reading, statistics, forms and charts |
| `shared/` | Unmodified copies of the Bloom contract files |
| `server.js` | Optional server for the Bloom dashboard (`POST /v2/run`) |
| `test/` | Tests, including published worked examples where there are any |

For study and record keeping. Not investment or tax advice. It places no orders.
