# Odoo 18.0 - Core Order & Financial Ledger Schema

> **Source:** `github.com/odoo/odoo` @ branch `18.0`  
> **Generated:** 2026-04-22 (extracted via AST from upstream model files)  
> **Scope:** Only fields declared directly on each model. Inherited mixin fields (mail.thread, portal.mixin, analytic.mixin, etc.) are noted under Metadata but not re-exported.

## Overview

These eight models form the backbone of order-to-cash, procure-to-pay, and the general ledger in Odoo 18:

- **Sales (`addons/sale`)** - `sale.order` + `sale.order.line` capture customer orders. On confirmation/invoicing they write to `account.move` via `invoice_ids` (O2M) and link specific invoice rows through `sale.order.line.invoice_lines` (M2M -> `account.move.line`).
- **Purchase (`addons/purchase`)** - `purchase.order` + `purchase.order.line` capture vendor orders. Vendor bills flow into `account.move` (again via `invoice_ids`), with lines linked through `purchase.order.line.invoice_lines`.
- **Accounting (`addons/account`)** - `account.move` is the journal entry (invoice, bill, refund, miscellaneous entry). `account.move.line` is the individual debit/credit row (the ledger). Each line references an `account.account` (chart-of-accounts entry) and sits inside an `account.journal` (sales, purchase, cash, bank, general, misc).

```
sale.order ----invoice_ids----> account.move <----invoice_ids---- purchase.order
    |                                |                                  |
    | order_line                     | line_ids / invoice_line_ids      | order_line
    v                                v                                  v
sale.order.line <--invoice_lines--> account.move.line <--invoice_lines--> purchase.order.line
                                     |           |
                                     |           +-- journal_id -> account.journal
                                     +-- account_id -> account.account
```

Each section below lists the model's metadata, every directly-declared field (type, label, target/options, flags), SQL constraints, and a summary of its `@api.depends` / `@api.constrains` / `@api.onchange` methods.

## `sale.order`  
*Python class:* `SaleOrder`  
*File:* `addons/sale/models/sale_order.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Sales Order |
| `_inherit` | ['portal.mixin', 'product.catalog.mixin', 'mail.thread', 'mail.activity.mixin', 'utm.mixin'] |
| `_order` | date_order desc, id desc |
| `_check_company_auto` | True |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `name` | `Char` | Order Reference |  | default=<lambda>, required |
| `company_id` | `Many2one` |  | -> `res.company` | default=<lambda>, required, index |
| `partner_id` | `Many2one` | Customer | -> `res.partner` | required, index, check_company |
| `state` | `Selection` | Status |  | default='draft', readonly, index |
| `locked` | `Boolean` |  |  | default=False, tracking |
| `has_archived_products` | `Boolean` |  |  |  |
| `client_order_ref` | `Char` | Customer Reference |  |  |
| `create_date` | `Datetime` | Creation Date |  | readonly, index |
| `commitment_date` | `Datetime` | Delivery Date |  |  |
| `date_order` | `Datetime` | Order Date |  | default=<attr>, required |
| `origin` | `Char` | Source Document |  |  |
| `reference` | `Char` | Payment Ref. |  |  |
| `require_signature` | `Boolean` | Online signature |  | store, precompute |
| `require_payment` | `Boolean` | Online payment |  | store, precompute |
| `prepayment_percent` | `Float` | Prepayment percentage |  | store, precompute |
| `signature` | `Image` | Signature |  |  |
| `signed_by` | `Char` | Signed By |  |  |
| `signed_on` | `Datetime` | Signed On |  |  |
| `validity_date` | `Date` | Expiration |  | store, precompute |
| `journal_id` | `Many2one` | Invoicing Journal | -> `account.journal` | store, precompute, check_company |
| `note` | `Html` | Terms and conditions |  | store, precompute |
| `partner_invoice_id` | `Many2one` | Invoice Address | -> `res.partner` | required, store, precompute, check_company |
| `partner_shipping_id` | `Many2one` | Delivery Address | -> `res.partner` | required, store, precompute, check_company |
| `fiscal_position_id` | `Many2one` | Fiscal Position | -> `account.fiscal.position` | store, precompute, check_company |
| `payment_term_id` | `Many2one` | Payment Terms | -> `account.payment.term` | store, precompute, check_company |
| `pricelist_id` | `Many2one` | Pricelist | -> `product.pricelist` | store, precompute, check_company |
| `currency_id` | `Many2one` |  | -> `res.currency` ondelete=restrict | store, precompute |
| `currency_rate` | `Float` | Currency Rate |  | store, precompute |
| `user_id` | `Many2one` | Salesperson | -> `res.users` | store, index, precompute |
| `team_id` | `Many2one` | Sales Team | -> `crm.team` ondelete=set null | store, index, tracking, precompute, check_company |
| `order_line` | `One2many` | Order Lines | -> `sale.order.line` inverse=`order_id` | copy, auto_join |
| `amount_untaxed` | `Monetary` | Untaxed Amount |  | store |
| `amount_tax` | `Monetary` | Taxes |  | store |
| `amount_total` | `Monetary` | Total |  | store |
| `amount_to_invoice` | `Monetary` | Un-invoiced Balance |  |  |
| `amount_invoiced` | `Monetary` | Already invoiced |  |  |
| `invoice_count` | `Integer` | Invoice Count |  |  |
| `invoice_ids` | `Many2many` | Invoices | -> `account.move` |  |
| `invoice_status` | `Selection` | Invoice Status |  | store |
| `transaction_ids` | `Many2many` | Transactions | -> `payment.transaction` rel=`sale_order_transaction_rel` | readonly |
| `authorized_transaction_ids` | `Many2many` | Authorized Transactions | -> `payment.transaction` | compute_sudo |
| `amount_paid` | `Float` | Payment Transactions Amount |  | compute_sudo |
| `campaign_id` | `Many2one` |  |  |  |
| `medium_id` | `Many2one` |  |  |  |
| `source_id` | `Many2one` |  |  |  |
| `tag_ids` | `Many2many` | Tags | -> `crm.tag` rel=`sale_order_tag_rel` |  |
| `amount_undiscounted` | `Float` | Amount Before Discount |  |  |
| `country_code` | `Char` | Country code |  | related=`company_id.account_fiscal_country_id.code` |
| `company_price_include` | `Selection` |  |  | related=`company_id.account_price_include` |
| `duplicated_order_ids` | `Many2many` |  | -> `sale.order` |  |
| `expected_date` | `Datetime` | Expected Date |  | not-stored |
| `is_expired` | `Boolean` | Is Expired |  |  |
| `partner_credit_warning` | `Text` |  |  |  |
| `tax_calculation_rounding_method` | `Selection` |  |  | related=`company_id.tax_calculation_rounding_method` |
| `tax_country_id` | `Many2one` |  | -> `res.country` | compute_sudo |
| `tax_totals` | `Binary` |  |  |  |
| `terms_type` | `Selection` |  |  | related=`company_id.terms_type` |
| `type_name` | `Char` | Type Name |  |  |
| `show_update_fpos` | `Boolean` | Has Fiscal Position Changed |  | not-stored |
| `has_active_pricelist` | `Boolean` |  |  |  |
| `show_update_pricelist` | `Boolean` | Has Pricelist Changed |  | not-stored |

### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `date_order_conditional_required` | `CHECK((state = 'sale' AND date_order IS NOT NULL) OR state != 'sale')` | A confirmed sales order requires a confirmation date. |

### Key computes / constraints / onchange

**@api.depends:**

- `_compute_display_name` @api.depends('partner_id')
- `_compute_has_archived_products` @api.depends('order_line.product_id')
- `_compute_require_signature` @api.depends('company_id')
- `_compute_require_payment` @api.depends('company_id')
- `_compute_prepayment_percent` @api.depends('require_payment')
- `_compute_validity_date` @api.depends('company_id')
- `_compute_note` @api.depends('partner_id')
- `_compute_partner_invoice_id` @api.depends('partner_id')
- `_compute_partner_shipping_id` @api.depends('partner_id')
- `_compute_fiscal_position_id` @api.depends('partner_shipping_id', 'partner_id', 'company_id')
- `_compute_payment_term_id` @api.depends('partner_id')
- `_compute_pricelist_id` @api.depends('partner_id', 'company_id')
- `_compute_currency_id` @api.depends('pricelist_id', 'company_id')
- `_compute_currency_rate` @api.depends('currency_id', 'date_order', 'company_id')
- `_compute_has_active_pricelist` @api.depends('company_id')
- `_compute_user_id` @api.depends('partner_id')
- `_compute_team_id` @api.depends('partner_id', 'user_id')
- `_compute_amounts` @api.depends('order_line.price_subtotal', 'currency_id', 'company_id', 'payment_term_id')
- `_get_invoiced` @api.depends('order_line.invoice_lines')
- `_compute_invoice_status` @api.depends('state', 'order_line.invoice_status')
- `_compute_authorized_transaction_ids` @api.depends('transaction_ids')
- `_compute_amount_paid` @api.depends('transaction_ids')
- `_compute_duplicated_order_ids` @api.depends('client_order_ref', 'date_order', 'origin', 'partner_id')
- `_compute_expected_date` @api.depends('order_line.customer_lead', 'date_order', 'state')
- `_compute_tax_country_id` @api.depends('company_id', 'fiscal_position_id')
- `_compute_amount_to_invoice` @api.depends('order_line.amount_to_invoice')
- `_compute_amount_invoiced` @api.depends('order_line.amount_invoiced')
- `_compute_partner_credit_warning` @api.depends('company_id', 'partner_id', 'amount_total')
- `_compute_tax_totals` @api.depends('order_line.price_subtotal', 'currency_id', 'company_id', 'payment_term_id')
- `_compute_type_name` @api.depends('state')

**@api.constrains:**

- `_check_order_line_company_id` @api.constrains('company_id', 'order_line')
- `_check_prepayment_percent` @api.constrains('prepayment_percent')

**@api.onchange:**

- `_onchange_commitment_date` @api.onchange('commitment_date', 'expected_date')
- `_onchange_company_id_warning` @api.onchange('company_id')
- `_onchange_company_id` @api.onchange('company_id')
- `_onchange_fpos_id_show_update_fpos` @api.onchange('fiscal_position_id')
- `_onchange_partner_id_warning` @api.onchange('partner_id')
- `_onchange_pricelist_id_show_update_prices` @api.onchange('pricelist_id')
- `_onchange_prepayment_percent` @api.onchange('prepayment_percent')
- `_onchange_order_line` @api.onchange('order_line')

## `sale.order.line`  
*Python class:* `SaleOrderLine`  
*File:* `addons/sale/models/sale_order_line.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Sales Order Line |
| `_inherit` | analytic.mixin |
| `_order` | order_id, sequence, id |
| `_check_company_auto` | True |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `order_id` | `Many2one` | Order Reference | -> `sale.order` ondelete=cascade | required, index |
| `sequence` | `Integer` | Sequence |  | default=10 |
| `company_id` | `Many2one` |  |  | related=`order_id.company_id`, store, index, precompute |
| `currency_id` | `Many2one` |  |  | related=`order_id.currency_id`, store, precompute |
| `order_partner_id` | `Many2one` | Customer |  | related=`order_id.partner_id`, store, index, precompute |
| `salesman_id` | `Many2one` | Salesperson |  | related=`order_id.user_id`, store, precompute |
| `state` | `Selection` | Order Status |  | related=`order_id.state`, store, precompute |
| `tax_country_id` | `Many2one` |  |  | related=`order_id.tax_country_id` |
| `display_type` | `Selection` |  |  | default=False |
| `is_configurable_product` | `Boolean` | Is the product configurable? |  | related=`product_template_id.has_configurable_attributes` |
| `is_downpayment` | `Boolean` | Is a down payment |  |  |
| `is_expense` | `Boolean` | Is expense |  |  |
| `product_id` | `Many2one` | Product | -> `product.product` ondelete=restrict |  |
| `product_template_id` | `Many2one` | Product Template | -> `product.template` |  |
| `product_uom_category_id` | `Many2one` |  |  | related=`product_id.uom_id.category_id` |
| `product_template_attribute_value_ids` | `Many2many` |  |  | related=`product_id.product_template_attribute_value_ids` |
| `product_custom_attribute_value_ids` | `One2many` | Custom Values | -> `product.attribute.custom.value` inverse=`sale_order_line_id` | store, copy, precompute |
| `product_no_variant_attribute_value_ids` | `Many2many` | Extra Values | -> `product.template.attribute.value` | store, precompute |
| `is_product_archived` | `Boolean` |  |  |  |
| `name` | `Text` | Description |  | required, store, precompute |
| `translated_product_name` | `Text` |  |  |  |
| `product_uom_qty` | `Float` | Quantity |  | default=1.0, required, store, precompute, digits=Product Unit of Measure |
| `product_uom` | `Many2one` | Unit of Measure | -> `uom.uom` ondelete=restrict | store, precompute |
| `linked_line_id` | `Many2one` | Linked Order Line | -> `sale.order.line` ondelete=cascade | index |
| `linked_line_ids` | `One2many` | Linked Order Lines | -> `sale.order.line` inverse=`linked_line_id` |  |
| `virtual_id` | `Char` |  |  |  |
| `linked_virtual_id` | `Char` |  |  |  |
| `selected_combo_items` | `Char` |  |  | not-stored |
| `combo_item_id` | `Many2one` |  | -> `product.combo.item` |  |
| `tax_id` | `Many2many` | Taxes | -> `account.tax` | store, precompute, check_company |
| `pricelist_item_id` | `Many2one` |  | -> `product.pricelist.item` |  |
| `price_unit` | `Float` | Unit Price |  | required, store, precompute |
| `technical_price_unit` | `Float` |  |  |  |
| `discount` | `Float` | Discount (%) |  | store, precompute, digits=Discount |
| `price_subtotal` | `Monetary` | Subtotal |  | store, precompute |
| `price_tax` | `Float` | Total Tax |  | store, precompute |
| `price_total` | `Monetary` | Total |  | store, precompute |
| `price_reduce_taxexcl` | `Monetary` | Price Reduce Tax excl |  | store, precompute |
| `price_reduce_taxinc` | `Monetary` | Price Reduce Tax incl |  | store, precompute |
| `product_packaging_id` | `Many2one` | Packaging | -> `product.packaging` | store, precompute, check_company |
| `product_packaging_qty` | `Float` | Packaging Quantity |  | store, precompute |
| `customer_lead` | `Float` | Lead Time |  | required, store, precompute |
| `qty_delivered_method` | `Selection` | Method to update delivered qty |  | store, precompute |
| `qty_delivered` | `Float` | Delivery Quantity |  | default=0.0, store, digits=Product Unit of Measure |
| `qty_invoiced` | `Float` | Invoiced Quantity |  | store, digits=Product Unit of Measure |
| `qty_invoiced_posted` | `Float` | Invoiced Quantity (posted) |  | digits=Product Unit of Measure |
| `qty_to_invoice` | `Float` | Quantity To Invoice |  | store, digits=Product Unit of Measure |
| `analytic_line_ids` | `One2many` | Analytic lines | -> `account.analytic.line` inverse=`so_line` |  |
| `invoice_lines` | `Many2many` | Invoice Lines | -> `account.move.line` rel=`sale_order_line_invoice_rel` |  |
| `invoice_status` | `Selection` | Invoice Status |  | store |
| `untaxed_amount_invoiced` | `Monetary` | Untaxed Invoiced Amount |  | store |
| `amount_invoiced` | `Monetary` | Invoiced Amount |  | compute_sudo |
| `untaxed_amount_to_invoice` | `Monetary` | Untaxed Amount To Invoice |  | store |
| `amount_to_invoice` | `Monetary` | Un-invoiced Balance |  | compute_sudo |
| `product_type` | `Selection` |  |  | related=`product_id.type` |
| `service_tracking` | `Selection` |  |  | related=`product_id.service_tracking` |
| `product_updatable` | `Boolean` | Can Edit Product |  |  |
| `product_uom_readonly` | `Boolean` |  |  |  |
| `tax_calculation_rounding_method` | `Selection` | Tax calculation rounding method |  | related=`company_id.tax_calculation_rounding_method`, readonly |
| `company_price_include` | `Selection` |  |  | related=`company_id.account_price_include` |

### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `accountable_required_fields` | `CHECK(display_type IS NOT NULL OR is_downpayment OR (product_id IS NOT NULL AND product_uom IS NOT NULL))` | Missing required fields on accountable sale order line. |
| `non_accountable_null_fields` | `CHECK(display_type IS NULL OR (product_id IS NULL AND price_unit = 0 AND product_uom_qty = 0 AND product_uom IS NULL AND customer_lead = 0))` | Forbidden values on non-accountable sale order line |

### Key computes / constraints / onchange

**@api.depends:**

- `_compute_display_name` @api.depends('order_partner_id', 'order_id', 'product_id')
- `_compute_product_template_id` @api.depends('product_id')
- `_compute_is_product_archived` @api.depends('product_id')
- `_compute_custom_attribute_values` @api.depends('product_id')
- `_compute_no_variant_attribute_values` @api.depends('product_id')
- `_compute_name` @api.depends('product_id', 'linked_line_id', 'linked_line_ids')
- `_compute_translated_product_name` @api.depends('product_id')
- `_compute_product_uom_qty` @api.depends('display_type', 'product_id', 'product_packaging_qty')
- `_compute_product_uom` @api.depends('product_id')
- `_compute_tax_id` @api.depends('product_id', 'company_id')
- `_compute_pricelist_item_id` @api.depends('product_id', 'product_uom', 'product_uom_qty')
- `_compute_price_unit` @api.depends('product_id', 'product_uom', 'product_uom_qty')
- `_compute_discount` @api.depends('product_id', 'product_uom', 'product_uom_qty')
- `_compute_amount` @api.depends('product_uom_qty', 'discount', 'price_unit', 'tax_id')
- `_compute_price_reduce_taxexcl` @api.depends('price_subtotal', 'product_uom_qty')
- `_compute_price_reduce_taxinc` @api.depends('price_total', 'product_uom_qty')
- `_compute_product_packaging_id` @api.depends('product_id', 'product_uom_qty', 'product_uom')
- `_compute_product_packaging_qty` @api.depends('product_packaging_id', 'product_uom', 'product_uom_qty')
- `_compute_qty_delivered_method` @api.depends('is_expense')
- `_compute_qty_delivered` @api.depends('qty_delivered_method', 'analytic_line_ids.so_line', 'analytic_line_ids.unit_amount', 'analytic_line_ids.product_uom_id')
- `_compute_qty_invoiced` @api.depends('invoice_lines.move_id.state', 'invoice_lines.quantity')
- `_compute_qty_invoiced_posted` @api.depends('invoice_lines.move_id.state', 'invoice_lines.quantity')
- `_compute_qty_to_invoice` @api.depends('qty_invoiced', 'qty_delivered', 'product_uom_qty', 'state')
- `_compute_invoice_status` @api.depends('state', 'product_uom_qty', 'qty_delivered', 'qty_to_invoice', 'qty_invoiced')
- `_compute_untaxed_amount_invoiced` @api.depends('invoice_lines', 'invoice_lines.price_total', 'invoice_lines.move_id.state', 'invoice_lines.move_id.move_type')
- `_compute_amount_invoiced` @api.depends('invoice_lines', 'invoice_lines.price_total', 'invoice_lines.move_id.state')
- `_compute_untaxed_amount_to_invoice` @api.depends('state', 'product_id', 'untaxed_amount_invoiced', 'qty_delivered', 'product_uom_qty', 'price_unit')
- `_compute_amount_to_invoice` @api.depends('discount', 'price_total', 'product_uom_qty', 'qty_delivered', 'qty_invoiced_posted')
- `_compute_analytic_distribution` @api.depends('order_id.partner_id', 'product_id')
- `_compute_product_updatable` @api.depends('product_id', 'state', 'qty_invoiced', 'qty_delivered')
- `_compute_product_uom_readonly` @api.depends('state')

