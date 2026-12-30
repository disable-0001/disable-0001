# Reactive Systems SL: RestocksAIO, HYPEIBIZA and Barcodes.gg

We make three products for people who buy, sell or build software for sneakers.

| Product | What it does | Site |
| --- | --- | --- |
| **RestocksAIO** | Software for resellers on Windows, Mac and phone: one inventory, listings, prices and sales across StockX, Alias (GOAT), eBay, Vinted and other marketplaces. | [restock.gg](https://restock.gg) · [docs](https://docs.restock.gg) |
| **HYPEIBIZA** | A price comparison site for sneakers in Europe, with price studies and open data. | [hypeibiza.com](https://hypeibiza.com) |
| **Barcodes.gg** | An API and an MCP server for sneaker barcodes (UPC, EAN, GTIN), style codes and resale prices per size. | [barcodes.gg](https://barcodes.gg) |

## Free tools in the browser

All tools are on [disable-0001.github.io](https://disable-0001.github.io/). They need no account.

- [Size converter](https://disable-0001.github.io/sneaker-size-charts/): the same sneaker size at 15 brands (EN, ES, FR, DE).
- [Real discount calculator](https://disable-0001.github.io/real-discount-checker/): a sale price against the earlier prices (EN, ES, PT, FR, DE, IT, NL).
- [StockX, GOAT, eBay or WeTheNew](https://disable-0001.github.io/sneaker-marketplace-fees/): which one pays the seller more (EN, DE, FR, ES, IT, NL).
- [Wait or buy now?](https://disable-0001.github.io/sneaker-price-data/): how often the price of a brand or model falls after 30 and 90 days (EN, ES, FR, DE).
- [Launch price by model](https://disable-0001.github.io/sneaker-price-data/launch-price/): the US list price of 56 models in 2019 and in 2025 (EN, ES, FR, DE).
- [Which sneaker shop is the cheapest?](https://disable-0001.github.io/sneaker-price-data/cheapest-shop/): how often each shop has the lowest price (EN, ES, FR, DE).
- [Trading card fees](https://disable-0001.github.io/trading-card-fees/): what a card seller keeps on Cardmarket, CardTrader, TCGplayer and eBay (EN, DE, FR, ES, IT, NL, PL, PT).
- [Sneaker listing text generator](https://disable-0001.github.io/sneaker-listing-text/): a title and a description for Vinted, Wallapop or eBay in eight languages.
- [Vinted fee calculator](https://disable-0001.github.io/vinted-fee-calculator/): what the buyer pays and what you get, 26 countries (EN, FR, DE, IT, ES, NL, PL, PT).
- [Do these sneakers resell above retail?](https://disable-0001.github.io/sneaker-resale-data/): StockX asks against the retail price by brand, model and size (EN, DE, FR, ES, IT, NL).
- [What does the barcode on a shoe box mean?](https://disable-0001.github.io/sneaker-box-label-reader/): reads the text of a box label (EN, DE, FR, ES, IT, PT, NL, PL, ID).
- [Sneaker price API costs](https://disable-0001.github.io/sneaker-price-api/): the monthly plan at five APIs with StockX and GOAT prices (EN, ES, DE, FR).
- [eBay sold prices API](https://disable-0001.github.io/ebay-sold-prices-api/): compares the routes and builds the request (EN, DE, FR, ES, IT).
- [Tiendas de zapatillas](https://disable-0001.github.io/tiendas-zapatillas-envio-devoluciones/): delivery costs of Spanish shops, also for the islands (ES, EN).

## Open data

- [sneaker-price-data](https://github.com/disable-0001/sneaker-price-data): real Black Friday discounts, price gaps between shops and resale premiums in Europe, as CSV. Also on [Zenodo](https://doi.org/10.5281/zenodo.25612021) and [Kaggle](https://www.kaggle.com/datasets/reactivesystemssl/sneaker-prices-europe).
- [sneaker-marketplace-fees](https://github.com/disable-0001/sneaker-marketplace-fees): what a seller keeps on StockX, GOAT (Alias), eBay, POIZON and WeTheNew, for seven countries. Also on [Zenodo](https://doi.org/10.5281/zenodo.25630286) and [Kaggle](https://www.kaggle.com/datasets/reactivesystemssl/stockx-goat-ebay-seller-fees-payouts).
- [sneaker-resale-data](https://github.com/disable-0001/sneaker-resale-data): three studies of resale prices, and 13,048 style codes with brand and colorway. Also on [Kaggle](https://www.kaggle.com/datasets/reactivesystemssl/sneaker-resale-data).
- [real-discount-checker](https://github.com/disable-0001/real-discount-checker): a [calculator](https://disable-0001.github.io/real-discount-checker/) that compares a sale price with the earlier prices of the product, in seven languages.
- [sneaker-size-charts](https://github.com/disable-0001/sneaker-size-charts): EU, US and UK sizes of 15 brands as CSV and JSON, with a [size converter for Google Sheets](https://docs.google.com/spreadsheets/d/1l7Y2Xat-lluNJyuYtg9equNxu0e2G1UEvXO3X_88T2I/copy) and Excel. Also on [Kaggle](https://www.kaggle.com/datasets/reactivesystemssl/sneaker-size-charts).
- [tiendas-zapatillas-envio-devoluciones](https://github.com/disable-0001/tiendas-zapatillas-envio-devoluciones): delivery costs, returns and delivery to the Balearic and Canary Islands of 71 sneaker shops in Spain. Also on [Kaggle](https://www.kaggle.com/datasets/reactivesystemssl/sneaker-shops-spain-delivery-returns).
- Sneaker style codes with brand and colorway: [Zenodo](https://doi.org/10.5281/zenodo.25630266) and [Kaggle](https://www.kaggle.com/datasets/reactivesystemssl/sneaker-style-codes).

## For resellers

- [reseller-inventory-tracker](https://github.com/disable-0001/reseller-inventory-tracker): free spreadsheet for Google Sheets and Excel with payout, profit and ROI per pair.
- [vat-margin-scheme-calculator](https://github.com/disable-0001/vat-margin-scheme-calculator): VAT under the EU margin scheme (Differenzbesteuerung, REBU, TVA sur la marge) for one item or a CSV list.

## For developers

- [sneaker-price-api](https://github.com/disable-0001/sneaker-price-api): StockX, GOAT (Alias) and eBay prices per size by SKU or barcode, with examples in cURL, Python and Node.js.
- [stockx-goat-price-compare](https://github.com/disable-0001/stockx-goat-price-compare): StockX and GOAT prices side by side for each size, for one SKU or a list.
- [barcodes-gg-mcp](https://github.com/disable-0001/barcodes-gg-mcp): free MCP server for barcode and style-code lookup in Claude, ChatGPT, Cursor and VS Code.
- [ebay-sold-prices-api](https://github.com/disable-0001/ebay-sold-prices-api): prices of completed eBay sales on 16 eBay sites, as an API and an MCP tool.
- [ebay-sold-prices-mcp-server](https://github.com/disable-0001/ebay-sold-prices-mcp-server): the set-up files and real answers for eBay sold prices in Claude, ChatGPT, Codex, Cursor and VS Code.
- [ebay-marketplace-insights-api-alternative](https://github.com/disable-0001/ebay-marketplace-insights-api-alternative): old Marketplace Insights code keeps its request and its answer shape, without eBay approval.
- [ebay-price-history-api](https://github.com/disable-0001/ebay-price-history-api): median eBay sold price per month, quarter or year for the last 3 years, with a CSV file and a chart (EN, ES, DE). The table of five products is also on [Kaggle](https://www.kaggle.com/datasets/reactivesystemssl/ebay-price-history-2024-2026).
- [n8n-ebay-sold-prices](https://github.com/disable-0001/n8n-ebay-sold-prices): two n8n workflows (weekly price watch, profit of a stock list) and one node to copy.
- Clients for the Barcodes.gg API (barcode lookup, prices per size, eBay sold prices): [Python](https://github.com/disable-0001/barcodes-gg-python), [Ruby](https://github.com/disable-0001/barcodes-gg-ruby) ([gem](https://rubygems.org/gems/barcodes-gg)), [Rust](https://github.com/disable-0001/barcodes-gg-rust) ([crate](https://crates.io/crates/barcodes-gg)), [Dart and Flutter](https://github.com/disable-0001/barcodes-gg-dart) ([pub.dev](https://pub.dev/packages/barcodes_gg)), [Go](https://github.com/disable-0001/barcodes-gg-go), [PHP](https://github.com/disable-0001/barcodes-gg-php) and [TypeScript](https://github.com/Murked/barcodes-js-sdk).
- [barcode-lookup-google-sheets](https://github.com/disable-0001/barcode-lookup-google-sheets): a Google Sheets template that finds the product, size and price of a list of barcodes.
- [barcode-lookup-api-comparison](https://github.com/disable-0001/barcode-lookup-api-comparison): six APIs that turn a UPC or EAN into a product, with a [price calculator](https://disable-0001.github.io/barcode-lookup-api-comparison/).
- [barcode-validator](https://github.com/disable-0001/barcode-validator): checks UPC, EAN and GTIN codes in JavaScript, with a [page that repairs the barcode column of an Excel file](https://disable-0001.github.io/barcode-validator/).
- [sneaker-box-label-reader](https://github.com/disable-0001/sneaker-box-label-reader): reads the barcode, style code, size and country from the text of a sneaker box label, with the style code formats of 15 brands.
- [sneaker-price-drop-alert](https://github.com/disable-0001/sneaker-price-drop-alert): a GitHub Action that checks your size in European shops, on StockX and on GOAT twice a day and opens an issue when the price falls (EN, ES, DE).
- [hypeibiza-mcp](https://github.com/disable-0001/hypeibiza-mcp): free MCP server for sneaker prices, deals and size conversion in Europe.
- [OrModelSelector](https://github.com/disable-0001/OrModelSelector): terminal picker for OmniRoute model profiles.

The source of the three products is private.

## Contact

[hello@restock.gg](mailto:hello@restock.gg)
