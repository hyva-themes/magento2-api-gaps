# Magento's order API, stored like the checkout

Magento's order API stores less than the checkout does. This package installs, with one command, the Hyvä modules that make an order you create through `POST /V1/orders` hold what an order from the checkout holds.

## Installation

```bash
composer require hyva-themes/magento2-api-gaps
bin/magento setup:upgrade
```

It works on any store with Magento 2.4.7 and higher, on PHP 8.2 to 8.5.

### With and without Magento Inventory

The package installs on every store, with or without Magento Inventory (MSI). On a store with Magento Inventory, the MSI package places the stock reservation. On a store without it, the MSI package stays on disk and does nothing, and the stock package deducts the stock item, the way the checkout does. If you add Magento Inventory later, run `bin/magento setup:upgrade` and the MSI package is active.

## What it installs

| Package | What it does |
|---|---|
| [`hyva-themes/magento2-order-api-bundles`](https://github.com/hyva-themes/magento2-order-api-bundles) | Stores a bundle as a real bundle: one bundle row with its components under it. |
| [`hyva-themes/magento2-order-api-configurables`](https://github.com/hyva-themes/magento2-order-api-configurables) | Stores a configurable as the checkout does: the configurable row with its chosen variant under it. |
| [`hyva-themes/magento2-order-api-custom-options`](https://github.com/hyva-themes/magento2-order-api-custom-options) | Stores a line's custom options the way the checkout does, so the admin, emails and documents show them. |
| [`hyva-themes/magento2-inventory-order-reservation`](https://github.com/hyva-themes/magento2-inventory-order-reservation) | Takes the stock of an order, the way the checkout does when it places one. |
| [`hyva-themes/magento2-inventory-order-reservation-msi`](https://github.com/hyva-themes/magento2-inventory-order-reservation-msi) | Places the stock reservation on a store with Magento Inventory. Does nothing on a store without it. |

Each package has its own README with the details.

## Install only what you need

Every package can also be installed on its own. Do that when you need only part of it, for example on a store that sells no bundles. Require the packages you need instead of this one:

```bash
composer require hyva-themes/magento2-order-api-bundles
composer require hyva-themes/magento2-order-api-configurables
composer require hyva-themes/magento2-order-api-custom-options
composer require hyva-themes/magento2-inventory-order-reservation hyva-themes/magento2-inventory-order-reservation-msi
bin/magento setup:upgrade
```

Install the two stock packages together. The MSI package is needed on a store with Magento Inventory and is safe on any other store.

## Not only for Hyvä POS

None of these packages needs Hyvä POS. Any project that creates orders through Magento's API can use one or all of them: an ERP, a marketplace connector, an order import, another point of sale.

## What goes wrong without it

When the checkout places an order, Magento does more than save it. Through the order API, it only saves it:

- **Bundles.** The bundle row and its components are saved side by side, with nothing linking them. Shipping or refunding can then fail, and a bundle with dynamic pricing is invoiced twice.
- **Configurables.** The configurable row and its variant are saved side by side, with nothing linking them, and the row lacks the chosen attributes. The admin shows no choice, and stock and documents count the two rows apart.
- **Custom options.** The options a customer chose are not written in the form Magento shows. The admin, the emails and the documents leave them out, and the sku has no options' parts.
- **Stock.** No stock is reserved or deducted. With Magento Inventory, no `order_placed` reservation is written, so salable quantity stays too high.

## Check that it is active

```bash
bin/magento module:status Hyva_OrderApiBundles Hyva_OrderApiConfigurables Hyva_OrderApiCustomOptions Hyva_InventoryOrderReservation Hyva_InventoryOrderReservationMsi
```

Magento answers `Module is enabled` for each. On a store without Magento Inventory, Magento answers `Module does not exist` for `Hyva_InventoryOrderReservationMsi`. That is expected.

## Using the modules

Nothing changes in how you post an order. You use Magento's own format. To have an order's stock taken, send `extension_attributes.reserve_stock` with it. Each package's README describes what it reads from the post and what it stores.

## License

Dual-licensed under OSL 3.0 and AFL 3.0; see `COPYING.txt`.