**@api.constrains:**

- `_check_combo_item_id` @api.constrains('combo_item_id')

**@api.onchange:**

- `_onchange_product_id_warning` @api.onchange('product_id')
- `_onchange_product_id` @api.onchange('product_id')
- `_onchange_product_packaging_id` @api.onchange('product_packaging_id')
- `_onchange_product_packaging_qty` @api.onchange('product_packaging_qty')

## `purchase.order`  
*Python class:* `PurchaseOrder`  
*File:* `addons/purchase/models/purchase_order.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Purchase Order |
| `_inherit` | ['portal.mixin', 'product.catalog.mixin', 'mail.thread', 'mail.activity.mixin'] |
| `_order` | priority desc, id desc |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `name` | `Char` | Order Reference |  | default=<lambda>, required |
| `priority` | `Selection` | Priority | `0`, `1` | default='0', index |
| `origin` | `Char` | Source Document |  |  |
| `partner_ref` | `Char` | Vendor Reference |  |  |
| `date_order` | `Datetime` | Order Deadline |  | default=<attr>, required, index |
| `date_approve` | `Datetime` | Confirmation Date |  | readonly, index |
| `partner_id` | `Many2one` | Vendor | -> `res.partner` | required, index, tracking, check_company |
| `dest_address_id` | `Many2one` | Dropship Address | -> `res.partner` | check_company |
| `currency_id` | `Many2one` | Currency | -> `res.currency` | required, store, precompute |
| `state` | `Selection` | Status | `draft`, `sent`, `to approve`, `purchase`, `done`, `cancel` | default='draft', readonly, index, tracking |
| `order_line` | `One2many` | Order Lines | -> `purchase.order.line` inverse=`order_id` | copy |
| `notes` | `Html` | Terms and Conditions |  |  |
| `partner_bill_count` | `Integer` |  |  | related=`partner_id.supplier_invoice_count` |
| `invoice_count` | `Integer` | Bill Count |  | default=0, store |
| `invoice_ids` | `Many2many` | Bills | -> `account.move` | store |
| `invoice_status` | `Selection` | Billing Status | `no`, `to invoice`, `invoiced` | default='no', readonly, store |
| `date_planned` | `Datetime` | Expected Arrival |  | store, index |
| `date_calendar_start` | `Datetime` |  |  | readonly, store |
| `amount_untaxed` | `Monetary` | Untaxed Amount |  | readonly, store, tracking |
| `tax_totals` | `Binary` |  |  |  |
| `amount_tax` | `Monetary` | Taxes |  | readonly, store |
| `amount_total` | `Monetary` | Total |  | readonly, store |
| `amount_total_cc` | `Monetary` | Company Total | currency=`company_currency_id` | readonly, store |
| `fiscal_position_id` | `Many2one` | Fiscal Position | -> `account.fiscal.position` |  |
| `tax_country_id` | `Many2one` |  | -> `res.country` | compute_sudo |
| `tax_calculation_rounding_method` | `Selection` | Tax calculation rounding method |  | related=`company_id.tax_calculation_rounding_method`, readonly |
| `payment_term_id` | `Many2one` | Payment Terms | -> `account.payment.term` |  |
| `incoterm_id` | `Many2one` | Incoterm | -> `account.incoterms` |  |
| `product_id` | `Many2one` | Product | -> `product.product` | related=`order_line.product_id` |
| `user_id` | `Many2one` | Buyer | -> `res.users` | default=<lambda>, index, tracking, check_company |
| `company_id` | `Many2one` | Company | -> `res.company` | default=<lambda>, required, index |
| `company_currency_id` | `Many2one` | Company Currency |  | related=`company_id.currency_id` |
| `country_code` | `Char` | Country code |  | related=`company_id.account_fiscal_country_id.code` |
| `company_price_include` | `Selection` |  |  | related=`company_id.account_price_include` |
| `currency_rate` | `Float` | Currency Rate |  | store, precompute |
| `mail_reminder_confirmed` | `Boolean` | Reminder Confirmed |  | default=False, readonly |
| `mail_reception_confirmed` | `Boolean` | Reception Confirmed |  | default=False, readonly |
| `mail_reception_declined` | `Boolean` | Reception Declined |  | readonly |
| `receipt_reminder_email` | `Boolean` | Receipt Reminder Email |  |  |
| `reminder_date_before_receipt` | `Integer` | Days Before Receipt |  |  |

### Key computes / constraints / onchange

**@api.depends:**

- `_amount_all` @api.depends('order_line.price_subtotal', 'company_id', 'currency_id')
- `_get_invoiced` @api.depends('state', 'order_line.qty_to_invoice')
- `_compute_invoice` @api.depends('order_line.invoice_lines.move_id')
- `_compute_date_calendar_start` @api.depends('state', 'date_order', 'date_approve')
- `_compute_currency_rate` @api.depends('currency_id', 'date_order', 'company_id')
- `_compute_amount_total_cc` @api.depends('amount_total', 'currency_rate')
- `_compute_date_planned` @api.depends('order_line.date_planned')
- `_compute_display_name` @api.depends('name', 'partner_ref', 'amount_total', 'currency_id')
- `_compute_receipt_reminder_email` @api.depends('company_id', 'partner_id')
- `_compute_tax_totals` @api.depends('order_line.price_subtotal', 'currency_id', 'company_id')
- `_compute_tax_country_id` @api.depends('company_id.account_fiscal_country_id', 'fiscal_position_id.country_id', 'fiscal_position_id.foreign_vat')
- `_compute_currency_id` @api.depends('partner_id', 'company_id')

**@api.constrains:**

- `_check_order_line_company_id` @api.constrains('company_id', 'order_line')

**@api.onchange:**

- `onchange_date_planned` @api.onchange('date_planned')
- `onchange_partner_id` @api.onchange('partner_id', 'company_id')
- `_compute_tax_id` @api.onchange('fiscal_position_id', 'company_id')
- `onchange_partner_id_warning` @api.onchange('partner_id')

## `purchase.order.line`  
*Python class:* `PurchaseOrderLine`  
*File:* `addons/purchase/models/purchase_order_line.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Purchase Order Line |
| `_inherit` | analytic.mixin |
| `_order` | order_id, sequence, id |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `name` | `Text` | Description |  | required, store |
| `sequence` | `Integer` | Sequence |  | default=10 |
| `product_qty` | `Float` | Quantity |  | required, store, digits=Product Unit of Measure |
| `product_uom_qty` | `Float` | Total Quantity |  | store |
| `date_planned` | `Datetime` | Expected Arrival |  | store, index |
| `discount` | `Float` | Discount (%) |  | store, digits=Discount |
| `taxes_id` | `Many2many` | Taxes | -> `account.tax` |  |
| `product_uom` | `Many2one` | Unit of Measure | -> `uom.uom` ondelete=restrict |  |
| `product_uom_category_id` | `Many2one` |  |  | related=`product_id.uom_id.category_id` |
| `product_id` | `Many2one` | Product | -> `product.product` ondelete=restrict |  |
| `product_type` | `Selection` |  |  | related=`product_id.type`, readonly |
| `price_unit` | `Float` | Unit Price |  | required, store |
| `price_unit_discounted` | `Float` | Unit Price (Discounted) |  |  |
| `price_subtotal` | `Monetary` | Subtotal |  | store |
| `price_total` | `Monetary` | Total |  | store |
| `price_tax` | `Float` | Tax |  | store |
| `order_id` | `Many2one` | Order Reference | -> `purchase.order` ondelete=cascade | required, index |
| `company_id` | `Many2one` | Company | -> `res.company` | related=`order_id.company_id`, readonly, store |
| `state` | `Selection` |  |  | related=`order_id.state`, store |
| `invoice_lines` | `One2many` | Bill Lines | -> `account.move.line` inverse=`purchase_line_id` | readonly |
| `qty_invoiced` | `Float` | Billed Qty |  | store, digits=Product Unit of Measure |
| `qty_received_method` | `Selection` | Received Qty Method | `manual` | store |
| `qty_received` | `Float` | Received Qty |  | compute_sudo, store, digits=Product Unit of Measure |
| `qty_received_manual` | `Float` | Manual Received Qty |  | digits=Product Unit of Measure |
| `qty_to_invoice` | `Float` | To Invoice Quantity |  | readonly, store, digits=Product Unit of Measure |
| `partner_id` | `Many2one` | Partner | -> `res.partner` | related=`order_id.partner_id`, readonly, store |
| `currency_id` | `Many2one` | Currency |  | related=`order_id.currency_id`, readonly, store |
| `date_order` | `Datetime` | Order Date |  | related=`order_id.date_order`, readonly |
| `date_approve` | `Datetime` | Confirmation Date |  | related=`order_id.date_approve`, readonly |
| `product_packaging_id` | `Many2one` | Packaging | -> `product.packaging` | store, check_company |
| `product_packaging_qty` | `Float` | Packaging Quantity |  | store |
| `tax_calculation_rounding_method` | `Selection` | Tax calculation rounding method |  | related=`company_id.tax_calculation_rounding_method`, readonly |
| `display_type` | `Selection` |  | `line_section`, `line_note` | default=False |
| `is_downpayment` | `Boolean` |  |  |  |
| `product_template_attribute_value_ids` | `Many2many` |  |  | related=`product_id.product_template_attribute_value_ids`, readonly |
| `product_no_variant_attribute_value_ids` | `Many2many` | Product attribute values that do not create variants | -> `product.template.attribute.value` |  |

### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `accountable_required_fields` | `CHECK(display_type IS NOT NULL OR is_downpayment OR (product_id IS NOT NULL AND product_uom IS NOT NULL AND date_planned IS NOT NULL))` | Missing required fields on accountable purchase order line. |
| `non_accountable_null_fields` | `CHECK(display_type IS NULL OR (product_id IS NULL AND price_unit = 0 AND product_uom_qty = 0 AND product_uom IS NULL AND date_planned is NULL))` | Forbidden values on non-accountable purchase order line |

### Key computes / constraints / onchange

**@api.depends:**

- `_compute_amount` @api.depends('product_qty', 'price_unit', 'taxes_id', 'discount')
- `_compute_price_unit_discounted` @api.depends('discount', 'price_unit')
- `_compute_qty_invoiced` @api.depends('invoice_lines.move_id.state', 'invoice_lines.quantity', 'qty_received', 'product_uom_qty', 'order_id.state')
- `_compute_qty_received_method` @api.depends('product_id', 'product_id.type')
- `_compute_qty_received` @api.depends('qty_received_method', 'qty_received_manual')
- `_compute_analytic_distribution` @api.depends('product_id', 'order_id.partner_id')
- `_compute_price_unit_and_date_planned_and_name` @api.depends('product_qty', 'product_uom', 'company_id', 'order_id.partner_id')
- `_compute_product_packaging_id` @api.depends('product_id', 'product_qty', 'product_uom')
- `_compute_product_packaging_qty` @api.depends('product_packaging_id', 'product_uom', 'product_qty')
- `_compute_product_qty` @api.depends('product_packaging_qty')
- `_compute_product_uom_qty` @api.depends('product_uom', 'product_qty', 'product_id.uom_id')

**@api.onchange:**

- `_inverse_qty_received` @api.onchange('qty_received')
- `onchange_product_id` @api.onchange('product_id')
- `onchange_product_id_warning` @api.onchange('product_id')
- `_onchange_product_packaging_id` @api.onchange('product_packaging_id')

