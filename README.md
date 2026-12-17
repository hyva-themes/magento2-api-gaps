# Magento's order API, stored like the checkout

Magento's order API stores less than the checkout does. This package installs the Hyvä modules that close the gap, with one command.

An order you create through `POST /V1/orders` then holds what an order from the checkout holds. It's for anyone who creates orders over the API: a point of sale, an ERP, a marketplace connector, an order import.

## What it installs

| Package | What it does |
|---|---|
| `hyva-themes/magento2-order-api-bundles` | Stores a bundle as a real bundle: one bundle row with its components under it. Invoices, shipments, credit memos and cancellations treat it as a bundle. |
| `hyva-themes/magento2-order-api-configurables` | Stores a configurable as the checkout does: the configurable row with its chosen variant under it. Stock, invoices, shipments, credit memos and reorder treat it as a configurable. |
| `hyva-themes/magento2-order-api-custom-options` | Stores a line's custom options the way the checkout does. The admin, the customer's account, emails and documents show them, and the row's sku carries the options' sku parts. |
| `hyva-themes/magento2-inventory-order-reservation` | Takes the stock of an order, the way the checkout does when it places one. |
| `hyva-themes/magento2-inventory-order-reservation-msi` | Places the stock reservation on a store with Magento Inventory, and works with Magento's reservation repair tools. |

Each package has its own README with the details.

## What goes wrong without it

When the checkout places an order, Magento does more than save it. Through the order API, it only saves it:

- **Bundles.** The bundle row and its components are saved side by side, with nothing linking them. Shipping or refunding can then fail, and a bundle with dynamic pricing is invoiced twice.
- **Configurables.** The configurable row and its variant are saved side by side, with nothing linking them, and the row lacks the chosen attributes. The admin shows no choice, and stock and documents count the two rows apart.
- **Custom options.** The options a customer chose are not written in the form Magento shows. The admin, the emails and the documents leave them out, and the sku has no options' parts.
- **Stock.** No stock is reserved or deducted. With Magento Inventory, no `order_placed` reservation is written, so salable quantity stays too high.

## Installation

```bash
composer require hyva-themes/magento2-order-api
bin/magento setup:upgrade
```

The packages need Magento 2.4.7 and higher, on PHP 8.2 to 8.5, with Magento Inventory enabled.

### A store without Magento Inventory

Install the packages one by one instead:

```bash
composer require hyva-themes/magento2-order-api-bundles hyva-themes/magento2-order-api-configurables hyva-themes/magento2-order-api-custom-options hyva-themes/magento2-inventory-order-reservation
bin/magento setup:upgrade
```

The stock package then registers the sale on the legacy stock item, the way the checkout does.

### Only some of it

Every package can be installed on its own. Require the ones you need instead of this package.

## Using the modules

Nothing changes in how you post an order. You use Magento's own format. To have an order's stock taken, send `extension_attributes.reserve_stock` with it. Each package's README describes what it reads from the post and what it stores.

## License

Dual-licensed under OSL 3.0 and AFL 3.0; see `COPYING.txt`.
