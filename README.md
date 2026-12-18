<h1 align="center">Hi, I'm denyz427</h1>

<p align="center">
  <b>I build software that connects a business system to printers, cash drawers and phones.</b><br>
  27 Odoo modules, a Windows printer bridge for Odoo Point of Sale, and an Android app that turns notifications into alarms.
</p>

<p align="center">
  <a href="https://apps.odoo.com/apps/modules/browse?author=denyz427"><img src="https://img.shields.io/badge/Odoo_Apps_Store-27_apps_live-714B67?style=for-the-badge&logo=odoo&logoColor=white" alt="Odoo Apps store: 27 apps live"></a>
</p>

<div align="center">
<table>
  <tr>
    <td align="center"><h3>27</h3><a href="https://apps.odoo.com/apps/modules/browse?author=denyz427">apps on the Odoo Apps store</a></td>
  </tr>
</table>
</div>

> [!TIP]
> **Running Odoo 19?** My apps close everyday gaps in Point of Sale, Sales, Purchase, Inventory, Accounting and HR. Each one imports as a zip on Odoo Online, Odoo.sh or self-hosted Odoo 19 (two accounting apps need Enterprise).
>
> **[Browse all 27 apps on the Odoo Apps store](https://apps.odoo.com/apps/modules/browse?author=denyz427)**

## What I build

| Product | What it does |
|---|---|
| [**Odoo 19 module suite**](https://apps.odoo.com/apps/modules/browse?author=denyz427)<br><sub>Python stored as data · JavaScript (OWL) · XML</sub> | 27 modules that close gaps in Point of Sale, Sales, Purchase, Inventory, Accounting and access rights, all on the Odoo Apps store. |
| [**DmPOS**](https://github.com/denyz427/Odoo-Printer-Bridge-DmPOS)<br><sub>Python 3.12 · TLS · ESC/POS</sub> | A Windows program that lets Odoo print on receipt, dot-matrix and laser printers and open the cash drawer. |
| [**NotifWatch**](https://github.com/denyz427/NotifWatch)<br><sub>Kotlin · Jetpack Compose · MQTT</sub> | An Android app whose rules turn notifications, MQTT commands and Telegram messages into alarms and messages. |

<br>

### DmPOS: Odoo Printer Bridge

A web page cannot reach the printer on the counter. DmPOS is a Windows program that answers as an Epson ePOS printer on the cashier's own PC, so Odoo's standard Point of Sale prints receipts and opens the cash drawer through it with no extra Odoo module and no IoT Box. With my free modules it also prints dot-matrix documents in the printer's own text mode, and PDFs on a laser printer without the print dialog.

<p align="center">
  <img src="dmpos-flow.svg" width="888" alt="Odoo Point of Sale in the browser sends print jobs over local HTTPS to DmPOS on the cashier's PC (https://127.0.0.1). DmPOS sends them over COM, USB, the network or a Windows driver to receipt, dot-matrix and laser printers and the cash drawer.">
</p>

**[github.com/denyz427/Odoo-Printer-Bridge-DmPOS](https://github.com/denyz427/Odoo-Printer-Bridge-DmPOS)**

<br>

### NotifWatch

An Android app of rules. Triggers: notifications of other apps, MQTT commands and Telegram messages. Actions: a full-screen alarm over the lock screen, an MQTT message or a Telegram message. Python companion scripts connect it to a computer.

**[github.com/denyz427/NotifWatch](https://github.com/denyz427/NotifWatch)**

<sub>Earlier hardware work, small C++ sketches: an [ESP8266 proximity sensor with Telegram alerts](https://github.com/denyz427/Telegram-connected-Proximity-Sensor), an [Arduino humidity regulator](https://github.com/denyz427/Humidity-Regulator-Panel-Code-for-Arduino) and [ESP32 buzzer melodies](https://github.com/denyz427/ESP32-Buzzer-Tone-Codes).</sub>

<br>

## My apps on the Odoo Apps store

| App | What it gives you |
|---|---|
| [**User Access Control**](https://apps.odoo.com/apps/modules/19.0/dm_access_control) | Rights per user by warehouse, document type, menu, button, field, journal and account |
| [**Sales Report Excel & PDF**](https://apps.odoo.com/apps/modules/19.0/dm_sales_report_per_brand) | Sales and stock reports per brand in Excel and edit-protected PDF, with rights per user |
| [**POS Smart Search & Backup**](https://apps.odoo.com/apps/modules/19.0/dm_pos_ext) | Search by words in any order, and a backup file of every paid sale |
| [**Global & Fixed Discounts**](https://apps.odoo.com/apps/modules/19.0/dm_discount) | Stacked (10+2), fixed and global discounts on sales, purchases and invoices |
| [**Lock Confirmed Documents**](https://apps.odoo.com/apps/modules/19.0/dm_restriction_rules) | 64 per-company rules with exempt users, most of them guards for confirmed orders, invoices, bills, payments and deliveries |
| [**POS Receipt Layout**](https://apps.odoo.com/apps/modules/19.0/dm_receipt) (free) | Classic receipt layout with a live preview, and text mode for dot-matrix printers |

<details>
<summary><b>The other 21 apps on the store</b></summary>

<br>

| App | What it does |
|---|---|
| [Auto Refresh Transfers](https://apps.odoo.com/apps/modules/19.0/dm_refresh_chatter) | Chatter below the form, transfer lists that refresh by themselves, a button that reloads a user's sessions |
| [Smart Product Search](https://apps.odoo.com/apps/modules/19.0/dm_smart_search) | Finds products and contacts by several words in any order |
| [Change Unit of Measure](https://apps.odoo.com/apps/modules/19.0/dm_replace_uom) | Changes the unit of a product that is already sold or invoiced, without changing any number |
| [Broken View Repair](https://apps.odoo.com/apps/modules/19.0/dm_view_repair) | Repairs views, Studio views too, that still use deleted custom fields |
| [Multi-Company Employees](https://apps.odoo.com/apps/modules/19.0/dm_employee_multi_company) | One employee in several companies, kept in sync |
| [Op. Type Warehouse Audit](https://apps.odoo.com/apps/modules/19.0/dm_operation_type_warehouse_audit) | Logs who changed the warehouse of an Operation Type, and what caused it |
| [Customer/Supplier Filter](https://apps.odoo.com/apps/modules/19.0/dm_customer_supplier) | Sales accept only customers, purchases only suppliers; pricelist per warehouse |
| [Pricelist Change History](https://apps.odoo.com/apps/modules/19.0/dm_product_price_history) | Logs every change of a pricelist rule in the product's chatter |
| [General Ledger Excel](https://apps.odoo.com/apps/modules/19.0/dm_gl_xlsx) | General Ledger XLSX with Entry No., Reference, Tax and Label in separate columns (needs Enterprise) |
| [Sales Location in Reports](https://apps.odoo.com/apps/modules/19.0/dm_account_report_sales_location) | Warehouse column in Aged Receivable and other accounting reports (needs Enterprise) |
| [Overdue Invoice Warning](https://apps.odoo.com/apps/modules/19.0/dm_overdue_warning) | A warning banner when the customer has overdue invoices |
| [Purchase Tax by Vendor](https://apps.odoo.com/apps/modules/19.0/dm_vat_pkp) | One purchase tax choice for a whole purchase order or vendor bill, with a default for VAT-registered vendors |
| [POS Cash Out to Main Cash](https://apps.odoo.com/apps/modules/19.0/dm_pos_main_cash_deposit) | Books POS cash outs automatically into a main cash journal |
| [POS Payment Method Column](https://apps.odoo.com/apps/modules/19.0/dm_pos_payment_method) | Payment Method column, filter and group-by in the POS order list |
| [POS Receipt Numbering](https://apps.odoo.com/apps/modules/19.0/dm_pos_receipt_number) | Monthly receipt numbers, one counter per POS shared by all its devices |
| [POS Stock on Product Card](https://apps.odoo.com/apps/modules/19.0/dm_pos_stock) | Stock per warehouse on POS product cards and in product drop-downs |
| [Dot Matrix Invoice Print](https://apps.odoo.com/apps/modules/19.0/dm_invoice_do_format) (free) | Continuous-form PDF and dot-matrix layouts for invoices, delivery slips and purchase orders |
| [Packaging Search More](https://apps.odoo.com/apps/modules/19.0/dm_packaging_search_more) (free) | A search window instead of a long drop-down, for products with more than 5 packagings |
| [Wipe & Anonymize Test DB](https://apps.odoo.com/apps/modules/19.0/dm_data_wipeout_nuke) (free) | Test databases only: turns a copy of a real database into a small anonymous one |
| [Reset Password on Test DB](https://apps.odoo.com/apps/modules/19.0/dm_reset_password_pin) (free) | Test databases only: one password for every user, every employee PIN cleared |
| [POS Transaction Seal](https://apps.odoo.com/apps/modules/19.0/dm_transaction_seal) (free) | Finds POS sales that were lost or changed after payment; needs POS Smart Search & Backup |

</details>

## Stack

<p>
  <img src="https://img.shields.io/badge/Odoo-714B67?style=flat-square&logo=odoo&logoColor=white" alt="Odoo">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Arduino_IDE-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino IDE">
</p>