## `account.move`  
*Python class:* `AccountMove`  
*File:* `addons/account/models/account_move.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Journal Entry |
| `_inherit` | ['portal.mixin', 'mail.thread.main.attachment', 'mail.activity.mixin', 'sequence.mixin', 'product.catalog.mixin'] |
| `_order` | date desc, name desc, invoice_date desc, id desc |
| `_check_company_auto` | True |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `name` | `Char` | Number |  | store, tracking |
| `name_placeholder` | `Char` |  |  |  |
| `ref` | `Char` | Reference |  | tracking |
| `date` | `Date` | Date |  | required, store, index, tracking, precompute |
| `state` | `Selection` | Status |  | default='draft', required, readonly, tracking |
| `move_type` | `Selection` | Type |  | default='entry', required, readonly, index, tracking |
| `is_storno` | `Boolean` |  |  | store |
| `journal_id` | `Many2one` | Journal | -> `account.journal` | required, store, precompute, check_company |
| `journal_group_id` | `Many2one` | Ledger | -> `account.journal.group` | not-stored |
| `company_id` | `Many2one` | Company | -> `res.company` | store, index, precompute |
| `line_ids` | `One2many` | Journal Items | -> `account.move.line` inverse=`move_id` | copy |
| `origin_payment_id` | `Many2one` | Payment | -> `account.payment` | check_company |
| `matched_payment_ids` | `Many2many` | Matched Payments | -> `account.payment` rel=`account_move__account_payment` |  |
| `reconciled_payment_ids` | `Many2many` | Reconciled Payments | -> `account.payment` |  |
| `payment_count` | `Integer` |  |  |  |
| `statement_line_id` | `Many2one` | Statement Line | -> `account.bank.statement.line` | check_company |
| `statement_id` | `Many2one` |  |  | related=`statement_line_id.statement_id` |
| `tax_cash_basis_rec_id` | `Many2one` | Tax Cash Basis Entry of | -> `account.partial.reconcile` |  |
| `tax_cash_basis_origin_move_id` | `Many2one` | Cash Basis Origin | -> `account.move` | readonly |
| `tax_cash_basis_created_move_ids` | `One2many` | Cash Basis Entries | -> `account.move` inverse=`tax_cash_basis_origin_move_id` |  |
| `always_tax_exigible` | `Boolean` |  |  | store |
| `auto_post` | `Selection` | Auto-post |  | default='no', required |
| `auto_post_until` | `Date` | Auto-post until |  | store |
| `auto_post_origin_id` | `Many2one` | First recurring entry | -> `account.move` | readonly |
| `hide_post_button` | `Boolean` |  |  | readonly |
| `checked` | `Boolean` | Checked |  | tracking |
| `posted_before` | `Boolean` |  |  |  |
| `suitable_journal_ids` | `Many2many` |  | -> `account.journal` |  |
| `highest_name` | `Char` |  |  |  |
| `made_sequence_gap` | `Boolean` |  |  | store |
| `show_name_warning` | `Boolean` |  |  | not-stored |
| `type_name` | `Char` | Type Name |  |  |
| `country_code` | `Char` |  |  | related=`company_id.account_fiscal_country_id.code`, readonly |
| `company_price_include` | `Selection` |  |  | related=`company_id.account_price_include`, readonly |
| `attachment_ids` | `One2many` | Attachments | -> `ir.attachment` inverse=`res_id` |  |
| `audit_trail_message_ids` | `One2many` | Audit Trail Messages | -> `mail.message` inverse=`res_id` |  |
| `restrict_mode_hash_table` | `Boolean` |  |  | related=`journal_id.restrict_mode_hash_table` |
| `secure_sequence_number` | `Integer` | Inalterability No Gap Sequence # |  | readonly, index |
| `inalterable_hash` | `Char` | Inalterability Hash |  | readonly |
| `secured` | `Boolean` |  |  |  |
| `invoice_line_ids` | `One2many` | Invoice lines | -> `account.move.line` inverse=`move_id` |  |
| `invoice_date` | `Date` | Invoice/Bill Date |  | index |
| `invoice_date_due` | `Date` | Due Date |  | store, index |
| `delivery_date` | `Date` | Delivery Date |  | store, precompute |
| `show_delivery_date` | `Boolean` |  |  |  |
| `invoice_payment_term_id` | `Many2one` | Payment Terms | -> `account.payment.term` | store, precompute, check_company |
| `needed_terms` | `Binary` |  |  |  |
| `needed_terms_dirty` | `Boolean` |  |  |  |
| `tax_calculation_rounding_method` | `Selection` | Tax calculation rounding method |  | related=`company_id.tax_calculation_rounding_method`, readonly |
| `partner_id` | `Many2one` | Partner | -> `res.partner` ondelete=restrict | index, tracking, check_company |
| `commercial_partner_id` | `Many2one` | Commercial Entity | -> `res.partner` ondelete=restrict | readonly, store, check_company |
| `partner_shipping_id` | `Many2one` | Delivery Address | -> `res.partner` | store, precompute, check_company |
| `partner_bank_id` | `Many2one` | Recipient Bank | -> `res.partner.bank` ondelete=restrict | store, tracking, check_company |
| `fiscal_position_id` | `Many2one` | Fiscal Position | -> `account.fiscal.position` ondelete=restrict | store, precompute, check_company |
| `payment_reference` | `Char` | Payment Reference |  | store, tracking |
| `display_qr_code` | `Boolean` | Display QR-code |  |  |
| `qr_code_method` | `Selection` | Payment QR-code |  |  |
| `invoice_outstanding_credits_debits_widget` | `Binary` |  |  |  |
| `invoice_has_outstanding` | `Boolean` |  |  |  |
| `invoice_payments_widget` | `Binary` |  |  |  |
| `preferred_payment_method_line_id` | `Many2one` | Preferred Payment Method Line | -> `account.payment.method.line` | store |
| `company_currency_id` | `Many2one` | Company Currency |  | related=`company_id.currency_id`, readonly |
| `currency_id` | `Many2one` | Currency | -> `res.currency` | required, store, tracking, precompute |
| `expected_currency_rate` | `Float` |  |  |  |
| `invoice_currency_rate` | `Float` | Currency Rate |  | store, precompute |
| `direction_sign` | `Integer` |  |  |  |
| `amount_untaxed` | `Monetary` | Untaxed Amount |  | readonly, store, tracking |
| `amount_tax` | `Monetary` | Tax |  | readonly, store |
| `amount_total` | `Monetary` | Total |  | readonly, store |
| `amount_residual` | `Monetary` | Amount Due |  | store |
| `amount_untaxed_signed` | `Monetary` | Untaxed Amount Signed | currency=`company_currency_id` | readonly, store |
| `amount_untaxed_in_currency_signed` | `Monetary` | Untaxed Amount Signed Currency | currency=`currency_id` | readonly, store |
| `amount_tax_signed` | `Monetary` | Tax Signed | currency=`company_currency_id` | readonly, store |
| `amount_total_signed` | `Monetary` | Total Signed | currency=`company_currency_id` | readonly, store |
| `amount_total_in_currency_signed` | `Monetary` | Total in Currency Signed | currency=`currency_id` | readonly, store |
| `amount_residual_signed` | `Monetary` | Amount Due Signed | currency=`company_currency_id` | store |
| `tax_totals` | `Binary` | Invoice Totals |  |  |
| `payment_state` | `Selection` | Payment Status |  | readonly, store, tracking |
| `status_in_payment` | `Selection` |  |  |  |
| `amount_total_words` | `Char` | Amount total in words |  |  |
| `reversed_entry_id` | `Many2one` | Reversal of | -> `account.move` | readonly, check_company |
| `reversal_move_ids` | `One2many` | reversed_entry_id | -> `account.move` inverse=`reversed_entry_id` |  |
| `invoice_vendor_bill_id` | `Many2one` | Vendor Bill | -> `account.move` | not-stored, check_company |
| `invoice_source_email` | `Char` | Source Email |  | tracking |
| `invoice_partner_display_name` | `Char` |  |  | store |
| `is_manually_modified` | `Boolean` |  |  |  |
| `quick_edit_mode` | `Boolean` |  |  |  |
| `quick_edit_total_amount` | `Monetary` | Total (Tax inc.) |  |  |
| `quick_encoding_vals` | `Json` |  |  |  |
| `narration` | `Html` | Terms and Conditions |  | store |
| `is_move_sent` | `Boolean` |  |  | readonly, tracking |
| `is_being_sent` | `Boolean` |  |  |  |
| `move_sent_values` | `Selection` | Sent |  |  |
| `invoice_user_id` | `Many2one` | Salesperson | -> `res.users` | store, tracking |
| `user_id` | `Many2one` | User |  | related=`invoice_user_id` |
| `invoice_origin` | `Char` | Origin |  | readonly, tracking |
| `invoice_incoterm_id` | `Many2one` | Incoterm | -> `account.incoterms` | store |
| `incoterm_location` | `Char` | Incoterm Location |  | store |
| `invoice_cash_rounding_id` | `Many2one` | Cash Rounding Method | -> `account.cash.rounding` |  |
| `sending_data` | `Json` |  |  |  |
| `invoice_pdf_report_id` | `Many2one` | PDF Attachment | -> `ir.attachment` |  |
| `invoice_pdf_report_file` | `Binary` | PDF File |  |  |
| `invoice_filter_type_domain` | `Char` |  |  |  |
| `bank_partner_id` | `Many2one` |  | -> `res.partner` |  |
| `tax_lock_date_message` | `Char` |  |  |  |
| `display_inactive_currency_warning` | `Boolean` |  |  |  |
| `tax_country_id` | `Many2one` |  | -> `res.country` |  |
| `tax_country_code` | `Char` |  |  |  |
| `has_reconciled_entries` | `Boolean` |  |  |  |
| `show_reset_to_draft_button` | `Boolean` |  |  |  |
| `partner_credit_warning` | `Text` |  |  |  |
| `partner_credit` | `Monetary` |  |  |  |
| `duplicated_ref_ids` | `Many2many` |  | -> `account.move` |  |
| `need_cancel_request` | `Boolean` |  |  |  |
| `show_update_fpos` | `Boolean` | Has Fiscal Position Changed |  | not-stored |
| `payment_term_details` | `Binary` |  |  |  |
| `show_payment_term_details` | `Boolean` |  |  |  |
| `show_discount_details` | `Boolean` |  |  |  |
| `abnormal_amount_warning` | `Text` |  |  |  |
| `abnormal_date_warning` | `Text` |  |  |  |
| `taxes_legal_notes` | `Html` | Taxes Legal Notes |  |  |
| `next_payment_date` | `Date` | Next Payment Date |  |  |

### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `unique_name` | `` | Another entry with the same name already exists. |

### Key computes / constraints / onchange

**@api.depends:**

- `_compute_invoice_default_sale_person` @api.depends('move_type', 'partner_id')
- `_compute_is_being_sent` @api.depends('sending_data')
- `compute_move_sent_values` @api.depends('is_move_sent')
- `_compute_date` @api.depends('invoice_date', 'company_id', 'move_type')
- `_compute_auto_post_until` @api.depends('auto_post')
- `_compute_hide_post_button` @api.depends('date', 'auto_post')
- `_compute_company_id` @api.depends('journal_id')
- `_compute_journal_id` @api.depends('move_type', 'origin_payment_id', 'statement_line_id')
- `_compute_is_storno` @api.depends('move_type')
- `_compute_suitable_journal_ids` @api.depends('company_id', 'invoice_filter_type_domain')
- `_compute_name` @api.depends('posted_before', 'state', 'journal_id', 'date', 'move_type', 'origin_payment_id')
- `_compute_name_placeholder` @api.depends('date', 'journal_id', 'move_type', 'name', 'posted_before', 'sequence_number', 'sequence_prefix', 'state')
- `_compute_highest_name` @api.depends('journal_id', 'date')
- `_compute_made_sequence_gap` @api.depends('journal_id', 'sequence_number', 'sequence_prefix', 'state')
- `_compute_type_name` @api.depends('move_type')
- `_compute_secured` @api.depends('inalterable_hash')
- `_compute_always_tax_exigible` @api.depends('line_ids.account_id.account_type')
- `_compute_commercial_partner_id` @api.depends('partner_id')
- `_compute_partner_shipping_id` @api.depends('partner_id')
- `_compute_fiscal_position_id` @api.depends('partner_id', 'partner_shipping_id', 'company_id')
- `_compute_partner_bank_id` @api.depends('bank_partner_id')
- `_compute_invoice_payment_term_id` @api.depends('partner_id')
- `_compute_invoice_date_due` @api.depends('needed_terms')
- `_compute_show_delivery_date` @api.depends('delivery_date')
- `_compute_currency_id` @api.depends('journal_id', 'statement_line_id')
- `_compute_expected_currency_rate` @api.depends('currency_id', 'company_currency_id', 'company_id', 'invoice_date')
- `_compute_invoice_currency_rate` @api.depends('currency_id', 'company_currency_id', 'company_id', 'invoice_date')
- `_compute_direction_sign` @api.depends('move_type')
- `_compute_amount` @api.depends('line_ids.matched_debit_ids.debit_move_id.move_id.origin_payment_id.is_matched', 'line_ids.matched_debit_ids.debit_move_id.move_id.line_ids.amount_residual', 'line_ids.matched_debit_ids.debit_move_id.move_id.line_ids.amount_residual_currency', 'line_ids.matched_credit_ids.credit_move_id.move_id.origin_payment_id.is_matched', 'line_ids.matched_credit_ids.credit_move_id.move_id.line_ids.amount_residual', 'line_ids.matched_credit_ids.credit_move_id.move_id.line_ids.amount_residual_currency', 'line_ids.balance', 'line_ids.currency_id', 'line_ids.amount_currency', 'line_ids.amount_residual', 'line_ids.amount_residual_currency', 'line_ids.payment_id.state', 'line_ids.full_reconcile_id', 'state')
- `_compute_payment_state` @api.depends('amount_residual', 'move_type', 'state', 'company_id', 'reconciled_payment_ids.state')
- `_compute_status_in_payment` @api.depends('payment_state', 'state')
- `_compute_payment_count` @api.depends('reconciled_payment_ids')
- `_compute_needed_terms` @api.depends('invoice_payment_term_id', 'invoice_date', 'currency_id', 'amount_total_in_currency_signed', 'invoice_date_due')
- `_compute_preferred_payment_method_line_id` @api.depends('partner_id', 'company_id')
- `_compute_payments_widget_reconciled_info` @api.depends('move_type', 'line_ids.amount_residual')
- `_compute_tax_totals` @api.depends('invoice_line_ids.currency_rate', 'invoice_line_ids.tax_base_amount', 'invoice_line_ids.tax_line_id', 'invoice_line_ids.price_total', 'invoice_line_ids.price_subtotal', 'invoice_payment_term_id', 'partner_id', 'currency_id')
- `_compute_payment_term_details` @api.depends('show_payment_term_details')
- `_compute_show_payment_term_details` @api.depends('move_type', 'payment_state', 'invoice_payment_term_id')
- `_compute_need_cancel_request` @api.depends('country_code')
- `_compute_invoice_partner_display_info` @api.depends('partner_id', 'invoice_source_email', 'partner_id.display_name')
- `_compute_invoice_filter_type_domain` @api.depends('move_type')
- `_compute_bank_partner_id` @api.depends('commercial_partner_id', 'company_id', 'move_type')
- `_compute_tax_lock_date_message` @api.depends('date', 'line_ids.debit', 'line_ids.credit', 'line_ids.tax_line_id', 'line_ids.tax_ids', 'line_ids.tax_tag_ids', 'invoice_line_ids.debit', 'invoice_line_ids.credit', 'invoice_line_ids.tax_line_id', 'invoice_line_ids.tax_ids', 'invoice_line_ids.tax_tag_ids')
- `_compute_display_inactive_currency_warning` @api.depends('currency_id')
- `_compute_tax_country_id` @api.depends('company_id.account_fiscal_country_id', 'fiscal_position_id', 'fiscal_position_id.country_id', 'fiscal_position_id.foreign_vat')
- `_compute_tax_country_code` @api.depends('tax_country_id')
- `_compute_has_reconciled_entries` @api.depends('line_ids')
- `_compute_show_reset_to_draft_button` @api.depends('restrict_mode_hash_table', 'state', 'inalterable_hash')
- `_compute_narration` @api.depends('move_type', 'partner_id', 'partner_id.lang', 'company_id')
- `_compute_partner_credit_warning` @api.depends('company_id', 'partner_id', 'tax_totals', 'currency_id')
- `_compute_partner_credit` @api.depends('partner_id')
- `_compute_quick_edit_mode` @api.depends('journal_id.type', 'company_id')
- `_compute_quick_encoding_vals` @api.depends('quick_edit_total_amount', 'invoice_line_ids.price_total', 'tax_totals')
- `_compute_duplicated_ref_ids` @api.depends('ref', 'move_type', 'partner_id', 'invoice_date', 'tax_totals')
- `_compute_display_qr_code` @api.depends('company_id')
- `_compute_amount_total_words` @api.depends('amount_total', 'currency_id')
- `_compute_incoterm` @api.depends('company_id', 'move_type')
- `_compute_abnormal_warnings` @api.depends('partner_id', 'invoice_date', 'amount_total')
- `_compute_taxes_legal_notes` @api.depends('line_ids.tax_ids')
- `_compute_next_payment_date` @api.depends('line_ids.payment_date', 'line_ids.reconciled')
- `_compute_reconciled_payment_ids` @api.depends('line_ids.matched_debit_ids', 'line_ids.matched_credit_ids', 'matched_payment_ids', 'matched_payment_ids.state')
- `_compute_display_name` @api.depends('partner_id', 'date', 'state', 'move_type')

**@api.constrains:**

- `_require_bill_date_for_autopost` @api.constrains('auto_post', 'invoice_date')
- `_check_journal_move_type` @api.constrains('journal_id', 'move_type')
- `_validate_taxes_country` @api.constrains('line_ids', 'fiscal_position_id', 'company_id')
- `_check_invoice_currency_rate` @api.constrains('invoice_currency_rate')

**@api.onchange:**

- `_inverse_partner_id` @api.onchange('partner_id')
- `_inverse_company_id` @api.onchange('company_id')
- `_inverse_currency_id` @api.onchange('currency_id')
- `_inverse_journal_id` @api.onchange('journal_id')
- `_inverse_payment_reference` @api.onchange('payment_reference')
- `_inverse_invoice_payment_term_id` @api.onchange('invoice_payment_term_id')
- `_onchange_date` @api.onchange('date')
- `_onchange_invoice_vendor_bill` @api.onchange('invoice_vendor_bill_id')
- `_onchange_fpos_id_show_update_fpos` @api.onchange('fiscal_position_id')
- `_onchange_partner_id` @api.onchange('partner_id')
- `_onchange_name_warning` @api.onchange('name', 'highest_name')
- `_onchange_journal_id` @api.onchange('journal_id')
- `_onchange_invoice_cash_rounding_id` @api.onchange('invoice_cash_rounding_id')
- `_quick_edit_mode_suggest_invoice_date` @api.onchange('quick_edit_mode', 'journal_id', 'company_id')
- `_onchange_quick_edit_total_amount` @api.onchange('quick_edit_total_amount', 'partner_id')
- `_onchange_quick_edit_line_ids` @api.onchange('invoice_line_ids')

## `account.move.line`  
*Python class:* `AccountMoveLine`  
*File:* `addons/account/models/account_move_line.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Journal Item |
| `_inherit` | analytic.mixin |
| `_order` | date desc, move_name desc, id |
| `_check_company_auto` | True |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `move_id` | `Many2one` | Journal Entry | -> `account.move` ondelete=cascade | required, readonly, index, auto_join, check_company |
| `journal_id` | `Many2one` |  |  | related=`move_id.journal_id`, store, index, precompute |
| `journal_group_id` | `Many2one` | Ledger | -> `account.journal.group` | not-stored |
| `company_id` | `Many2one` |  |  | related=`move_id.company_id`, readonly, store, index, precompute |
| `company_currency_id` | `Many2one` | Company Currency |  | related=`move_id.company_currency_id`, readonly, store, precompute |
| `move_name` | `Char` | Number |  | related=`move_id.name`, store |
| `parent_state` | `Selection` |  |  | related=`move_id.state`, store |
| `date` | `Date` |  |  | related=`move_id.date`, store |
| `invoice_date` | `Date` |  |  | related=`move_id.invoice_date`, store |
| `ref` | `Char` |  |  | related=`move_id.ref`, store |
| `is_storno` | `Boolean` | Company Storno Accounting |  | related=`move_id.is_storno` |
| `sequence` | `Integer` |  |  | store, precompute |
| `move_type` | `Selection` |  |  | related=`move_id.move_type` |
| `account_id` | `Many2one` | Account | -> `account.account` ondelete=restrict | store, tracking, precompute, auto_join, check_company |
| `account_name` | `Char` |  |  | related=`account_id.name` |
| `account_code` | `Char` |  |  | related=`account_id.code` |
| `name` | `Char` | Label |  | store, tracking, precompute |
| `debit` | `Monetary` | Debit | currency=`company_currency_id` | store, precompute |
| `credit` | `Monetary` | Credit | currency=`company_currency_id` | store, precompute |
| `balance` | `Monetary` | Balance | currency=`company_currency_id` | store, tracking, precompute |
| `cumulated_balance` | `Monetary` | Cumulated Balance | currency=`company_currency_id` |  |
| `currency_rate` | `Float` |  |  |  |
| `amount_currency` | `Monetary` | Amount in Currency |  | store, precompute |
| `currency_id` | `Many2one` | Currency | -> `res.currency` | required, store, precompute |
| `is_same_currency` | `Boolean` |  |  |  |
| `partner_id` | `Many2one` | Partner | -> `res.partner` ondelete=restrict | store, precompute |
| `is_imported` | `Boolean` |  |  |  |
| `reconcile_model_id` | `Many2one` | Reconciliation Model | -> `account.reconcile.model` | readonly, check_company |
| `payment_id` | `Many2one` | Originator Payment | -> `account.payment` | related=`move_id.origin_payment_id`, store, auto_join |
| `statement_line_id` | `Many2one` | Originator Statement Line | -> `account.bank.statement.line` | related=`move_id.statement_line_id`, store, auto_join |
| `statement_id` | `Many2one` |  |  | related=`statement_line_id.statement_id`, store, auto_join |
| `commercial_partner_country` | `Many2one` | Commercial Partner Country |  | related=`move_id.commercial_partner_id.country_id` |
| `tax_ids` | `Many2many` | Taxes | -> `account.tax` | store, tracking, precompute, check_company |
| `group_tax_id` | `Many2one` | Originator Group of Taxes | -> `account.tax` | check_company |
| `tax_line_id` | `Many2one` | Originator Tax | -> `account.tax` ondelete=restrict | related=`tax_repartition_line_id.tax_id`, store, precompute |
| `tax_group_id` | `Many2one` | Originator tax group |  | related=`tax_line_id.tax_group_id`, store, precompute |
| `tax_base_amount` | `Monetary` | Base Amount | currency=`company_currency_id` | readonly |
| `tax_repartition_line_id` | `Many2one` | Originator Tax Distribution Line | -> `account.tax.repartition.line` ondelete=restrict | readonly, check_company |
| `tax_tag_ids` | `Many2many` | Tags | -> `account.account.tag` | tracking |
| `tax_tag_invert` | `Boolean` | Invert Tags |  | store |
| `amount_residual` | `Monetary` | Residual Amount | currency=`company_currency_id` | store |
| `amount_residual_currency` | `Monetary` | Residual Amount in Currency |  | store |
| `reconciled` | `Boolean` |  |  | store |
| `full_reconcile_id` | `Many2one` | Matching | -> `account.full.reconcile` | readonly |
| `matched_debit_ids` | `One2many` | Matched Debits | -> `account.partial.reconcile` inverse=`credit_move_id` | readonly |
| `matched_credit_ids` | `One2many` | Matched Credits | -> `account.partial.reconcile` inverse=`debit_move_id` | readonly |
| `matching_number` | `Char` | Matching # |  |  |
| `is_account_reconcile` | `Boolean` | Account Reconcile |  | related=`account_id.reconcile` |
| `account_type` | `Selection` | Internal Type |  | related=`account_id.account_type` |
| `account_internal_group` | `Selection` |  |  | related=`account_id.internal_group` |
| `account_root_id` | `Many2one` | Account Root |  | related=`account_id.root_id` |
| `product_category_id` | `Many2one` |  |  | related=`product_id.product_tmpl_id.categ_id` |
| `display_type` | `Selection` |  |  | required, store, precompute |
| `product_id` | `Many2one` | Product | -> `product.product` ondelete=restrict | index, check_company |
| `product_uom_id` | `Many2one` | Unit of Measure | -> `uom.uom` ondelete=restrict | store, precompute |
| `product_uom_category_id` | `Many2one` |  | -> `uom.category` | related=`product_id.uom_id.category_id` |
| `quantity` | `Float` | Quantity |  | store, precompute, digits=Product Unit of Measure |
| `date_maturity` | `Date` | Due Date |  | index, tracking |
| `price_unit` | `Float` | Unit Price |  | store, precompute |
| `price_subtotal` | `Monetary` | Subtotal | currency=`currency_id` | store |
| `price_total` | `Monetary` | Total | currency=`currency_id` | store |
| `discount` | `Float` | Discount (%) |  | default=0.0, digits=Discount |
| `tax_calculation_rounding_method` | `Selection` | Tax calculation rounding method |  | related=`company_id.tax_calculation_rounding_method`, readonly |
| `term_key` | `Binary` |  |  |  |
| `epd_key` | `Binary` |  |  |  |
| `epd_needed` | `Binary` |  |  |  |
| `epd_dirty` | `Boolean` |  |  |  |
| `discount_allocation_key` | `Binary` |  |  |  |
| `discount_allocation_needed` | `Binary` |  |  |  |
| `discount_allocation_dirty` | `Boolean` |  |  |  |
| `analytic_line_ids` | `One2many` | Analytic lines | -> `account.analytic.line` inverse=`move_line_id` |  |
| `analytic_distribution` | `Json` |  |  |  |
| `discount_date` | `Date` | Discount Date |  | readonly, store |
| `discount_amount_currency` | `Monetary` | Discount amount in Currency | currency=`currency_id` | store |
| `discount_balance` | `Monetary` | Discount Balance | currency=`company_currency_id` | store |
| `payment_date` | `Date` | Next Payment Date |  |  |
| `is_refund` | `Boolean` |  |  |  |

### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `check_credit_debit` | `CHECK(display_type IN ('line_section', 'line_note') OR credit * debit=0)` | Wrong credit or debit value in accounting entry! |
| `check_amount_currency_balance_sign` | `CHECK(                 display_type IN ('line_section', 'line_note')                 OR (                     (balance <= 0 AND amount_currency <= 0)                     OR                     (balance >= 0 AND amount_currency >= 0)                 )             )` | The amount expressed in the secondary currency must be positive when account is debited and negative when account is credited. If the currency is the same as the one from the company, this amount must strictly be equal to the balance. |
| `check_accountable_required_fields` | `CHECK(display_type IN ('line_section', 'line_note') OR account_id IS NOT NULL)` | Missing required account on accountable line. |
| `check_non_accountable_fields_null` | `CHECK(display_type NOT IN ('line_section', 'line_note') OR (amount_currency = 0 AND debit = 0 AND credit = 0 AND account_id IS NULL))` | Forbidden balance or account on non-accountable line |

### Key computes / constraints / onchange

**@api.depends:**

- `_compute_display_type` @api.depends('move_id')
- `_compute_currency_id` @api.depends('move_id.currency_id')
- `_compute_name` @api.depends('product_id', 'move_id.ref', 'move_id.payment_reference')
- `_compute_balance` @api.depends('move_id')
- `_compute_debit_credit` @api.depends('balance', 'move_id.is_storno')
- `_compute_currency_rate` @api.depends('currency_id', 'company_id', 'move_id.invoice_currency_rate', 'move_id.date')
- `_compute_same_currency` @api.depends('currency_id', 'company_currency_id')
- `_compute_amount_currency` @api.depends('currency_rate', 'balance')
- `_compute_amount_residual` @api.depends('debit', 'credit', 'amount_currency', 'account_id', 'currency_id', 'company_id', 'matched_debit_ids', 'matched_credit_ids')
- `_compute_tax_tag_invert` @api.depends('move_id.move_type', 'tax_ids', 'tax_repartition_line_id', 'debit', 'credit', 'tax_tag_ids', 'is_refund', 'move_id.tax_cash_basis_origin_move_id')
- `_compute_product_uom_id` @api.depends('product_id')
- `_compute_quantity` @api.depends('display_type')
- `_compute_sequence` @api.depends('display_type')
- `_compute_totals` @api.depends('quantity', 'discount', 'price_unit', 'tax_ids', 'currency_id')
- `_compute_price_unit` @api.depends('product_id', 'product_uom_id')
- `_compute_tax_ids` @api.depends('product_id', 'product_uom_id')
- `_compute_discount_allocation_key` @api.depends('account_id', 'company_id')
- `_compute_discount_allocation_needed` @api.depends('account_id', 'company_id', 'discount', 'price_unit', 'quantity', 'currency_rate', 'analytic_distribution')
- `_compute_epd_key` @api.depends('tax_ids', 'account_id', 'company_id')
- `_compute_epd_needed` @api.depends('move_id.needed_terms', 'account_id', 'analytic_distribution', 'tax_ids', 'tax_tag_ids', 'company_id', 'price_subtotal')
- `_compute_is_refund` @api.depends('move_id.move_type', 'balance', 'tax_repartition_line_id', 'tax_ids')
- `_compute_term_key` @api.depends('date_maturity')
- `_compute_analytic_distribution` @api.depends('account_id', 'partner_id', 'product_id')
- `_compute_payment_date` @api.depends('discount_date', 'date_maturity')
- `_compute_display_name` @api.depends('move_id', 'ref', 'product_id')

**@api.constrains:**

- `_check_off_balance` @api.constrains('account_id', 'tax_ids', 'tax_line_id', 'reconciled')
- `_check_payable_receivable` @api.constrains('account_id', 'display_type')
- `_check_product_uom_category_id` @api.constrains('product_uom_id')
- `_check_caba_non_caba_shared_tags` @api.constrains('tax_ids', 'tax_repartition_line_id')
- `_constrains_matching_number` @api.constrains('matching_number', 'matched_debit_ids', 'matched_credit_ids')

**@api.onchange:**

- `_inverse_partner_id` @api.onchange('partner_id')
- `_inverse_product_id` @api.onchange('product_id')
- `_inverse_amount_currency` @api.onchange('amount_currency', 'currency_id')
- `_inverse_debit` @api.onchange('debit')
- `_inverse_credit` @api.onchange('credit')
- `_inverse_account_id` @api.onchange('account_id')

## `account.account`  
*Python class:* `AccountAccount`  
*File:* `addons/account/models/account_account.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Account |
| `_inherit` | ['mail.thread'] |
| `_order` | code, placeholder_code |
| `_check_company_auto` | True |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `name` | `Char` | Account Name |  | required, tracking, translate |
| `currency_id` | `Many2one` | Account Currency | -> `res.currency` | tracking |
| `company_currency_id` | `Many2one` |  | -> `res.currency` |  |
| `company_fiscal_country_code` | `Char` |  |  |  |
| `code` | `Char` | Code |  | tracking, size=64 |
| `code_store` | `Char` |  |  | company_dep |
| `placeholder_code` | `Char` | Display code |  |  |
| `deprecated` | `Boolean` |  |  | default=False, tracking |
| `used` | `Boolean` |  |  |  |
| `account_type` | `Selection` | Type |  | required, store, index, tracking, precompute |
| `include_initial_balance` | `Boolean` | Bring Accounts Balance Forward |  |  |
| `internal_group` | `Selection` | Internal Group |  |  |
| `reconcile` | `Boolean` | Allow Reconciliation |  | store, tracking, precompute |
| `tax_ids` | `Many2many` | Default Taxes | -> `account.tax` | check_company |
| `note` | `Text` | Internal Notes |  | tracking |
| `company_ids` | `Many2many` | Companies | -> `res.company` | default=<lambda>, required |
| `code_mapping_ids` | `One2many` |  | -> `account.code.mapping` inverse=`account_id` |  |
| `tag_ids` | `Many2many` | Tags | -> `account.account.tag` rel=`account_account_account_tag` | store, tracking, precompute |
| `group_id` | `Many2one` |  | -> `account.group` |  |
| `root_id` | `Many2one` |  | -> `account.root` |  |
| `allowed_journal_ids` | `Many2many` | Allowed Journals | -> `account.journal` | check_company |
| `opening_debit` | `Monetary` | Opening Debit | currency=`company_currency_id` |  |
| `opening_credit` | `Monetary` | Opening Credit | currency=`company_currency_id` |  |
| `opening_balance` | `Monetary` | Opening Balance | currency=`company_currency_id` |  |
| `current_balance` | `Float` |  |  |  |
| `related_taxes_amount` | `Integer` |  |  |  |
| `non_trade` | `Boolean` |  |  | default=False |
| `display_mapping_tab` | `Boolean` |  |  | default=<lambda>, not-stored |

### Key computes / constraints / onchange

**@api.depends:**

- `_compute_code` @api.depends('code_store')
- `_compute_placeholder_code` @api.depends('code')
- `_compute_account_root` @api.depends('code')
- `_compute_account_group` @api.depends('code')
- `_compute_account_type` @api.depends('code')
- `_compute_account_tags` @api.depends('code')
- `_compute_include_initial_balance` @api.depends('account_type')
- `_compute_internal_group` @api.depends('account_type')
- `_compute_reconcile` @api.depends('account_type')
- `_compute_display_name` @api.depends('code')

**@api.constrains:**

- `_check_reconcile` @api.constrains('account_type', 'reconcile')
- `_check_account_type_unique_current_year_earning` @api.constrains('account_type')
- `_constrains_reconcile` @api.constrains('reconcile', 'account_type', 'tax_ids')
- `_constrains_allowed_journal_ids` @api.constrains('allowed_journal_ids')
- `_check_journal_consistency` @api.constrains('currency_id')
- `_check_company_consistency` @api.constrains('company_ids', 'account_type')
- `_check_account_type_sales_purchase_journal` @api.constrains('account_type')
- `_check_account_code` @api.constrains('code')
- `_check_account_is_bank_journal_bank_account` @api.constrains('account_type')

**@api.onchange:**

- `_onchange_account_type` @api.onchange('account_type')
- `_onchange_name` @api.onchange('name')

### `account.group`  
*Python class:* `AccountGroup`  
*File:* `addons/account/models/account_account.py`

#### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Account Group |
| `_order` | code_prefix_start |
| `_check_company_auto` | True |

#### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `parent_id` | `Many2one` |  | -> `account.group` ondelete=cascade | readonly, index, check_company |
| `name` | `Char` |  |  | required, translate |
| `code_prefix_start` | `Char` |  |  | store, precompute |
| `code_prefix_end` | `Char` |  |  | store, precompute |
| `company_id` | `Many2one` |  | -> `res.company` | default=<lambda>, required, readonly |

#### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `check_length_prefix` | `CHECK(char_length(COALESCE(code_prefix_start, '')) = char_length(COALESCE(code_prefix_end, '')))` | The length of the starting and the ending code prefix must be the same |

#### Key computes / constraints / onchange

**@api.depends:**

- `_compute_code_prefix_end` @api.depends('code_prefix_start')
- `_compute_code_prefix_start` @api.depends('code_prefix_end')
- `_compute_display_name` @api.depends('code_prefix_start', 'code_prefix_end')

**@api.constrains:**

- `_constraint_prefix_overlap` @api.constrains('code_prefix_start', 'code_prefix_end')
- `_check_parent_not_circular` @api.constrains('parent_id')

## `account.journal`  
*Python class:* `AccountJournal`  
*File:* `addons/account/models/account_journal.py`

### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Journal |
| `_inherit` | ['portal.mixin', 'mail.alias.mixin.optional', 'mail.thread', 'mail.activity.mixin'] |
| `_order` | sequence, type, code |
| `_check_company_auto` | True |

### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `name` | `Char` | Journal Name |  | required, translate |
| `code` | `Char` | Short Code |  | required, store, precompute, size=5 |
| `active` | `Boolean` |  |  | default=True |
| `type` | `Selection` |  | `sale`, `purchase`, `cash`, `bank`, `credit`, `general` | required |
| `autocheck_on_post` | `Boolean` | Auto-Check on Post |  | default=True |
| `account_control_ids` | `Many2many` | Allowed accounts | -> `account.account` | check_company |
| `default_account_type` | `Char` | Default Account Type |  |  |
| `default_account_id` | `Many2one` | Default Account | -> `account.account` ondelete=restrict | check_company |
| `suspense_account_id` | `Many2one` | Suspense Account | -> `account.account` ondelete=restrict | store, check_company |
| `restrict_mode_hash_table` | `Boolean` | Secure Posted Entries with Hash |  |  |
| `sequence` | `Integer` |  |  | default=10 |
| `invoice_reference_type` | `Selection` | Communication Type |  | default='invoice', required |
| `invoice_reference_model` | `Selection` | Communication Standard |  | default=<_default_invoice_reference_model>, required |
| `currency_id` | `Many2one` | Currency | -> `res.currency` |  |
| `company_id` | `Many2one` | Company | -> `res.company` | default=<lambda>, required, readonly, index |
| `country_code` | `Char` |  |  | related=`company_id.account_fiscal_country_id.code`, readonly |
| `refund_sequence` | `Boolean` | Dedicated Credit Note Sequence |  | store |
| `payment_sequence` | `Boolean` | Dedicated Payment Sequence |  | store, precompute |
| `sequence_override_regex` | `Text` |  |  |  |
| `inbound_payment_method_line_ids` | `One2many` | Inbound Payment Methods | -> `account.payment.method.line` inverse=`journal_id` | store, check_company |
| `outbound_payment_method_line_ids` | `One2many` | Outbound Payment Methods | -> `account.payment.method.line` inverse=`journal_id` | store, check_company |
| `profit_account_id` | `Many2one` | Profit Account | -> `account.account` | check_company |
| `loss_account_id` | `Many2one` | Loss Account | -> `account.account` | check_company |
| `company_partner_id` | `Many2one` | Account Holder | -> `res.partner` | related=`company_id.partner_id`, readonly, not-stored |
| `bank_account_id` | `Many2one` | Bank Account | -> `res.partner.bank` ondelete=restrict | check_company |
| `bank_statements_source` | `Selection` | Bank Feeds |  | default='undefined' |
| `bank_acc_number` | `Char` |  |  | related=`bank_account_id.acc_number` |
| `bank_id` | `Many2one` |  | -> `res.bank` | related=`bank_account_id.bank_id` |
| `alias_id` | `Many2one` |  |  |  |
| `journal_group_ids` | `Many2many` | Ledger Group | -> `account.journal.group` | check_company |
| `available_payment_method_ids` | `Many2many` |  | -> `account.payment.method` |  |
| `selected_payment_method_codes` | `Char` |  |  |  |
| `accounting_date` | `Date` |  |  |  |
| `display_alias_fields` | `Boolean` |  |  |  |

### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `code_company_uniq` | `unique (company_id, code)` | Journal codes must be unique per company. |

### Key computes / constraints / onchange

**@api.depends:**

- `_compute_code` @api.depends('type', 'company_id')
- `_compute_available_payment_method_ids` @api.depends('outbound_payment_method_line_ids', 'inbound_payment_method_line_ids')
- `_compute_default_account_type` @api.depends('type')
- `_compute_inbound_payment_method_line_ids` @api.depends('type', 'currency_id')
- `_compute_outbound_payment_method_line_ids` @api.depends('type', 'currency_id')
- `_compute_selected_payment_method_codes` @api.depends('outbound_payment_method_line_ids', 'inbound_payment_method_line_ids')
- `_compute_suspense_account_id` @api.depends('company_id', 'type')
- `_compute_accounting_date` @api.depends('company_id')
- `_compute_refund_sequence` @api.depends('type')
- `_compute_payment_sequence` @api.depends('type')
- `_compute_display_name` @api.depends('currency_id')

**@api.constrains:**

- `_constrains_account_control_ids` @api.constrains('account_control_ids')
- `_check_bank_account` @api.constrains('type', 'bank_account_id')
- `_check_company_consistency` @api.constrains('company_id')
- `_check_type_default_account_id_type` @api.constrains('type', 'default_account_id')
- `_check_payment_method_line_ids_multiplicity` @api.constrains('inbound_payment_method_line_ids', 'outbound_payment_method_line_ids')
- `_check_auto_post_draft_entries` @api.constrains('active')

**@api.onchange:**

- `_onchange_type_for_alias` @api.onchange('type')

### `account.journal.group`  
*Python class:* `AccountJournalGroup`  
*File:* `addons/account/models/account_journal.py`

#### Metadata

| Attribute | Value |
| --- | --- |
| `_description` | Account Journal Group |
| `_check_company_auto` | True |

#### Fields

| Name | Type | Label | Target / Options | Notes |
| --- | --- | --- | --- | --- |
| `name` | `Char` | Ledger group |  | required, translate |
| `company_id` | `Many2one` |  | -> `res.company` | default=<lambda> |
| `excluded_journal_ids` | `Many2many` | Excluded Journals | -> `account.journal` |  |
| `sequence` | `Integer` |  |  | default=10 |

#### SQL constraints

| Name | Definition | Message |
| --- | --- | --- |
| `uniq_name` | `unique(company_id, name)` | A Ledger group name must be unique per company. |
